Tags: [[__Programming_languages]]
#ProgrammingLanguages 

# Introduction
A stream is an abstraction representing a flow of data from one place to another. It is a flow where data is split into multiple parts and those parts are sent one by one.
# Why to use streams
It is useful when we need to transfer a lot of data from one place to another. There are two approaches:

**Approach A: Transfer everything at once**
You read the entire 1 GB file into memory, store it in a variable, and then transfer it.

**Approach B: Use a stream**
You read a small portion of the file, transfer it, read another portion, transfer it, and repeat until the entire file has been transferred.

Using streams, we don't need to load into memory all the data that we want to transfer at once.
# Stream is not a variable
A stream is not a variable an object that represents a data flow and provides methods for reading or writing data.

We can store a reference to a stream in a variable, for example in Java:
```java
OutputStream outputStream = response.getOutputStream();
```

Here:
- `OutputStream` is a Java class (actually an abstract class).
- `outputStream` is a variable.
- The variable references an object representing an output stream.
# Reading data from a stream
Usually, a stream:
- doesn't have all the data available at once but it makes a part of data available to read and later it prepares another part of data
- when we read a part of data, usually this part can't be read again from the stream (it is deleted from the stream). But this is configurable, we can be able to read the same part of data multiple times.