Tags: [[_Java]] [[__Programming_languages]] [[_Java_Code_Testing]]
#Java #ProgrammingLanguages #JavaCodeTesting 

# Introduction
MockMvc is a testing tool provided by Spring MVC Test that allows you to test your application's HTTP endpoints without starting an actual web server.

It simulates HTTP requests and lets you inspect the responses returned by your Spring application.
# What can you do with it?
You can simulate requests such as:
```java
mockMvc.perform(get("/api/tasks"))
mockMvc.perform(post("/api/tasks"))
mockMvc.perform(put("/api/tasks/1"))
mockMvc.perform(delete("/api/tasks/1"))
```

You can also specify:
- HTTP headers (e.g. JWT Authorization).
- Request body (e.g. JSON).
- Query parameters.
- Content type.

And check:
- HTTP status codes (200, 201, 400, 401, etc.).
- Response body (JSON fields and values).
- Response headers.
- Other aspects of the HTTP response.
# How does it work?
Normally, an HTTP request goes through:
1. HTTP server (e.g. Tomcat).    
2. Spring Security filters (if configured).    
3. Spring MVC's DispatcherServlet.    
4. Controller.    
5. Service and repository layers.    
6. HTTP response returned to the client.    

MockMvc simulates this request-processing flow inside your test environment, without opening a network connection or starting a real HTTP server.
# What does it test
Depending on your test configuration, it can test:
- Controller logic.    
- Request validation.    
- JSON serialization/deserialization.    
- Spring Security (e.g. filters ([[Java Spring Security - `SecurityFilterChain`|link]])) and JWT authentication.    
- Interaction with services and repositories.    
- HTTP response codes and response bodies.  
# Getting a response
Using `MockMvc`, we can not just verify the response but also get a response. For example, if we need to make a request to authenticate and get a JWT token first before we test another endpoint, we can do this using `MockMvc` as well, for example:
```java
private String obtainToken() throws Exception {
	String response = mockMvc.perform(post("/api/auth/login")
			.contentType(MediaType.APPLICATION_JSON)
			.content("""
				{
					"email": "test@example.com",
					"password": "password123"
				}
				"""))
		.andExpect(status().isOk())
		.andReturn()
		.getResponse()
		.getContentAsString();

	return objectMapper.readTree(response)
		.get("token").asText();
}
```
# Example
```java
// make a HTTP request, set up the header and content
mockMvc.perform(post("/api/tasks")
		.header("Authorization", "Bearer " + token)
		.contentType(MediaType.APPLICATION_JSON)
		.content("""
			{
				"title": "Buy groceries"
			}
			"""))
	// check whether the status is `201 Created`
	.andExpect(status().isCreated())
	// check whether the `title` field in the body equals to "Buy groceries"
	.andExpect(jsonPath("$.title")      
		.value("Buy groceries"))
	// check whether the `status` field in the body equals to "todo"
	.andExpect(jsonPath("$.status")
		.value("todo"))
	// check whether the `id` field in the body is a number
	.andExpect(jsonPath("$.id")
		.isNumber());
```