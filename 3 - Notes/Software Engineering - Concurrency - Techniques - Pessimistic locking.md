Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
Pessimistic locking is a technique where we prevent multiple processes from concurrently modifying the same database entry by acquiring a database lock before modifying it.

Every time a process wants to update an entry, it:
- starts a database transaction    
- retrieves the entry from the database and acquires a lock on it    
- modifies the entry    
- saves the changes and commits the transaction    
- the lock is released when the transaction finishes    

If another process tries to acquire a conflicting lock on the same entry, it must wait until the first process releases its lock (or until a timeout or error occurs).
# **Example**
For example, we might have an app for creating a to-do list with tasks and two users (or two requests from the same user) trying to update the same task.

Initially, the database contains:

|id|status|
|---|---|
|1|todo|

What happens is:
- Request A starts a transaction.    
- Request A retrieves Task 1 and acquires a write lock.    
- Request B starts a transaction.    
- Request B tries to retrieve Task 1 and acquire a write lock, but must wait because Request A already holds one.    
- Request A changes the status to `in_progress`.    
- Request A commits the transaction, and the database releases its lock.    
- Request B now acquires the lock and retrieves the task.    
- Request B changes the status to `done`.    
- Request B commits the transaction and releases the lock.    

The important part is that Request B cannot proceed with its locked operation until Request A releases the lock, so the two requests don't concurrently perform conflicting updates to the same entry.
# Example implementation in Java
In Java, we can implement this using the `@Lock` Spring annotation - [[Java Spring Data - Pessimistic locking with `@Lock`]].
# Client-side pessimistic locking
What we described so far is pessimistic locking implemented at the database level. We can implement also the same on the client side who is interacting with the database.

For example, in an app for creating a to-do list with tasks, we can prevent from updating the same task (a database entry) by two operations at the same time in the following way:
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