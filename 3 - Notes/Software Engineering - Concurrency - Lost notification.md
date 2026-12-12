Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
Example:
```
Thread A:
signal "work finished"

Thread B:
starts waiting for a signal from the Thread A AFTER the signal
```

As a result, thread B waits forever.