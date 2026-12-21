Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
This is an example of how to implement a task queue and scheduling ([[Software Engineering - Concurrency - Techniques - Task queue and scheduling|link]]) in an app for creating a to-do list with tasks. 

The purpose is to limit the number of requests that the backend process simultaneously.

This can be implemented in two different ways:
- In the frontend - limit the number of requests sent at once to the backend
- In the backend - limit the number of requests that the backend processes at once when it receives too many of them
## 1. Frontend scheduler using a concurrency limit
### Option A: Use a library
A popular library for this is p-limit.

Install:
```
npm install p-limit
```

Example:
```typescript
import pLimit from "p-limit";

const limit = pLimit(10);

async function deleteTasks(taskIds: number[]) {
    const results = await Promise.allSettled(
        taskIds.map(id =>
            limit(() => api.deleteTask(id, token))
        )
    );

    return results;
}
```

What happens:
- 100 deletion operations are scheduled.    
- Only 10 execute simultaneously.    
- As one finishes, the next starts.    
- `Promise.allSettled` waits until every operation has finished, whether successful or failed.    
- You get an individual result for each deletion.    

You could add UI features such as:
- Progress: 35/100 deleted.    
- Number of active requests.    
- Number of queued requests.    
- Number of failures.    
- Cancel remaining queued operations.
### Option B: Implement your own frontend scheduler
This is useful if you want to practice concurrency rather than rely on a library.

You could create a reusable function:
```typescript
async function processQueue<T>(
    items: T[],
    concurrency: number,
    processItem: (item: T) => Promise<void>
) {
    let nextIndex = 0;

    async function worker() {
        while (nextIndex < items.length) {
            const index = nextIndex++;
            await processItem(items[index]);
        }
    }

    const workers = Array.from(
        { length: concurrency },
        () => worker()
    );

    await Promise.all(workers);
}
```

Usage:
```typescript
await processQueue(
    taskIds,
    10,
    id => api.deleteTask(id, token)
);
```

This creates 10 workers. Each worker takes the next available task from the queue and processes it. When it finishes, it takes another.

You can extend it with error handling, cancellation, retries, and progress reporting.
### Queue and executing tasks one by one
We can create a queue to perform operations on a task one by one like this:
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
## 2. Backend scheduler in Spring Boot
There are several approaches.
### Option A: Bounded thread pool
Spring can use a `ThreadPoolTaskExecutor` ([[Java Spring - Creating a thread pool with `@Async`|link]]) with a fixed number of worker threads and a bounded queue.

For example:
```java
executor.setCorePoolSize(10);
executor.setMaxPoolSize(10);
executor.setQueueCapacity(100);
```

You can submit deletion jobs to this executor.

10 jobs execute simultaneously, while up to 100 additional jobs wait in the queue. Further submissions need an explicit rejection or backpressure policy.

This is useful for practicing:
- Thread pools    
- Task scheduling    
- Queue capacity    
- Rejection policies    
- Concurrent execution    

However, an in-memory queue is lost if the application restarts.
### Option B: Persistent job queue
A more realistic architecture is to store jobs in a database or message broker:
- **React** - Submit bulk deletion request
- **Spring Boot API** - Accept jobs and return operation ID
- **Persistent queue** - Database table, RabbitMQ, Kafka, etc.
- **Worker 1** - Process jobs
- **Worker 10** - Process jobs

For example:
1. React requests deletion of 100 tasks.    
2. Spring creates a bulk operation and stores 100 deletion jobs.    
3. Spring returns `202 Accepted` and an operation ID.    
4. Workers process jobs with a concurrency limit of 10.    
5. React periodically queries operation status.    
6. Spring reports progress and failures.    

This is a good exercise in background processing and distributed systems.