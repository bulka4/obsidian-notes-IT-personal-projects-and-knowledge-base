Tags: [[__My_projects]] 
#MyProjects 

# Introduction
For collecting metrics, we can use Actuator ([[Java Spring - Actuator|link]]) and Micrometer ([[Java Spring - Micrometer|link]]).
# What to implement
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
# Collect metrics with Prometheus
Once your Spring application exposes `/actuator/prometheus`, Prometheus can periodically request that endpoint.

This is called _scraping_.

For example, a Prometheus configuration (`prometheus.yml`):
```java
scrape_configs:
  - job_name: 'spring-app'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['localhost:8080']
```

Prometheus will periodically collect metrics and store their time series.

For a Kubernetes deployment, you would typically configure Prometheus to discover application pods or services automatically, for example using Kubernetes service discovery and Prometheus Operator `ServiceMonitor` resources.
# Visualize metrics in Grafana
Grafana can connect to Prometheus as a data source.

You can create dashboards showing things like:
- HTTP requests per second.    
- HTTP error rate.    
- Average and percentile response times.    
- JVM heap memory usage.    
- Garbage collection duration.    
- Database connection pool utilization.    
- Number of processed orders.
# Configuration example with Actuator, Micrometer and Prometheus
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