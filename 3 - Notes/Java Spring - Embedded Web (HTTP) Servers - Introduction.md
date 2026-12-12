Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]]
#Java #ProgrammingLanguages #JavaSpring 

# Introduction
Spring Boot provides a few embedded web (HTTP) servers. That means, when we start our Spring app, it can automatically also start a HTTP server running our app.

Supported web servers:

|Server|Description|
|---|---|
|Tomcat|Default server in `spring-boot-starter-web`|
|Jetty|Alternative servlet container|
|Undertow|Alternative servlet container|
|Netty|Used with Spring WebFlux (reactive applications)|
