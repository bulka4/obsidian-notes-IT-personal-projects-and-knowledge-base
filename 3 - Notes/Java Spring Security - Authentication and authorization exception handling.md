Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]] [[_Java_Spring_Security]]
#Java #ProgrammingLanguages #JavaSpring #JavaSpeingSecurity 

# Introduction
To handle exceptions related to authentication and authorization in Spring Security, we can use interfaces such as:
- `AuthenticationEntryPoint` - ([[Java Spring Security - Exception handling - `AuthenticationEntryPoint`|link]]) Handles a request that requires authentication when the user isn't authenticated
- `AccessDeniedHandler` - ([[Java Spring Security - Exception handling - `AccessDeniedHandler`|link]]) Handles an authenticated user's attempt to access something they aren't authorized to access
- `AuthenticationFailureHandler` - Handles unsuccessful authentication attempts, such as failed username/password login. 
	- This is different from `AuthenticationEntryPoint`:
		- `AuthenticationEntryPoint`: the request needs authentication, but the user isn't authenticated.
		- `AuthenticationFailureHandler`: an authentication attempt was actually made and failed.
# Where to use them
Those interfaces are most commonly used in the `SecurityFilterChain` ([[Java Spring Security - `SecurityFilterChain`|link]]):
```java
SecurityFilterChain securityFilterChain(
	HttpSecurity http,
	AuthenticationEntryPoint authenticationEntryPoint,
	AccessDeniedHandler accessDeniedHandler,
	AuthenticationFailureHandler authenticationFailureHandler
) throws Exception {
	return http
		.exceptionHandling(exception -> exception
			.authenticationEntryPoint(authenticationEntryPoint)
			.accessDeniedHandler(accessDeniedHandler)
		)
		.formLogin(form -> form
		    .failureHandler(authenticationFailureHandler)
		);
```
- The `AuthenticationEntryPoint` and `AccessDeniedHandler` interfaces are used in the `HttpSecurity.exceptionHandling()` method which uses them in the `ExceptionTranslationFilter` filter
- The `AuthenticationFailureHandler` interface is used in the `HttpSecurity.formLogin()` method which uses them in the `UsernamePasswordAuthenticationFilter` filter
## Custom filters
We can also use those interfaces in a custom filter ([[Java Spring Security - `SecurityFilterChain`|link]]) and add this filter, for example in the `jwtFilter` filter like here:
```java
SecurityFilterChain securityFilterChain(
	HttpSecurity http,
	JwtAuthenticationFilter jwtFilter
) throws Exception {
	return http
		.addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
```

This `jwtFilter` can validate and parse a JWT token and `AuthenticationEntryPoint` in that filter can handle exceptions such as invalid or expired token.
## Using the same interfaces in multiple filters
We can use the same interface (e.g. `AuthenticationEntryPoint`) for exception handling in multiple filters. The first filter where an exception occurs, handles it.
# Important exception classes
The interfaces above are handlers. The following are examples of exceptions that can trigger authentication or authorization handling - [[Java Spring Security - Exception classes]].
# Related topics
1. [[Java Spring Security - Exception classes]]
2. [[Java Spring Security - Exception handling - `AuthenticationEntryPoint`]]
3. [[Java Spring Security - Exception handling - `AccessDeniedHandler`]]