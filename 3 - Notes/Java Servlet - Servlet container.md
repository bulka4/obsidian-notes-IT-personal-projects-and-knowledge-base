Tags: [[_Java]] [[__Programming_languages]] [[_Java_Servlet]]
#Java #ProgrammingLanguages #JavaServlet 

# Introduction
A **Servlet Container** is a component that runs Java web applications and manages the lifecycle of Java Servlets. It receives HTTP requests, passes them to your application, and sends HTTP responses back to clients.

For example, **Tomcat** is both an HTTP server and a Servlet Container.
# **1. What does it actually do?**
Imagine a browser sends this request:
```
GET /api/tasks HTTP/1.1
Host: localhost:8080
```

The Servlet Container:
1. Listens for incoming HTTP connections on a port (e.g. `8080`).
2. Receives and parses HTTP requests.
3. Creates Servlet API objects representing the request and response.
4. Passes the request to the appropriate Servlet.
5. Sends the Servlet's response back to the client.
6. Manages Servlet lifecycle, threading, and other infrastructure.