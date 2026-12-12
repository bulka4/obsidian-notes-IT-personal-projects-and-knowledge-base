Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring_Data]] [[_Java_Spring]]
#Java #ProgrammingLanguages #JavaSpringData #JavaSpring 

# Introduction
We can configure transaction isolation ([[Software Engineering - Concurrency - Techniques - Transaction isolation|link]]) using the `isolation` attribute of `@Transactional`.

Spring provides constants corresponding to the standard database isolation levels.
# Configuring isolation on a method
For example:
```
@Transactional(isolation = Isolation.READ_COMMITTED)
public void updateTask(Long taskId) {
    Task task = taskRepository.findById(taskId)
            .orElseThrow();

    task.changeStatus();
}
```

Here, the transaction runs with `READ_COMMITTED` isolation.

Other available options:
```
@Transactional(isolation = Isolation.READ_UNCOMMITTED)
@Transactional(isolation = Isolation.READ_COMMITTED)
@Transactional(isolation = Isolation.REPEATABLE_READ)
@Transactional(isolation = Isolation.SERIALIZABLE)
```

You can import:
```
import org.springframework.transaction.annotation.Transactional;
import org.springframework.transaction.annotation.Isolation;
```
# Configuring isolation for an entire service
You can also put `@Transactional` on the class:
```
@Service
@Transactional(isolation = Isolation.READ_COMMITTED)
public class TaskService {

    public void updateTask(Long taskId) {
        // ...
    }

    public void deleteTask(Long taskId) {
        // ...
    }
}
```

All public methods will use that transaction configuration by default.

You can override it on individual methods:
```
@Transactional(isolation = Isolation.SERIALIZABLE)
public void importantOperation() {
    // ...
}
```
# Important: isolation applies when a transaction starts
There is one important detail.

Suppose you have:
```
@Transactional
public void methodA() {
    methodB();
}

@Transactional(isolation = Isolation.SERIALIZABLE)
public void methodB() {
    // ...
}
```

By default, Spring uses `Propagation.REQUIRED`.

This means `methodB()` joins the transaction already started by `methodA()`.

Consequently, its `SERIALIZABLE` setting does not change the isolation level of the existing transaction. The isolation level is determined when the transaction starts.

If you need a separate transaction, you can use `Propagation.REQUIRES_NEW`, but that has different semantics because it suspends the existing transaction and starts another one.
# What about database configuration?
Spring requests the isolation level from the underlying transaction manager. The actual behavior depends on your database.

For example:
- PostgreSQL supports all four standard isolation levels, although `READ_UNCOMMITTED` behaves like `READ_COMMITTED`.
- MySQL InnoDB supports all four, with `REPEATABLE_READ` as its default.
- SQL Server supports all four, with `READ_COMMITTED` as its default.

The database ultimately implements the isolation guarantees.