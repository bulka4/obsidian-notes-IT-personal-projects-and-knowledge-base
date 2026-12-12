Tags: [[__My_projects]]
#MyProjects 

# Introduction
Ideas for what we can implement regarding concurrency.

I'd recommend implementing two different concurrency problems:
1. Frontend: asynchronous concurrency and race conditions — React manages multiple simultaneous HTTP requests, loading states, and UI updates.    
2. Backend: multithreading and concurrent access to shared state — Spring Boot handles multiple requests simultaneously, and you practice synchronization, thread pools, and database concurrency control.    

These are different concepts, and practicing both will give you a better understanding of how concurrency works in a full-stack application.
# Task scheduler and a queue
[[Software Engineering - Concurrency - Techniques - Task queue and scheduling - To do app example]] 
# 1. Frontend concurrency with React
What we can implement:
## Pessimistic locking
We can implement a client-side version of the pessimistic locking ([[Software Engineering - Concurrency - Techniques - Pessimistic locking|link]]) (implemented in React instead of database):
```javascript
const lockedTasks = useRef(new Set<number>());

async function updateTask(taskId: number, status: TaskStatus) {
    if (lockedTasks.current.has(taskId)) {
        return;
    }

    lockedTasks.current.add(taskId);

    try {
        await api.updateTask(taskId, status, token);
    } finally {
        lockedTasks.current.delete(taskId);
    }
}
```

Here `lockedTasks` indicates which tasks are locked and can't be modified.

More info about this technique - [[Software Engineering - Concurrency - Techniques - Pessimistic locking|link]].
## Queue and executing tasks one by one
We can create a queue to perform operations on a task one by one ([[Software Engineering - Concurrency - Techniques - Task queue and scheduling|link]]) like this:
```javascript
const taskQueues = useRef(new Map<number, Promise<void>>());

function enqueueTaskOperation(
    taskId: number,
    operation: () => Promise<void>
) {
    const previous = taskQueues.current.get(taskId) ?? Promise.resolve();

    const current = previous
        .catch(() => {}) // Allow queue to continue after previous failure
        .then(operation);

    taskQueues.current.set(taskId, current);

    return current.finally(() => {
        if (taskQueues.current.get(taskId) === current) {
            taskQueues.current.delete(taskId);
        }
    });
}

// Now use the same queue for updates and deletes:
function updateTask(taskId: number, status: TaskStatus) {
    return enqueueTaskOperation(taskId, async () => {
        await api.updateTask(taskId, status, token);
    });
}

function deleteTask(taskId: number) {
    return enqueueTaskOperation(taskId, async () => {
        await api.deleteTask(taskId, token);
        setTasks(prev => prev.filter(task => task.id !== taskId));
    });
}
```
## Submitting the same task after an error
We can use an idempotency key ([[Software Engineering - Concurrency - Techniques - Using an idempotency key|link]]) to prevent duplicate processing ([[Software Engineering - Concurrency - Race conditions - Duplicate processing|link]]).

There might be a situation where:
- User creates a task
- frontend sends a request to backend and task is created in the database
- some error occurs (e.g. frontend can't talk to backend) and the response from backend doesn't reach the frontend
- frontend assumes that the request failed and retries creating the same task
- the same task is created twice

To prevent this, when sending a request to create a task, we could add to this request a unique key and store it in the database together with the task data.
## Problems to think about
- we allow to create a new task before creating a previous one was completed. What if there will be too many tasks being created at the same time?
# 2. Backend concurrency with Spring Boot
Here we can practice actual multithreading.

Spring Boot with an embedded Tomcat server normally processes incoming HTTP requests using a pool of request-handling threads.

For example:
```
                    Spring Boot
                         |
                  Request thread pool
                  /       |       \
               Thread 1 Thread 2 Thread 3
                  |       |       |
               Create A Delete B Update C
                  |       |       |
                  └───────┴───────┘
                      Database
```

Different requests can execute concurrently without you explicitly creating threads.
## Introduce a race condition with a shared counter
We can count how many tasks have been created.
```java
@Service
public class TaskService {
    private int tasksCreated = 0;

    public Task createTask(...) {
        // Create and persist task
        tasksCreated++;

        return task;
    }

    public int getTasksCreated() {
        return tasksCreated;
    }
}
```

When sending a 100 concurrent requests, the counter might not equal to 100 because `tasksCreated++` is not atomic. Multiple threads can read the same value and overwrite each other's updates.

To fix it, we can use:

**Option 1: AtomicInteger** ([[Java - Concurrency tools - AtomicInteger|link]])
```java
private final AtomicInteger tasksCreated = new AtomicInteger(0);

tasksCreated.incrementAndGet();
```

**Option 2: synchronized** ([[Java - Concurrency tools - Synchronized|link]])
```java
private int tasksCreated = 0;

public synchronized void incrementTasksCreated() {
    tasksCreated++;
}
```

Note that this counter is shared only within one JVM instance. If we deploy multiple application replicas, each will have its own counter.
# 3. Backend concurrency with asynchronous execution
Using `@Async` ([[Java Spring - Creating a thread pool with `@Async`|link]]) we can explicitly run work in a separate thread pool.

For example:
```java
@Configuration
@EnableAsync
public class AsyncConfig {
    @Bean
    public Executor taskExecutor() {
        ThreadPoolTaskExecutor executor =
            new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(3);
        executor.setMaxPoolSize(5);
        executor.setQueueCapacity(10);
        executor.setThreadNamePrefix("task-worker-");

        executor.initialize();

        return executor;
    }
}
```

Then:
```java
@Async
public CompletableFuture<String> processTask(Long taskId) {
    try {
        Thread.sleep(5000);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        throw new RuntimeException(e);
    }

    return CompletableFuture.completedFuture(
        "Task " + taskId + " processed"
    );
}
```

Now we have a worker pool that processes tasks asynchronously.

We can experiment with:
- Pool size of 1 versus 3 versus 10.    
- Queue capacity.    
- What happens when 100 tasks arrive at once.    
- What happens when the queue fills up.    
- How to handle exceptions in asynchronous tasks.    
- How to return results to the frontend.    

One Spring-specific detail: `@Async` generally works through a Spring proxy, so calling an `@Async` method from another method within the same class won't activate asynchronous execution.
# 4. Simultaneous updates
Imagine the same task is open in two browser tabs.

Both tabs load:
```json
{
  "id": 10,
  "title": "Learn Spring",
  "status": "TODO"
}
```

Then:
- Tab A changes the status to `DONE`.    
- Tab B changes the status to `IN_PROGRESS`.    
- Both send a request to the backend.    

Depending on request timing, one update might overwrite the other.

This is a classic lost update problem.
## Optimistic locking
We can implement optimistic locking using the `@Version` annotation to prevent lost updates like described here - [[Java Spring Data - Optimistic locking with `@Version`]].

Using only the `@Version` annotation helps when Spring wants to perform to writes to a database at the same time.

When the client tries to perform two operations of updating data at the same time, they send two requests for that and the Spring service processes those requests one by one. In that case, we need additional mechanism to prevent updating the same task by multiple requests at the same time.

So there can be for example a situation where:
1. client makes a request A which retrieves task 1 with version 0
2. Before request A finishes, another request B is started and finished before the request A finishes:
	1. request B updates the task 1 and sets its version to 1
3. Request A continues and updates the task 1
4. Spring updates the task 1 in the database successfully

In this situation, Spring will update the task data twice because it was performing two updates one by one, not at the same time.

But the request A was trying to update a stale task - it started updating a task and before it was finished, this task was already updated by another request.
### Solution
To prevent a situation like this, when the client wants to update an object (i.e. a task), they would need to send together with the request information about the version of the object it wants to update. 

So the request could look like this:
```json
{
	taskID: ...,
	taskTitle: ...,
	version: ...
}
```

Then, the Spring backend could:
- read the task to update
- check the retrieved task's version and compare it with the version from the request
- progress with updating the task only if the version from the request matches the version in the database

For example, Spring method for updating a task could look like this:
```java
@Transactional
public TaskDtos.TaskResponse updateStatus(
    Long taskId,
    TaskDtos.UpdateTaskStatusRequest request,
    AuthenticatedUser currentUser
) {
    // read a task
    Task task = findOwnedTask(taskId, currentUser.id());

	// compare versions from the request and database
    if (!Objects.equals(task.getVersion(), request.version())) {
        throw new OptimisticLockingFailureException(
            "Task has been modified by another request"
        );
    }

	// update the task in the database
    task.changeStatus(request.status());

    return TaskDtos.TaskResponse.from(task);
}
```
## Pessimistic locking
We can implement pessimistic locking using the `@Version` annotation to prevent lost updates like described here - [[Java Spring Data - Pessimistic locking with `@Lock`]].
## Transaction isolation
We can use transaction isolation ([[Software Engineering - Concurrency - Techniques - Transaction isolation|link]]) using Spring `@Transactional` options like described here - [[Java Spring Data - Transaction isolation]].
