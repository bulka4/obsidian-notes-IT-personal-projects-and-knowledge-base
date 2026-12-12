Tags: [[_Java]] [[__Programming_languages]]
#Java #ProgrammingLanguages 

# Introduction
The `synchronized` command ensures that only one thread at a time executes a block of code. It uses a lock (monitor) associated with an object or class.

For example:
```java
public class Counter {
    private int count = 0;

    public synchronized void increment() {
        count++;
    }

    public synchronized int getCount() {
        return count;
    }
}
```

When a thread calls `increment()`:
1. It tries to acquire the object's monitor lock.    
2. If the lock is free, it acquires it and enters the method.    
3. If another thread holds the lock, it waits.    
4. The thread executes `count++`.    
5. It exits the method and releases the lock.    
6. Another waiting thread can acquire it.    

Because `count++` is protected by the lock, concurrent calls cannot cause lost increments.