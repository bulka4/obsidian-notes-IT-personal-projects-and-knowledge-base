Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]] [[_Java_Spring_MVC–REST_Controllers]]
#Java #ProgrammingLanguages #JavaSpring  #JavaSpringMVC-RESTControllers 

# Introduction
`@RestControllerAdvice` is a Spring annotation that allows you to define centralized exception handling for REST controllers.

Instead of handling exceptions separately in every controller method, you can define handlers in one class. Spring will automatically use them when matching exceptions are thrown while processing controller requests.

We can define exception handler methods in a `@RestControllerAdvice` class using for example the `@ExceptionHandler` ([[Java Spring MVC - Rest Controllers - Handling exceptions - `@ExceptionHandler`|link]]) annotation:
```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidationErrors(
        MethodArgumentNotValidException exception
    ) {
        ...
    }
}
```
# Example
For example, it can be used to handle invalid request arguments like shown here - [[Java Spring MVC - Rest Controllers - Handling exceptions - Invalid request arguments]].