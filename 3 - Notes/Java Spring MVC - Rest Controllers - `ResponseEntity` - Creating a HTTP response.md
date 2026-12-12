Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]] [[_Java_Spring_MVC–REST_Controllers]]
#Java #ProgrammingLanguages #JavaSpring  #JavaSpringMVC-RESTControllers 

# Introduction
In Spring, `ResponseEntity<T>` is a class that represents an HTTP response, allowing you to explicitly control what your REST API returns to the client.

When creating a HTTP response using `ResponseEntity`, we explicitly set up:
- status code
- headers
- body

Our route ([[Java Spring MVC - Rest Controllers - Creating routes (`@GetMapping`)|link]]) can return other Java objects that will be converted automatically into a HTTP response:
```java
@GetMapping("/users")
public List<UserDto> getUsers() {
    return userService.getUsers();
}
```

or we can use `ResponseEntity<T>` to have more control over how the HTTP response will look like:
```java
@GetMapping("/users/{id}")
public ResponseEntity<UserDto> getUser(@PathVariable Long id) {
    UserDto user = userService.getUser(id);

    return ResponseEntity
		.status(HttpStatus.OK)
		.header("Custom-Header", "example")
		.body(user);
}
```

