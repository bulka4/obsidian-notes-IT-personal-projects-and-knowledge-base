Tags: [[_Java]] [[__Programming_languages]]
#Java #ProgrammingLanguages 

# Introduction
To run a Java app using Maven, we can:
- Create a compiled JAR using `mvn clean package`
- run it: `java -jar target/your-app-name.jar`
# Running an embedded HTTP server
If we use an embedded HTTP server ([[Java Spring - Embedded Web (HTTP) Servers - Introduction|link]]), we can also specify a port where it should listen:
```bash
java -jar target/app.jar --server.port=8080
```
