Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]]
#Java #ProgrammingLanguages #JavaSpring 

# Introduction
When we want to create an object and register it as a bean, and we want to provide arguments for the constructor of that object, we can use the `@Value` annotation:
```java
@Component
public class AuthService {
    private final String applicationName;

    public AuthService(
        @Value("${app.name}") String applicationName
    ) {
        this.applicationName = applicationName;
    }
}
```

the `app.name` value comes from the `application.properties` file:
```
app.name=MyApplication
```
