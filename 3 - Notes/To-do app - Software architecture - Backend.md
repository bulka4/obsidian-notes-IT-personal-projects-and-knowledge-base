Tags: [[__My_projects]]
#MyProjects 

# Data structures
Task:
```typescript
export type TaskStatus = "todo" | "in_progress" | "done";

export interface Task {
    id: number;
    title: string;
    status: TaskStatus;
}
```
# Execution flow of HTTP requests
- HTTP request received
- Spring Security Filter Chain
	- defined in the `security/SecurityConfig.java`
	- security filters process the request
	- validates the JWT token if present
- Authentication
	- `AuthenticationManager` delegates authentication to an appropriate provider (i.e. `DaoAuthenticationProvider`).
- User lookup
	- defined in the `security/CustomUserDetailsService.java`
	- `CustomUserDetailsService implements UserDetailsService` loads the user from the database through your repository.
	- It is used by the `AuthenticationManager`
- Password verification
    - `PasswordEncoder` compares the submitted password with the stored hash.
- JWT generation
    - `JwtService` generates a JWT.
- HTTP response
	- Controller returns one of the:
		- `AuthDtos.AuthResponse` - for `/api/auth` endpoints
		- `TaskDtos.TaskResponse` - for `/api/tasks` endpoints
	- Spring converts it to JSON using an HTTP message converter.
# Components
- Controllers (defining HTTP routes)
	- `AuthController` - handles authentication requests
	- `TaskController` - handles requests related to tasks (creating, updating and deleting)
- `AuthenticationManager`
	- Coordinates authentication
- `DaoAuthenticationProvider` 
	- performs username/password authentication
	- used by the `AuthenticationManager`
- `CustomUserDetailsService`
	- loads user information
	- used by the `AuthenticationManager`
- `UserRepository`
	- Communicates with the database
	- handles user data
	- used by the `CustomUserDetailsService` when authenticating users
- `PasswordEncoder`
	- Verifies password hashes and encodes passwords
- `JwtService`
	- Generates and validates JWTs
- `SecurityConfig` 
	- Configures Spring Security (sets up filters that process a request)
- `JwtAuthenticationFilter` 
	- Extracts and validates JWTs from requests
	- uses `JwtService`
	- configured in the `SecurityConfig` to be used
# Spring Security filters
The `SecurityConfig` configures Spring Security (sets up filters that process a request).
# Exception handling
## Controller routes
- handlers defined in the `exception_handling/GlobalExceptionHandler.java`
- used for handling exceptions in controller routes (e.g. `AuthController` and `TaskController`),
- sets up the HTTP response:
	- status
	- body - the `ApiError` object
## Authentication and authorization errors
- `AuthenticationEntryPoint` and `AccessDeniedHandler` and handlers for authentication and authorization errors
	- they handle exceptions that appear before the request reaches a controller route
	- They are used in the `SecurityConfig.java` and `JwtAuthenticationFilter.java`.
- Response body contains the `ApiError` object.

It is used in:
- `JwtAuthenticationFilter` - to handle expired or invalid JWT token, invalid signature, missing or invalid claims
- `ExceptionTranslationFilter` (configured in the `SecurityConfig` > `securityFilterChain` > `http.exceptionHandling`):
	- `AuthenticationEntryPoint` handles requests without JWT that requires authentication
	- `AccessDeniedHandler` handles situations when an authenticated user doesn't have sufficient permissions

We use it in the `JwtAuthenticationFilter` as well because this filter is used before the `ExceptionTranslationFilter`, so its exception will not be handled by the `ExceptionTranslationFilter`.
## Connecting to the database with an exponential backoff
When reading tasks from the database in the `TaskService.getTasks()` method, we use retires with an exponential backoff ([[Software Engineering - Fault tolerance - Retries with exponential backoff|link]]) in case when database is not accessible.

This way, in case when database is not accessible, we give it some time before we try again, the process doesn't fail immediately but we also don't keep trying forever.
# Security
## Authentication
We use a JWT token for authentication.
## Accessing tasks of other users
User can't access tasks of other users because in the `TaskController`, one of arguments for routes is `currentUser` which is the current authenticated user. When retrieving data from the database, we retrieve only data for this user. The same applies to updating and deleting tasks.
# Debugging
[[To-do app - Debugging]]