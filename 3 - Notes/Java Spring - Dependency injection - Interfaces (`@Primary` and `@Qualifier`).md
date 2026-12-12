Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]]
#Java #ProgrammingLanguages #JavaSpring 

# Introduction
We can also create an interface and multiple implementations registered as beans, and use this interface as a dependency. Spring will then automatically inject one of its implementations.

For example, we can have an interface and implementations like this:
```java
public interface NotificationService {
    void send(String message);
}

@Service
public class EmailNotificationService implements NotificationService {

    @Override
    public void send(String message) {
        System.out.println("Sending email: " + message);
    }
}

@Service
@Primary
public class SmsNotificationService implements NotificationService {

    @Override
    public void send(String message) {
        System.out.println("Sending SMS: " + message);
    }
}
```

When we need dependency injection:
```java
public TaskService(NotificationService notificationService) {
    this.notificationService = notificationService;
}
```

Spring will choose the implementation marked with `@Primary`.

Or, we can use `@Qualifier` to specify which implementation to use:
```java
@Service
public class TaskService {

    private final NotificationService notificationService;

    public TaskService(
        @Qualifier("emailNotificationService")
        NotificationService notificationService
    ) {
        this.notificationService = notificationService;
    }
}
```

Now Spring will use the `emailNotificationService` implementation even though another implementation is marked with `@Primary`.