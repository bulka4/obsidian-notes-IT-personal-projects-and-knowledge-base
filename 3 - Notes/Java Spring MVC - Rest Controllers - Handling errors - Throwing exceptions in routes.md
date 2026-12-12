Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]] [[_Java_Spring_MVC–REST_Controllers]]
#Java #ProgrammingLanguages #JavaSpring  #JavaSpringMVC-RESTControllers 

# Introduction
When an error appears in a controller's route ([[Java Spring MVC - Rest Controllers - Rest Controller (`@RestController`)|link]]), we can throw an ordinary exception or an exception specific for HTTP to create a HTTP response describing this error.

Exceptions specific for HTTP gives us more control over how the HTTP response will look like, e.g. what will be the status code and the message.

To create a specific HTTP response, we can use `ResponseStatusException` ([[Java Spring MVC - Rest Controllers - Handling exceptions - `ResponseStatusException` - Creating a HTTP response about an exception|link]]) or `ResponseEntity` ([[Java Spring MVC - Rest Controllers - `ResponseEntity` - Creating a HTTP response|link]]).