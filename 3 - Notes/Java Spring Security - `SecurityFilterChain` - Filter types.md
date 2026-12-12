Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]] [[_Java_Spring_Security]]
#Java #ProgrammingLanguages #JavaSpring #JavaSpeingSecurity 

# Introduction
Filter types grouped by responsibility:
## A. Authentication filters
Their responsibility is to establish the identity of the user.

Examples:

| Filter                                 | Responsibility                                                  |
| -------------------------------------- | --------------------------------------------------------------- |
| `UsernamePasswordAuthenticationFilter` | Authenticates using username and password from a login request. |
| `BasicAuthenticationFilter`            | Authenticates using HTTP Basic credentials.                     |
| `BearerTokenAuthenticationFilter`      | Authenticates using OAuth2 Bearer tokens.                       |
| `JwtAuthenticationFilter`              | Your custom filter that authenticates using JWT.                |
## B. Authorization filters
Their responsibility is to determine whether a request is allowed.

|Filter|Responsibility|
|---|---|
|`AuthorizationFilter`|Checks whether the current user is authorized to access the requested resource.|

For example, it enforces your configuration:
```
.anyRequest().authenticated()
```
## C. Security context management filters
These manage information about the currently authenticated user.

| Filter                          | Responsibility                                                                |
| ------------------------------- | ----------------------------------------------------------------------------- |
| `SecurityContextHolderFilter`   | Loads the security context for the current request and manages its lifecycle. |
| `AnonymousAuthenticationFilter` | Provides an anonymous authentication when no authenticated user is available. |
## D. Security protection filters
These protect against different types of attacks or security problems.

|Filter|Responsibility|
|---|---|
|`CsrfFilter`|Protects against Cross-Site Request Forgery (CSRF).|
|`HeaderWriterFilter`|Adds security-related HTTP headers to responses.|
|`CorsFilter`|Handles Cross-Origin Resource Sharing (CORS).|
## E. Exception handling filters

|Filter|Responsibility|
|---|---|
|`ExceptionTranslationFilter`|Translates authentication and authorization exceptions into appropriate HTTP responses or authentication entry-point handling.|
## F. Other infrastructure filters

| Filter                                    | Responsibility                                                             |
| ----------------------------------------- | -------------------------------------------------------------------------- |
| `LogoutFilter`                            | Processes logout requests.                                                 |
| `RequestCacheAwareFilter`                 | Restores previously saved requests after authentication.                   |
| `WebAsyncManagerIntegrationFilter`        | Integrates Spring Security's context with asynchronous request processing. |
| `SecurityContextHolderAwareRequestFilter` | Wraps servlet requests with security-aware functionality.                  |
| `DisableEncodeUrlFilter`                  | Prevents session IDs from being encoded into URLs.                         |
# Related notes
1. [[Java Spring Security - `SecurityFilterChain` - Logout filter]]