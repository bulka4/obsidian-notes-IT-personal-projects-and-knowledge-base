Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]] [[_Java_Spring_MVC–REST_Controllers]]
#Java #ProgrammingLanguages #JavaSpring  #JavaSpringMVC-RESTControllers 

# Introduction
We can use the `ResponseStatusException` exception in a HTTP route to create a HTTP response representing an error.

It allows us to specify:
- HTTP status — e.g. `409 CONFLICT`, `404 NOT FOUND`, `400 BAD REQUEST`.
- Reason — a description of what went wrong.
# Example
For example, we can create an HTTP response with status `409` and message "Email is already registered" like this:
```java
throw new ResponseStatusException(
    HttpStatus.CONFLICT,
    "Email is already registered"
);
```

We can use it in a route, for example created using `RestController` ([[Java Spring MVC - Rest Controllers - Rest Controller (`@RestController`)|link]]) like this:
```java
@RestController
@RequestMapping("/api/auth")
public class AuthController {
	...
	@PostMapping("/register")
	@ResponseStatus(HttpStatus.CREATED)
	public AuthDtos.AuthResponse register(
		@Valid @RequestBody AuthDtos.RegisterRequest request
	) {
		String email = normalizeEmail(request.email());
	
		// Check whether a user with the provided email already exists in the 
		// database
		if (userRepository.existsByEmail(email)) {
			throw new ResponseStatusException(
				HttpStatus.CONFLICT, 
				"Email is already registered"
			);
		}
	
		// Save the new user in the database with an encoded password
		AppUser user = userRepository.save(
			new AppUser(email, passwordEncoder.encode(request.password()))
		);
	
		// Return a response containing user's email and a new generated token
		return authResponse(user);
	}
}
```