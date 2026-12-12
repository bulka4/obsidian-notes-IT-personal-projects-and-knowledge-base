Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]] [[_Java_Spring_MVC–REST_Controllers]]
#Java #ProgrammingLanguages #JavaSpring  #JavaSpringMVC-RESTControllers 

# Introduction
The `@ExceptionHandler` annotation tells Spring to use a specific method to handle exceptions that appear during processing controller requests (executing routes ([[Java Spring MVC - Rest Controllers - Creating routes (`@GetMapping`)|link]])).

When an exception occurs in a method, the rest of that method is not executed and instead a `@ExceptionHandler` method is called and executed.

The `@ExceptionHandler` method defines what HTTP response to sent.

For example, this function will handle the `MethodArgumentNotValidException` exceptions and it creates a HTTP response to sent using `ResponseEntity` ([[Java Spring MVC - Rest Controllers - `ResponseEntity` - Creating a HTTP response|link]]):
```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<Map<String, String>> handleValidationErrors(
	MethodArgumentNotValidException exception,
	HttpServletRequest request
) {
	Map<String, String> errors = new HashMap<>();

	exception.getBindingResult().getFieldErrors().forEach(error ->
		errors.put(error.getField(), error.getDefaultMessage())
	);

	return ResponseEntity
		.badRequest()
		.body(errors);
}
```
# The `request` argument
The `request` argument will be automatically provided by Spring.
# Example
For example, it can be used to handle invalid request arguments like shown here - [[Java Spring MVC - Rest Controllers - Handling exceptions - Invalid request arguments]].
# How to debug it
To see whether an exception handler annotated with `@ExceptionHandler` was used, we can set up in `application.properties`: 
```
logging.level.org.springframework.security=TRACE
```

this will show additional logging in the console and when an exception handler is used, we should see in the console information about it.

For example, for a handler for the `BadCredentialsException` exception, like this:
```java
@ExceptionHandler(BadCredentialsException.class)
public ResponseEntity<ApiError> handleBadCredentials(
		BadCredentialsException exception,
		HttpServletRequest request
)
```

we will see in the console:
```
.m.m.a.ExceptionHandlerExceptionResolver : Resolved [org.springframework.security.authentication.BadCredentialsException: Bad credentials]
```