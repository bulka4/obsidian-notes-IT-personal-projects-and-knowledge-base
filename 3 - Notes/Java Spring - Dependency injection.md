Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]]
#Java #ProgrammingLanguages #JavaSpring 

# Introduction
When a method needs and argument of some class (a dependency class), we don't need to create an object of that dependency class and pass it to this method but Spring can do this automatically instead.

For example, when we have a class whose constructor has arguments of some classes:
```java
public class UserController {
    private final UserService userService;
    private final UserRepository userRepository;

    public UserController(
        UserService userService,
        UserRepository userRepository
    ) {
        this.userService = userService;
        this.userRepository = userRepository;
    }
}
```

we don't need to create objects of those classes and pass them as arguments:
```java
UserService userService = new UserService();
UserRepository userRepository = new UserRepository();
UserController userController = new UserController(
	userService,
	userRepository
);
```

We can just create an object of the `UserController` class:
```java
UserController userController = new UserController(
	userService,
	userRepository
);
```

and objects used as arguments `userService` and `userRepository` will be created automatically.
# When we can use it (requirements)
In order for this to work, dependency classes (`UserService` and `UserRepository`) and the method where we use them need to be registered as beans ([[Java Spring - Bean|link]]).

If we want to inject dependencies into a constructor method, then the class of that constructor needs to be registered as a bean.

For example:
```java
// Register `UserController` as a bean by using the `@Component` annotation
@Component
public class UserController {...}

// Register the `UserService` bean
@Component
public class UserService {
    public void sayHello() {
        System.out.println("Hello!");
    }
}

// Register the `UserRepository` bean (created by the `userRepository` method)
@Configuration
public class AppConfig {
    @Bean
    public UserRepository userRepository() {
        return new UserRepository();
    }
}

public class UserRepository {
    public void findUsers() {
        System.out.println("Finding users...");
    }
}
```
# Interfaces (`@Primary` and `@Qualifier`)
[[Java Spring - Dependency injection - Interfaces (`@Primary` and `@Qualifier`)]]