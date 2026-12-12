Tags: [[_Java]] [[__Programming_languages]]
#Java #ProgrammingLanguages 

# Introduction
For debugging, we can create a logger that prints logs. In a class where we want to print logs, we define `Logger log`:
```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class MyService {

    private static final Logger log =
        LoggerFactory.getLogger(MyService.class);

    public void doSomething() {
        log.debug("Operation started");
        log.info("Operation completed");
    }
}
```

It provides methods:

|Method|Typical purpose|Example|
|---|---|---|
|`trace()`|Extremely detailed execution flow|Entering internal method|
|`debug()`|Debugging and implementation details|Starting database lookup|
|`info()`|Normal significant events|User logged in|
|`warn()`|Unexpected but recoverable situations|Invalid login attempt|
|`error()`|Failures requiring attention|Database operation failed|

In the `application.properties` file, we can specify level of logging which specifies which logs will be printed in the console:
```
logging.level.root=INFO
logging.level.com.example.app=DEBUG
```

Available levels and which logs they make visible:

|Configured level|TRACE|DEBUG|INFO|WARN|ERROR|
|---|---|---|---|---|---|
|`TRACE`|Yes|Yes|Yes|Yes|Yes|
|`DEBUG`|No|Yes|Yes|Yes|Yes|
|`INFO`|No|No|Yes|Yes|Yes|
|`WARN`|No|No|No|Yes|Yes|
|`ERROR`|No|No|No|No|Yes|
|`OFF`|No|No|No|No|No|
