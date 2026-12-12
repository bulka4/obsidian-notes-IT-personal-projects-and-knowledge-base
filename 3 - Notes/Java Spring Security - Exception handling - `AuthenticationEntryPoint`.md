Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]] [[_Java_Spring_Security]]
#Java #ProgrammingLanguages #JavaSpring #JavaSpeingSecurity 

# Introduction
`AuthenticationEntryPoint` is an interface used to handle authentication exceptions ([[Java Spring Security - Authentication and authorization exception handling|link]]) (not when authenticating fails, like providing invalid login, but when unauthenticated user tries to perform an action that requires authentication).

It is used to update the HTTP response that Spring Security will return when such authentication exception occurs.
# The `commence()` method
The `commence()` method is called by Spring Security when it needs to initiate an authentication response:
```java
public void commence(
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
We can also use an implementation of the `AuthenticationEntryPoint` interface in a custom filter ([[Java Spring Security - `SecurityFilterChain`|link]]).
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
public class ApiAuthenticationEntryPoint implements AuthenticationEntryPoint {
    private final ObjectMapper objectMapper;

    public ApiAuthenticationEntryPoint(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    @Override
    public void commence(
            HttpServletRequest request,
            HttpServletResponse response,
            AuthenticationException exception
    ) throws IOException {

        ApiError error = new ApiError(
            401,
            "Unauthorized",
            "Authentication is required or invalid",
            request.getRequestURI()
        );

        response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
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