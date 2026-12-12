Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
One thread updates a variable, but another thread does not see the new value because of memory caching or missing synchronization.

Example:
```
Thread A:
done = true

Thread B:
while (!done) { ... }
```

Thread B may never observe the update.