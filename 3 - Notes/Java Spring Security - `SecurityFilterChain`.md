Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]] [[_Java_Spring_Security]]
#Java #ProgrammingLanguages #JavaSpring #JavaSpeingSecurity 

# Introduction
The `securityFilterChain` object defines filters. Each request goes from one filter to another and at the end it reaches a controller's route (i.e. a method of a class annotated as `@RestController` ([[Java Spring MVC - Rest Controllers - Creating routes (`@GetMapping`)|link]])).

Each filter can:
- Perform its operation and pass the request to the next filter.
- Stop the chain and return an error response.
- Potentially modify the request or response.

A filter can perform operations such as:
- Inspect HTTP headers (e.g. Authorization).
- Authenticate users.
- Check whether a user has permission to access a resource.
- Prevent certain types of attacks.
- Manage security-related information.
- Reject requests that don't meet security requirements.
- Modify HTTP responses by adding security headers.
- manage session
- CSRF and CORS handling

We configure filters by using methods on the `HttpSecurity` object and `HttpSecurity.build()` method creates the `SecurityFilterChain` object, for example:
```java
@Bean
SecurityFilterChain securityFilterChain(
	HttpSecurity http,
	JwtAuthenticationFilter jwtFilter
) throws Exception {
	return http
		.csrf(csrf -> csrf.disable())
		.cors(cors -> {})
		.sessionManagement(session ->
			session.sessionCreationPolicy(
				SessionCreationPolicy.STATELESS)
			)
		.authorizeHttpRequests(auth -> auth
			.requestMatchers(
				"/api/auth/**", 
				"/h2-console/**"
			)
			.permitAll()
			.anyRequest()
			.authenticated()
		)
		.headers(headers -> headers.frameOptions(
			frame -> frame.sameOrigin()
		))
		.addFilterBefore(
			jwtFilter, 
			UsernamePasswordAuthenticationFilter.class
		)
		.build();
}
```
# Where to define it
We can define it inside a security config ([[Java Spring Security - Security configuration|link]]). It needs to be registered as a bean ([[Java Spring - Bean|link]]) so that Spring Security can use it.
# Example authentication flow using `SecurityFilterChain`
Example authentication flow using `SecurityFilterChain` is described here - [[Java Spring Security - Authentication with JWT and a custom filter]].
# Related notes
1. [[Java Spring Security - `SecurityFilterChain` - Filter types]]
2. [[Java Spring Security - `SecurityFilterChain` - Creating a custom filter]]
3. [[Java Spring Security - `SecurityFilterChain` - Configuration methods]]