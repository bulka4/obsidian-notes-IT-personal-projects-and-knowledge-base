Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]]
#Java #ProgrammingLanguages #JavaSpring 

# Introduction
Using `@Async` we can create a separate thread pool, configure it and run tasks using its threads.
# Configuring executor
In one configuration class we define executors that define how async operations will be executed:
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
# Defining async methods
In other classes we can define methods annotated with `@Async` that will be executed asynchronously using an executor from the configuration:
```java
public class Service{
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
}
```
# How does Spring know which executor to use?
Spring discovers the executor bean in its application context.

By default, Spring looks for an executor named `taskExecutor` (or an appropriate unique `TaskExecutor` bean) when configuring asynchronous execution.

Therefore, your configuration applies to `@Async` methods across the application, not just methods in the configuration class.
# How to use different executors
If we define multiple executors:
```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean("taskExecutor")
    public Executor taskExecutor() {
        ...
    }

    @Bean("notificationExecutor")
    public Executor notificationExecutor() {
        ...
    }
```

then when we create an async method, we can specify which executor to use:
```java
@Async("notificationExecutor")
public CompletableFuture<String> sendNotification() {
    return CompletableFuture.completedFuture("Sent");
}

@Async("notificationExecutor")
public CompletableFuture<String> sendNotification() {
    return CompletableFuture.completedFuture("Sent");
}
```
# Returned value
An `@Async` method must return a variable of one of those types:
- `void`    
- `Future`    
- `CompletableFuture`
## Option A: `void`
If you don't need to return a result:
```java
@Async
public void processTask(Long taskId) {
    // Processing...
}
```

The caller doesn't get a future representing completion of the task.

This is useful for fire-and-forget operations, although handling exceptions requires additional consideration.
## Option B: `CompletableFuture.completedFuture()`
If you perform the work synchronously inside the asynchronous method and want to return its result:
```java
@Async
public CompletableFuture<String> processTask(Long taskId) {

    String result = "Task " + taskId + " processed";

    return CompletableFuture.completedFuture(result);
}
```

The work is performed by the executor's worker thread. Once the result is calculated, you wrap it in a completed future.
## Option C: `CompletableFuture.supplyAsync()`
You can also create a future that performs an operation asynchronously:
```java
public CompletableFuture<String> processTask(Long taskId) {

    return CompletableFuture.supplyAsync(() -> {
        // Processing...
        return "Task " + taskId + " processed";
    });
}
```

Here, `supplyAsync()` itself schedules the operation on an executor (the common ForkJoinPool by default, unless you provide another executor).

You generally wouldn't combine this with `@Async` unnecessarily, because that would introduce two separate asynchronous scheduling mechanisms.