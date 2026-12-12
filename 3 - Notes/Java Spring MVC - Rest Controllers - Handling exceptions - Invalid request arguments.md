Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]] [[_Java_Spring_MVC–REST_Controllers]]
#Java #ProgrammingLanguages #JavaSpring  #JavaSpringMVC-RESTControllers 

# Introduction
invalid request arguments raises the `MethodArgumentNotValidException` exception. To handle it, we can use `@RestControllerAdvice` ([[Java Spring MVC - Rest Controllers - Handling exceptions - `@RestControllerAdvice` - Central exception handling|link]]) and `@ExceptionHandler` ([[Java Spring MVC - Rest Controllers - Handling exceptions - `@ExceptionHandler`|link]]).

For example, in a route like this:
```java
public final class AuthDtos {
    private AuthDtos() {}

    public record RegisterRequest(
            @NotBlank @Email @Size(max = 254) String email,
            @NotBlank @Size(min = 8, max = 72) String password
    ) {}
}

@PostMapping("/register")
@ResponseStatus(HttpStatus.CREATED)
public AuthDtos.AuthResponse register(
	@Valid @RequestBody AuthDtos.RegisterRequest request
)
```

the `password` parameter in the request must have at least 8 characters.

If this route receives a request with too short password, for example:
```json
{
    "email": "invalid-email",
    "password": "123"
}
```

it will throw the `MethodArgumentNotValidException` exception. We can define handling for this exception like this:
```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidationErrors(
        MethodArgumentNotValidException exception
    ) {
        Map<String, String> errors = new HashMap<>();

        exception.getBindingResult().getFieldErrors().forEach(error ->
            errors.put(error.getField(), error.getDefaultMessage())
        );

        return ResponseEntity
            .badRequest()
            .body(errors);
    }
}
```

then Spring:
1. Reads the HTTP request body.
2. Converts the JSON into a `RegisterRequest` object.
3. Detects the `@Valid` annotation.
4. Validates the object's fields using the validation annotations.
5. Discovers that the email and password are invalid.
6. Throws `MethodArgumentNotValidException`.
7. `handleValidationErrors` is called to handle this exception
# `getBindingResult()` and `getFieldErrors()`
`exception.getBindingResult()` returns a `BindingResult` containing information about validation and binding errors.

`getFieldErrors()` returns a list of `FieldError` objects. Each `FieldError` represents a validation error associated with a particular field.

For example, we might have two errors:
- `FieldError` 1
	- `getField()` → `"email"`
	- `getDefaultMessage()` → `"Invalid email format"`
- `FieldError` 2
	- `getField()` → `"password"`
	- `getDefaultMessage()` → `"Password must contain at least 8 characters"`
# `ResponseEntity` - Creating the HTTP response
We use the `ResponseEntity` ([[Java Spring MVC - Rest Controllers - `ResponseEntity` - Creating a HTTP response|link]]) to create a HTTP response:
```java
return ResponseEntity
    .badRequest()
    .body(errors);
```

This creates an HTTP response with:
- Status: `400 Bad Request`    
- Body: the `errors` map serialized as JSON.    

The actual HTTP response will look approximately like this:
```http
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
    "email": "Invalid email format",
    "password": "Password must contain at least 8 characters"
}
```