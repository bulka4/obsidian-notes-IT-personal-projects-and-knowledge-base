Tags: [[_Java]] [[__Programming_languages]] [[_Java_Servlet]]
#Java #ProgrammingLanguages #JavaServlet 

# Introduction
Represents the sequence of filters through which an HTTP request passes. It can be used for example when working with filters in Spring Security ([[Java Spring Security - `SecurityFilterChain`|link]]).

Filters can perform operations before and after the request reaches the actual application endpoint.

For example, you might implement filters for:
- Request logging.
- Authentication.
- Request validation.
- Rate limiting.
- CORS handling.
- Request/response modification.
- Security checks.
A filter can decide whether to continue processing the request.

Example:
```java
public class LoggingFilter implements Filter {

    @Override
    public void doFilter(
        ServletRequest request,
        ServletResponse response,
        FilterChain chain
    ) throws IOException, ServletException {

        System.out.println("Request received");

        chain.doFilter(request, response);

        System.out.println("Response processed");
    }
}
```


Notice that you can execute code both before and after `chain.doFilter()`.

This is useful for measuring request processing time, logging responses, etc.