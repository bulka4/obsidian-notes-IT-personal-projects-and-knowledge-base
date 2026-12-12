Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]] [[_Java_Spring_Security]]
#Java #ProgrammingLanguages #JavaSpring #JavaSpeingSecurity 

# Introduction
`AccessDeniedHandler` is an interface used to handle authorization exceptions ([[Java Spring Security - Authentication and authorization exception handling|link]]), when user tries to perform an operation for which they don't have the permission.

It is used to update the HTTP response that Spring Security will return when such authentication exception occurs.

For example, when we have an endpoint that requires the user to have a specific role:
```java
@PreAuthorize("hasRole('ADMIN')")
@GetMapping("/admin")
public String adminEndpoint() {
    return "Admin area";
}
```

and a user with an improper role tries to use this endpoint, then an implementation of the `AccessDeniedHandler` interface is used to send back a response informing about the lack of permissions (with a status 403).
# The `handle` method
The `handle()` method is called by Spring Security when it needs to initiate an authorization response:
```java
public void handle(
    HttpServletRequest request,
    HttpServletResponse response,
    AuthenticationException exception
)
```
Spring automatically provides three arguments:
- `request` – the incoming HTTP request.
- `response` – the HTTP response that you can modify.
- `exception` – information about why authentication failed

It can be used to update the response before it will be sent. It doesn't return the `response` variable, it just updates it.
# How to tell Spring to use it during authentication
## `HttpSecurity.exceptionHandling()`
To tell Spring to use our implementation of this interface during authentication, we can define it in the security filter chain ([[Java Spring Security - Security configuration|link]]), using the `HttpSecurity.exceptionHandling()` method:
```java
@Configuration
public class SecurityConfig {
    @Bean
    SecurityFilterChain securityFilterChain(
        HttpSecurity http,
        AuthenticationEntryPoint authenticationEntryPoint,
        AccessDeniedHandler accessDeniedHandler
    ) throws Exception {
        return http
            .exceptionHandling(exception -> exception
                .authenticationEntryPoint(authenticationEntryPoint)
                .accessDeniedHandler(accessDeniedHandler)
            )
    }
}
```
## Custom filter
We can also use an implementation of the `AccessDeniedHandler` interface in a custom filter ([[Java Spring Security - `SecurityFilterChain`|link]]).
# Example
For example, we can implement this interface like this:
```java
public record ApiError(
    int status,
    String error,
    String message,
    String path
) {}

@Component
public class ApiAccessDeniedHandler implements AccessDeniedHandler {
    private final ObjectMapper objectMapper;

    public ApiAccessDeniedHandler(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    @Override
    public void handle(
            HttpServletRequest request,
            HttpServletResponse response,
            AccessDeniedException exception
    ) throws IOException {

        ApiError error = new ApiError(
            403,
            "Forbidden",
            "You do not have permission to access this resource",
            request.getRequestURI()
        );

        response.setStatus(HttpServletResponse.SC_FORBIDDEN);
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);

        objectMapper.writeValue(response.getOutputStream(), error);
    }
}
```

here:
- `ObjectMapper` is used to convert Java objects into JSON and vice versa
- `response.setStatus` sets the status of the HTTP response
- `response.setContentType` sets the content type 
- `objectMapper.writeValue` writes the body 