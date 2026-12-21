Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
A thread pool is a mechanism for managing and reusing a group of threads instead of creating a new thread every time you want to execute a task.

Imagine your application receives 100 tasks that need to be processed asynchronously.

Without a thread pool:
- You might create 100 threads.    
- Each thread executes one task.    
- After finishing, each thread terminates.    
- Creating and destroying threads repeatedly introduces overhead.    

With a thread pool:
- You create a pool containing, for example, 5 threads.    
- You submit 100 tasks to the pool.    
- The 5 threads execute tasks.    
- When a thread finishes one task, it takes another task from the queue.    
- You reuse the same threads until the pool is shut down.
# What does a thread pool control?
A thread pool usually gives you control over several parameters:

|Parameter|Meaning|
|---|---|
|Core pool size|Number of worker threads normally maintained|
|Maximum pool size|Maximum number of worker threads allowed|
|Queue capacity|Maximum number of tasks waiting for execution|
|Keep-alive time|How long excess idle threads remain alive|
|Rejection policy|What happens when the pool cannot accept more tasks|
# Comparison to semaphore
- Semaphore ([[Software Engineering - Concurrency - Techniques - Semaphores|link]]): limits how many threads can access a particular resource or enter a particular section of code simultaneously.
- Thread pool: manages a collection of reusable threads and controls how many tasks can execute concurrently using those threads.