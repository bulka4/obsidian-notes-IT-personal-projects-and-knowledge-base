Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]] [[_Java_Spring_Security]]
#Java #ProgrammingLanguages #JavaSpring #JavaSpeingSecurity 

# Introduction
The following are examples of exceptions that can trigger authentication or authorization handling ([[Java Spring Security - Authentication and authorization exception handling|link]]):

|Exception class|Meaning|Usually handled by|
|---|---|---|
|`AuthenticationException`|General authentication failure|`AuthenticationEntryPoint` or authentication failure mechanism|
|`BadCredentialsException`|Invalid credentials|Depends on where it occurs|
|`UsernameNotFoundException`|User doesn't exist during authentication|Authentication failure mechanism|
|`AccountExpiredException`|User account has expired|Authentication failure mechanism|
|`DisabledException`|User account is disabled|Authentication failure mechanism|
|`LockedException`|User account is locked|Authentication failure mechanism|
|`AccessDeniedException`|Access to a resource is denied|`AccessDeniedHandler` or `AuthenticationEntryPoint` if unauthenticated|

For example, `BadCredentialsException` extends `AuthenticationException`, so it belongs to the authentication exception family.