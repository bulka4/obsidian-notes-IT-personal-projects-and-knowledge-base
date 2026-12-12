Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
A race condition occurs when multiple concurrent operations access and modify shared data, and the final result depends on the timing or order in which those operations execute. This can refer to operations within a single application or to multiple applications.
# Examples
1. [[Software Engineering - Concurrency - Race conditions - Lost update]]
2. [[Software Engineering - Concurrency - Race conditions - Duplicate processing]]
3. [[Software Engineering - Concurrency - Race conditions - Out-of-order operations]]

## 
# How to prevent race conditions
Common techniques:
- **Locks / mutexes** → allow only one thread to access critical sections
- **Atomic operations** → operations that happen as one indivisible step
- **Immutable data** → avoid modifying shared state
- **Message passing** → avoid shared memory between components