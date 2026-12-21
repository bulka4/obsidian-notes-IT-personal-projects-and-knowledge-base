Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]]
#Java #ProgrammingLanguages #JavaSpring 

# Introduction
**Spring Boot Actuator** is an additional Spring Boot module that provides production-ready features for monitoring and managing Spring Boot applications.

It exposes information about an application through management endpoints, typically HTTP endpoints.

Actuator can be used to:
- Check whether an application is running and healthy.    
- Inspect application health and its dependencies.    
- Retrieve application information.    
- Access application metrics.    
- Inspect certain runtime and configuration properties.    
- Integrate the application with external monitoring systems.    

Actuator integrates with Micrometer ([[Java Spring - Micrometer|link]]) to expose application metrics. For example, it provides an endpoint that exposes metrics in Prometheus-compatible format. Other tools like Prometheus can make a request to this endpoint to collect metrics periodically (scrape metrics).

Actuator is not a metrics storage or visualization system. It exposes information collected from the running application so that external systems can retrieve it.
# Using with Micrometer
When using Spring Actuator with Micrometer ([[Java Spring - Micrometer|link]]), then:
- Micrometer is responsible for collecting metrics
- Actuator makes them available through a REST API endpoint
# Automatically collected metrics
Actuator integrates with Micrometer and other Spring Boot instrumentation to make many metrics available without manually writing instrumentation code.

The exact metrics depend on the application's dependencies and configuration.
## JVM metrics
Metrics describing the Java Virtual Machine:
- Heap memory usage.    
- Non-heap memory usage.    
- Garbage collection activity and duration.    
- Number of active threads.    
- Number of loaded classes.    
- JVM CPU usage.    
## HTTP metrics
Metrics describing incoming HTTP requests:
- Number of requests.    
- Request duration.    
- HTTP response status codes.    
- Request method.    
- URI or endpoint information.    

For example, `http.server.requests` measures HTTP server request activity.
## System metrics
Metrics describing the environment in which the application runs:
- CPU usage.    
- Disk space.    
- Application uptime.    
- System-related resource information.    
## Database and other integration metrics
When corresponding integrations are available, additional metrics can be collected automatically.

Examples include:
- HikariCP database connection pool usage.    
- Hibernate statistics.    
- Cache performance.    
- Messaging-related metrics.    
- Task execution metrics.    
# Relationship with Micrometer
Actuator uses Micrometer to obtain and expose metrics.

Micrometer provides the instrumentation API, while Actuator integrates it into Spring Boot and makes metrics available through management endpoints.

For example:
1. Actuator configures and exposes the application's management endpoints.    
2. Micrometer provides the metrics instrumentation infrastructure.    
3. Actuator exposes the collected metrics through `/actuator/metrics` or `/actuator/prometheus`.    
4. An external monitoring system can retrieve these metrics.
# Configuration example with Micrometer and Prometheus
Micrometer can be used independently, but in Spring Boot applications it is commonly integrated through Actuator.

The following is a complete example of configuring Actuator and Prometheus in a Spring Boot application.

**Maven (**`pom.xml`**):**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>spring-metrics</artifactId>
    <version>1.0.0</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.0</version>
        <relativePath/>
    </parent>

    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>

        <!-- Spring Boot Actuator -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <!-- Micrometer Prometheus registry -->
        <dependency>
            <groupId>io.micrometer</groupId>
            <artifactId>micrometer-registry-prometheus</artifactId>
        </dependency>

        <!-- Other application dependencies -->

    </dependencies>

</project>
```

The example uses Spring Boot 3.5.0 and Java 21. In an existing project, keep your current Spring Boot version and add the two dependencies rather than replacing your entire POM.

Spring Boot automatically configures Micrometer and the Prometheus registry when these dependencies are present.

**Application configuration (**`application.yml`**):**
```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus

  endpoint:
    health:
      show-details: always
```

This configuration exposes selected management endpoints over HTTP.

Assuming the application runs on port 8080, the following endpoints become available:

|Endpoint|Purpose|
|---|---|
|`/actuator/health`|Application health status|
|`/actuator/info`|Application information|
|`/actuator/metrics`|Lists available metrics|
|`/actuator/metrics/{metricName}`|Retrieves measurements for a specific metric|
|`/actuator/prometheus`|Exposes metrics in Prometheus exposition format|

For example:
- `http://localhost:8080/actuator/health`    
- `http://localhost:8080/actuator/metrics`    
- `http://localhost:8080/actuator/metrics/tasks.get.duration`    
- `http://localhost:8080/actuator/prometheus`    

The Prometheus endpoint requires the Prometheus registry dependency. The other endpoints are provided by Actuator.

**Security consideration:** Management endpoints can expose sensitive information. In production, restrict access through authentication, authorization and network controls. Also, `show-details: always` should be used only when access to the health endpoint is appropriately restricted.

Custom metrics can then be registered and recorded using the `MeterRegistry` interface.