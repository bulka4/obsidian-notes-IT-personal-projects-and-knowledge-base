Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring_Data]] [[_Java_Spring]]
#Java #ProgrammingLanguages #JavaSpringData #JavaSpring 

# Introduction
Using the `@Version` annotation we can implement optimistic locking to handle lost update problems ([[Software Engineering - Concurrency - Race conditions - Lost update|link]]).

We add a field with this annotation to a table:
```java
@Entity
@Table(name = "tasks")
public class Task {
	@Version
    private Long version;
    ...
}
```

The `@Version` annotation tells Hibernate that this field is used for optimistic locking.

We also need a corresponding column in your database:
```sql
ALTER TABLE tasks
ADD COLUMN version BIGINT NOT NULL DEFAULT 0;
```

Hibernate manages this field automatically.
# How optimistic locking works
Imagine two users (or two requests from the same user) read the same task.

Initially, the database contains:

|id|status|version|
|---|---|---|
|1|todo|0|

What happens is:
- Both requests A and B retrieve the task and see version `0`.
- Request A commits first, changes the status and sets the version to 1
- Request B tries to commit later
	- it expects version = 0
	- actual version in the database is 1 (changed already by the request A)
	- commit fails because versions don't match

How does Hibernate detect this?

When Request A updates the task, Hibernate executes SQL conceptually equivalent to:
```sql
UPDATE tasks
SET status = 'in_progress',
    version = 1
WHERE id = 1
  AND version = 0;
```

Notice the `WHERE version = 0` condition.

The update succeeds because the database still contains version `0`.

When Request B tries to update the same task, Hibernate executes something equivalent to:
```sql
UPDATE tasks
SET status = 'done',
    version = 1
WHERE id = 1
  AND version = 0;
```

But the database now contains version `1`.

Therefore, zero rows are updated.

Hibernate detects this and throws an optimistic locking exception (typically `OptimisticLockException` or a Spring-translated exception such as `ObjectOptimisticLockingFailureException`).

**The important part:** The database update only succeeds if the version hasn't changed since the entity was read.
# Scenarios to consider
Different scenarios worth to consider when using `@Version` to prevent lost update:
## Client makes two requests at once
### Problem
Let's assume that we have a client (frontend) and a Java Spring service (backend) that handles requests from that client. This is an app for creating a to-do list with tasks.

The `@Version` mechanism itself helps only when the Spring service tries to run two operations updating the same entry in a database table at the same time.

But there can be a situation when the client tries to perform two operations of updating data at the same time, they send two requests for that and the Spring service processes those requests one by one.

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
