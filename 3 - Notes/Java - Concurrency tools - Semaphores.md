Tags: [[_Java]] [[__Programming_languages]]
#Java #ProgrammingLanguages 

# Introduction
To implement semaphores ([[Software Engineering - Concurrency - Techniques - Semaphores|link]]), we can use the Java's built-in `Semaphore` class (`java.util.concurrent.Semaphore`). 

We can create a semaphore as a Spring bean and inject it into services that need to limit concurrent operations.
# Create a semaphore bean
For example, let's limit the number of concurrent operations accessing a particular database to 5.
```java
@Configuration
public class ConcurrencyConfig {

    @Bean
    public Semaphore databaseSemaphore() {
        return new Semaphore(5);
    }
}
```

The argument `5` means that the semaphore has 5 permits. Up to 5 threads can acquire permits simultaneously.
## Use it in a service
For example, we can use it in a service that reads task data from a database. This way we control how many threads at the same time can execute the `getTask()` function:
```java
@Service
public class TaskService {

    private final Semaphore databaseSemaphore;
    private final TaskRepository taskRepository;

    public TaskService(
		Semaphore databaseSemaphore,
		TaskRepository taskRepository
	) {
        this.databaseSemaphore = databaseSemaphore;
        this.taskRepository = taskRepository;
    }

    public Task getTask(Long id) {
        try {
            databaseSemaphore.acquire();

            try {
                return taskRepository.findById(id)
                        .orElseThrow();
            } finally {
                databaseSemaphore.release();
            }

        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new RuntimeException(e);
        }
    }
}
```

What happens here?
1. A thread wants to execute a database operation.    
2. It attempts to acquire a semaphore permit.    
3. If a permit is available, it proceeds.    
4. If all 5 permits are occupied, the thread waits.    
5. When another operation finishes, it releases its permit.    
6. A waiting thread can acquire that permit and proceed.    

The `finally` block is important because it ensures the permit is released even if the database operation throws an exception.
# What if you want to limit all database operations?
You could create a reusable method to avoid repeating the semaphore logic.

For example:
```java
@Component
public class DatabaseAccessLimiter {

    private final Semaphore semaphore = new Semaphore(5);

    public <T> T execute(Supplier<T> operation) {
        try {
            semaphore.acquire();

            try {
                return operation.get();
            } finally {
                semaphore.release();
            }

        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new RuntimeException(e);
        }
    }
}
```

Then use it in your service:
```java
public Task getTask(Long id) {
    return databaseAccessLimiter.execute(
        () -> taskRepository.findById(id).orElseThrow()
    );
}
```

You could use the same limiter in multiple services by injecting the same Spring bean.
# Alternative solutions
Sometimes instead of using Semaphores, it is better to use dedicated tools that controls access to one specific type of resource, for example:
- Limit concurrent database connections - we can use HikariCP connection pool