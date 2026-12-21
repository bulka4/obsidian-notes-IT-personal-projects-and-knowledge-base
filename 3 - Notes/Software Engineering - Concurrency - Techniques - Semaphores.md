Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
A semaphore is a synchronization mechanism that controls how many execution paths ([[Software Engineering - Execution path|link]]) / threads / services can execute a specific part of code at the same time.

This way we can control for example how many threads accesses some resource (e.g. a file, database, external API) at the same time.

This can refer to threads within a single application or to multiple applications.

Unlike a mutex ([[Software Engineering - Concurrency - Mutex|link]]):
- Mutex → allows only one thread at a time.
- Semaphore → allows N threads at a time.
# Example
Limit access to a database connection pool with 5 connections.
```
Semaphore count = 5

Thread A → takes one slot (count = 4)
Thread B → takes one slot (count = 3)
Thread C → takes one slot (count = 2)
...
Thread F → waits (count = 0)
```

When a thread finishes:
```
Thread A releases slot (count = 1)
Thread F can continue
```
# Common uses
- Limit the number of concurrent requests.
- Control access to a limited resource (database connections, API rate limits, worker threads).
- Prevent too many tasks from running simultaneously.
# Alternative solutions
Sometimes instead of using Semaphores, it is better to use dedicated tools that controls access to one specific type of resource, for example:
- Limit concurrent database connections - we can use HikariCP connection pool
# Example implementation
- In Java - [[Java - Concurrency tools - Semaphores]] 
# Comparison to Thread pool
- Semaphore: limits how many threads can access a particular resource or enter a particular section of code simultaneously.
- Thread pool ([[Software Engineering - Concurrency - Techniques - Thread pools|link]]) : manages a collection of reusable threads and controls how many tasks can execute concurrently using those threads.