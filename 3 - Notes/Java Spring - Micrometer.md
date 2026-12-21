Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]]
#Java #ProgrammingLanguages #JavaSpring 

# Introduction
**Micrometer** is a vendor-neutral metrics instrumentation library for Java applications. It provides an API for recording application metrics without tying the application code to a specific monitoring system.

It acts as a facade between application code and monitoring systems, somewhat like SLF4J does for logging.

Instead of implementing metrics collection separately for each monitoring backend, developers use Micrometer's API to instrument their applications. Micrometer then sends or exposes the metrics through an appropriate registry.

Micrometer can be used:
- With Spring Boot and Spring Boot Actuator ([[Java Spring - Actuator|link]]).    
- With Spring Framework applications.    
- With standalone Java applications.    
- With different monitoring backends, such as Prometheus, Datadog, Graphite and others.
# Using with Actuator
When using Micrometer with Spring Actuator ([[Java Spring - Actuator|link]]), then:
- Micrometer is responsible for collecting metrics
- Actuator makes them available through a REST API endpoint
# `MeterRegistry`
`MeterRegistry` is Micrometer's central interface for registering and managing metrics.

Think of it as a registry or container of all metrics registered in your application.

It allows you to register different metric types, such as Counters, Gauges and Timers.

To understand how this works, first consider how Micrometer represents individual metrics.

For example:
```java
public TaskService(MeterRegistry registry) {
    this.timer = Timer.builder("tasks.get.duration")
            .register(registry);
}
```

Here:
1. Spring injects a `MeterRegistry` bean into the service.    
2. You create a Timer using `Timer.builder()`.    
3. You register that Timer in the registry.    
4. The registry makes the metric available to configured monitoring backends.    
# Metric classes
Micrometer provides different metric classes that represent individual measurements in an application.

Each metric class has its own purpose and stores specific measurements.

For example, `Timer` is a metric class used to measure the duration and frequency of operations.
```java
Timer timer = Timer.builder("tasks.get.duration")
        .description("Duration of fetching tasks")
        .register(registry);
```

Here:
1. `Timer.builder()` creates a Timer builder with the metric name.    
2. `.description()` provides a description of the metric.    
3. `.register(registry)` registers the Timer in the `MeterRegistry`.    

The `Timer` object is a reference to the registered metric. You use it to record measurements:
```java
timer.record(() -> {
    // Execute operation...
});
```

Other metric classes, such as `Counter` and `Gauge`, work similarly: they are created and registered in the `MeterRegistry`, then used to record or expose measurements.

The registry manages these metrics and makes them available to configured monitoring backends.
# Relationship with Prometheus
Micrometer supports different monitoring systems through registry implementations.

For example, when using Prometheus:
- Application code records metrics using Micrometer.    
- Micrometer's Prometheus registry makes those metrics available in Prometheus exposition format.    
- Spring Boot Actuator can expose them through `/actuator/prometheus`.
	- Prometheus can make a request to this endpoint to collect metrics periodically (scrape metrics).

The important advantage is that application instrumentation does not need to depend directly on Prometheus-specific APIs.
# Metric types
Micrometer provides several types of metrics. The three fundamental types are:
- Counter
- Gauge
- Timer
## 1. Counter
A **Counter** measures how many times an event occurs.

It is a cumulative metric: its value can only increase (or be reset when the application restarts).

Typical use cases:
- Number of processed orders.    
- Number of failed payments.    
- Number of incoming messages.    
- Number of completed jobs.    

**Example: counting calls to** `TaskService.getTasks()`
```java
@Service
public class TaskService {

    private final TaskRepository taskRepository;
    private final Counter getTasksCounter;

    public TaskService(
            TaskRepository taskRepository,
            MeterRegistry registry) {

        this.taskRepository = taskRepository;

        this.getTasksCounter = Counter.builder("tasks.get.calls")
                .description("Number of calls to getTasks")
                .register(registry);
    }

    @Transactional(readOnly = true)
    public List<TaskDtos.TaskResponse> getTasks(
            AuthenticatedUser currentUser) {

        getTasksCounter.increment();

        return taskRepository
                .findAllByUserIdOrderByIdAsc(currentUser.id())
                .stream()
                .map(TaskDtos.TaskResponse::from)
                .toList();
    }
}
```

Every time `getTasks()` is called, the Counter is incremented by one.
## 2. Gauge
A **Gauge** measures the current value of something that can increase or decrease.

Unlike a counter, a gauge is not cumulative. It represents a value at a particular point in time.

Typical use cases:
- Number of currently active jobs.    
- Number of items in a queue.    
- Current number of active connections.    
- Current size of a cache.    

**Example: monitoring the number of tasks retrieved by** `TaskService.getTasks()`
```java
@Service
public class TaskService {

    private final TaskRepository taskRepository;
    private final AtomicInteger tasksRetrieved =
            new AtomicInteger(0);

    public TaskService(
            TaskRepository taskRepository,
            MeterRegistry registry) {

        this.taskRepository = taskRepository;

        Gauge.builder(
                "tasks.retrieved",
                tasksRetrieved,
                AtomicInteger::get
        )
        .description("Number of tasks returned by the latest getTasks call")
        .register(registry);
    }

    @Transactional(readOnly = true)
    public List<TaskDtos.TaskResponse> getTasks(
            AuthenticatedUser currentUser) {

        List<TaskDtos.TaskResponse> tasks = taskRepository
                .findAllByUserIdOrderByIdAsc(currentUser.id())
                .stream()
                .map(TaskDtos.TaskResponse::from)
                .toList();

        tasksRetrieved.set(tasks.size());

        return tasks;
    }
}
```

The Gauge reflects the number of tasks returned by the latest execution of `getTasks()`.
## 3. Timer
A **Timer** measures the duration and frequency of operations.

It records:
- Number of executions.    
- Total execution time.    
- Maximum execution time.    
- Optionally, latency distributions and percentiles.    

Typical use cases:
- HTTP request processing duration.    
- Database query execution time.    
- Model inference duration.    
- Report generation duration.    
- Background job execution time.    

**Example: measuring the duration and frequency of** `TaskService.getTasks()`
```java
@Service
public class TaskService {

    private final TaskRepository taskRepository;
    private final Timer getTasksTimer;

    public TaskService(
            TaskRepository taskRepository,
            MeterRegistry registry) {

        this.taskRepository = taskRepository;

        this.getTasksTimer = Timer.builder("tasks.get.duration")
                .description("Duration of fetching tasks")
                .register(registry);
    }

    @Transactional(readOnly = true)
    public List<TaskDtos.TaskResponse> getTasks(
            AuthenticatedUser currentUser) {

        return getTasksTimer.record(() -> {
            return taskRepository
                    .findAllByUserIdOrderByIdAsc(currentUser.id())
                    .stream()
                    .map(TaskDtos.TaskResponse::from)
                    .toList();
        });
    }
}
```

Every time `getTasks()` executes, the Timer measures the duration of the operation and records the execution.
# Collected metrics
Micrometer accumulates measurements in registered metric objects as the application runs.

For example, a Timer maintains measurements such as:
- Number of executions.    
- Total execution time.    
- Maximum execution time.    

Imagine `TaskService.getTasks()` was called three times:

|Execution|Duration|
|---|---|
|1|100 ms|
|2|200 ms|
|3|150 ms|

The Timer accumulates the following measurements:

| Measurement      | Value  |
| ---------------- | ------ |
| Count            | 3      |
| Total time       | 450 ms |
| Mean duration    | 150 ms |
| Maximum duration | 200 ms |

These measurements are aggregated over the lifetime of the metric, subject to process restarts and configured statistics.
## Retrieving metrics through Actuator
You can retrieve a specific metric through the Actuator metrics endpoint:
```
GET /actuator/metrics/tasks.get.duration
```

Example response:
```json
{
  "name": "tasks.get.duration",
  "measurements": [
    {
      "statistic": "COUNT",
      "value": 3.0
    },
    {
      "statistic": "TOTAL_TIME",
      "value": 0.45
    },
    {
      "statistic": "MAX",
      "value": 0.2
    }
  ],
  "availableTags": []
}
```

Time values are expressed in seconds.

Notice that a Timer provides both:
- **Frequency:** how many times the operation was executed.    
- **Duration:** how long the operation took.  

The `/actuator/metrics` endpoint allows you to inspect available metrics, while `/actuator/metrics/{metricName}` retrieves measurements for a particular metric.

These measurements can also be exposed through `/actuator/prometheus` when using the Prometheus registry.
# Other Micrometer capabilities
Besides Counter, Gauge and Timer, Micrometer provides additional functionality:
- **Distribution summaries** – measure the distribution of values, for example, order sizes or payload sizes.    
- **Tags** – attach dimensions to metrics, allowing filtering and aggregation.    
- **Histograms** – collect observations in predefined buckets, useful for latency distributions.    
- **Percentiles** – calculate latency percentiles such as p50, p95 and p99 (depending on configuration and registry capabilities).    
# Important considerations
**Metric naming:** Use descriptive names that explain what is being measured, for example `orders.processed` or `reports.generation`.

**Cardinality:** Avoid using highly variable values as tags, such as user IDs, order IDs or request IDs. Every unique combination of metric name and tag values can create a separate time series.

**Metric selection:** Use counters for cumulative event counts, gauges for current values, and timers for operation durations and frequencies.

**Automatic vs. custom instrumentation:** Spring Boot Actuator and Micrometer already provide many automatically collected metrics, such as JVM memory usage and HTTP request duration. Use custom metrics when you need to measure specific application or business operations.
# Relationship between Actuator and Micrometer

|Aspect|Spring Boot Actuator|Micrometer|
|---|---|---|
|Type|Spring Boot module|Java metrics library|
|Main purpose|Application management and monitoring endpoints|Metrics instrumentation|
|Collects JVM metrics|Through Micrometer integration|Provides instrumentation|
|Custom metrics|Exposes registered metrics|Provides Counter, Gauge, Timer, etc.|
|Prometheus integration|Exposes metrics endpoint|Provides Prometheus registry|
|Can be used independently|As a Spring Boot module|Yes, without Spring Boot|

**A useful mental model:** Micrometer is the library you use to instrument your application and define what you want to measure. `MeterRegistry` manages the registered metrics, such as Timers, Counters and Gauges. Actuator integrates that instrumentation into Spring Boot and exposes application management and monitoring endpoints.
# Configuration example with Actuator and Prometheus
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