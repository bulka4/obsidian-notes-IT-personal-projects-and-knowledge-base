Tags: [[__My_projects]]
#MyProjects 

# Introduction
In this project we use:
- Java
- Spring
- Docker - for local deployment
- H2 database - relational database, runs as an embedded database inside our Spring Boot application - it is started together with the app.
- React - for frontend
# Java libraries
Tools used:
- Java 21
- Spring Boot - Framework for building applications. Provides the underlying functionality for dependency injection, web applications, transactions, and much more.
- Hibernate - JPA implementation that handles object-relational mapping
- BCrypt - Hashing user passwords
- Maven - manages dependencies and builds the Java application.

Java libraries used, defined in the `pom.xml` file:
- Spring Web - Provides functionality for building HTTP applications and REST APIs
	- Includes Spring MVC and an embedded Tomcat server.
- Spring Data JPA - Provides functionality for interacting with relational databases
- Spring Security - Provides authentication and authorization functionality
- Spring Validation - Provides validation functionality for incoming data
- JJWT library modules for generating JWT tokens
- H2 database engine
- Spring Boot Test - Provides libraries for automated testing
- Spring Boot Maven plugin - provides Spring Boot-specific build functionality
# Database
We use H2 relational database, used for development so we don't need to deploy separate SQL databases.

It runs as an embedded database inside our Spring Boot application - it is started together with the app.

How it is set up:
- In the `pom.xml` file we specify `com.h2database` dependency - this tells Maven to provide the H2 database engine
- In the `application.properties` we specify `spring.datasource.url=jdbc:h2:file:./data/tododb` 
	- this tells Spring to save H2 data on this path - `./data/tododb`.
	- Spring Data uses Hibernate, and Hibernate uses the H2 engine to save and read data from this path
# Deployment with Kubernetes
We run a Kubernetes cluster on a local machine using kind.

We deploy two different HTTP servers running backend and frontend running as Kubernetes pods on that kind cluster. 
## Notes
- Run Vite using `npm run dev -- --host 0.0.0.0`
- Run Spring app using `java -jar target/app.jar`
# HTTP servers
There are two options for how we can run HTTP servers:
- Development - Run two servers - React and Spring separately
	- one using Vite that serves React frontend
	- another using Tomcat that runs Java Spring backend
- Production - Run one server 
	- Run one server using Tomcat that runs Java backend that serves React frontend and all the routes
## Development - Run two servers - React and Spring separately
For development it is easier to run two HTTP servers:
- One using Vite that serves React frontend
- another using Tomcat that runs Java Spring backend
## Production - Run one server 
Run one server using Tomcat that runs Java backend that serves React frontend and all the routes.

This option is not implemented yet.
## Spring embedded Tomcat server
We use the Tomcat embedded HTTP server ([[Java Spring - Embedded Web (HTTP) Servers - Introduction|link]]). When we start the Spring app, it starts this server. It is defined in the `pom.xml` to use it:
```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-web</artifactId>
</dependency>
```
# kind
We use kind to run a Kubernetes cluster on a local machine.
## Mapping ports (accessing services from a browser on a local machine)
To allow access services from a browser on a local machine, we need to properly map ports:
- In the `kind-config.yaml` we map host's port to a kind node's port
	- This is done in the `extraPortMappings` field
	- `containerPort` is the kind node's port
	- `hostPort` is the host's port
- In a Kubernetes service (e.g. the `kubernetes/helm_chart/templates/spring-service.yaml`) we create a node port which maps a pod's port to the node's (i.e. kind container) port

So the traffic goes like this: host port -> kind node (container) port -> pod port
## Docker image for interacting with kind
[[To do list app using different languages and frameworks - Infrastructure - Docker image for interacting with kind]]
## Mounting local files to the kubernetes pods
We mount local files to the kubernetes pods as described here - [[To do list app using different languages and frameworks - Infrastructure - Mounting local files to the kubernetes pods]].
# Development and debugging
More notes about setting up infra for development and debugging - [[To do list app using different languages and frameworks - Infrastructure - Setup for development and debugging]].