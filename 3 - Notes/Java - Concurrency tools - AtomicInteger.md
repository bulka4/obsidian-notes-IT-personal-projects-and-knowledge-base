Tags: [[_Java]] [[__Programming_languages]]
#Java #ProgrammingLanguages 

# Introduction
The `AtomicInteger` helps to read and update an integer safely when multiple threads access it concurrently.

It helps to avoid a problem, for example when two threads want to increase an integer:
```java
int counter = 0;

// Thread A
counter++;

// Thread B
counter++;
```

If both threads do this operation at the same time, the resulting value of the `counter` will be 1 instead of 2. That's because what `counter++` does is:
1. Read the current value.    
2. Add 1.    
3. Write the new value.

If both threads to this at the same time, then:
- Thread 1:
	- reads value 0
	- adds 1
	- saves `counter = 1`
- Thread 2:
	- reads value 0
	- adds 1
	- saves `counter = 1`

When using `AtomicInteger`, before saving a new value, a thread checks whether the value of the variable, that it wants to update, is still the same as at the beginning of performing the operation.

So the process can look like this:
- Thread 1 - start operation - reads 0 and calculates 1
- Thread 2 - start operation - reads 0 and calculates 1
- Thread 1 - check if the current value is still 0 - it is, set it to 1
- Thread 2 - check if the current value is still 0 - it is not (it was changed by the Thread 1), operations fails and retries
- Thread 2 - retries the operation - reads 1 and calculates 2
- Thread 2 - check if the current value is still 1 - it is, set it to 2