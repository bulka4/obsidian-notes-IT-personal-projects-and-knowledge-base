Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring_Data]] [[_Java_Spring]]
#Java #ProgrammingLanguages #JavaSpringData #JavaSpring 

# Introduction
Using `@Lock` annotation, we can implement the pessimistic locking ([[Software Engineering - Concurrency - Techniques - Pessimistic locking|link]]). It causes that when a set of records is being modified by one process, other processes can't modify the same records.
- So records are being locked. 
- When a set of records is locked, other records can be modified at the same time by other processes.

We use `@Lock` on a function that reads data from a database. After reading data, it is locked.

If we have a transaction where we read data, modify it and save it, then the lock is held until the transaction commits or rolls back.

For example, in an app for creating a to-do list with tasks, we might have such a function for reading task data:
```java
public interface TaskRepository extends JpaRepository<Task, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT t FROM Task t WHERE t.id = :taskId AND t.user.id = :userId")
    Optional<Task> findOwnedTaskForUpdate(
        @Param("taskId") Long taskId,
        @Param("userId") Long userId
    );
}
```

and a transaction for updating a task:
```java
@Transactional
public TaskDtos.TaskResponse updateStatus(
    Long taskId,
    TaskDtos.UpdateTaskStatusRequest request,
    AuthenticatedUser currentUser
) {
    Task task = taskRepository
        .findOwnedTaskForUpdate(taskId, currentUser.id())
        .orElseThrow(() -> new ResourceNotFoundException("Task not found"));

    task.changeStatus(request.status());

    return TaskDtos.TaskResponse.from(task);
}
```
# Different lock modes
JPA provides several lock modes.

|Lock mode|Meaning|
|---|---|
|`PESSIMISTIC_READ`|Requests a shared/read lock that prevents conflicting modifications|
|`PESSIMISTIC_WRITE`|Requests a write lock that prevents conflicting access by other transactions|
|`PESSIMISTIC_FORCE_INCREMENT`|Acquires a pessimistic lock and forces a version increment on a versioned entity|
# What if the second request waits too long?
Pessimistic locking introduces new problems:
- Transactions may block waiting for locks.    
- Long-running transactions can reduce throughput.    
- Two transactions can deadlock if each holds a lock the other needs.    
- Lock timeouts can occur.

For example, if you acquire a lock and then perform a slow operation or call an external API before committing, other requests may remain blocked for a long time.

So it's generally best to keep transactions short.