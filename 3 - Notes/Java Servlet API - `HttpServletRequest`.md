Tags: [[_Java]] [[__Programming_languages]] [[_Java_Servlet]]
#Java #ProgrammingLanguages #JavaServlet 
# Introduction
Represents an incoming HTTP request sent by a client (browser, mobile application, another backend, etc.).

It's available wherever you need to inspect information about an incoming request.

Common applications:
- Authentication: retrieving credentials, JWT tokens, API keys.
- Authorization: checking information about the request or authenticated user.
- Logging: recording request URLs, HTTP methods, headers, and client information.
- Request processing: reading query parameters, headers, and request bodies.
- Localization: retrieving language preferences from request headers.
- Tracing: retrieving correlation IDs or trace IDs.

Example usage together with Spring MVC REST controller ([[Java Spring MVC - Rest Controllers - Rest Controller (`@RestController`)|link]]):
```java
@RestController
@RequestMapping("/api")
public class ExampleController {

    @GetMapping("/example")
    public String example(HttpServletRequest request) {
        String clientIp = request.getRemoteAddr();
        String userAgent = request.getHeader("User-Agent");

        return "IP: " + clientIp + ", Agent: " + userAgent;
    }
}
```

You can inject `HttpServletRequest` directly into a Spring MVC controller method.
# Comparison to `@RequestBody`
We can use `@RequestBody` ([[Java Spring MVC - Rest Controllers - Extracting information from HTTP requests to create route parameters - `@RequestBody`|link]]) instead `HttpServletRequest`. It comes from Spring MVC which is built on top of Java Servlet API. It is less flexible but often easier to use.

For example, using `HttpServletRequest` we can extract data from the request like this:
```java
@PostMapping("/login")
public ResponseEntity<?> login(HttpServletRequest request) throws IOException {

    String body = request.getReader()
        .lines()
        .collect(Collectors.joining());

    // You would need to deserialize the JSON yourself.
}
```

and we can do the same using `@RequestBody` like this:
```java
@PostMapping("/login")
public ResponseEntity<?> login(
    @RequestBody AuthDtos.LoginRequest request
) {
    String email = request.email();
    String password = request.password();

    // ...
}
```
