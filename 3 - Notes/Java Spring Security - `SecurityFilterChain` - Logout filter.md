Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]] [[_Java_Spring_Security]]
#Java #ProgrammingLanguages #JavaSpring #JavaSpeingSecurity 

# Introduction
- `LogoutHandler` - Performs logout operations, such as clearing authentication or invalidating a session
- `LogoutSuccessHandler` - Handles what happens after successful logout

Both are used in the `http.logout()` method in `SecurityFilterChain`:
```java
SecurityFilterChain securityFilterChain(
	HttpSecurity http,
	LogoutHandler myLogoutHandler,
	LogoutSuccessHandler myLogoutSuccessHandler
) throws Exception {
	return http.logout(logout -> logout
	    .addLogoutHandler(myLogoutHandler)
	    .logoutSuccessHandler(myLogoutSuccessHandler)
	);
```

or they can be also used in any filter ([[Java Spring Security - `SecurityFilterChain`|link]]).

Main methods:
```java
logoutHandler.logout(request, response, authentication);

logoutSuccessHandler.onLogoutSuccess(
    request, response, authentication
);
```

A `LogoutHandler` performs cleanup, while a `LogoutSuccessHandler` handles the result of the logout operation.