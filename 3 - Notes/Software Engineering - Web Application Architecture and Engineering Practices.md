Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
A web application consists of several components that cooperate to process user requests, execute business logic, communicate with other systems, and store data.

This note provides an overview of the main architectural components, engineering practices, and techniques used to build web applications.
# 1. Application architecture and request lifecycle
A typical web application follows a client-server architecture:
1. **Frontend (client)** – An application running in the user's browser. It provides the user interface and communicates with the backend through HTTP requests.
2. **Proxy / API Gateway** – An intermediary through which requests reach the backend. It can handle concerns such as routing, load balancing, authentication, and rate limiting.
3. **Backend (server)** – Processes requests, executes application logic, communicates with databases and external services, and returns responses.
4. **Database / storage** – Persists application data and provides mechanisms for querying and modifying it.

Relevant concepts:
- Client-server architecture
- [[Backend Engineering - API]]
- [[Backend Engineering - API design principles]]
- [[Backend Engineering - API architectures]]
- [[Networking - Protocols - HTTP]]    
# 2. Backend application design and organization
As applications grow, organizing code becomes increasingly important. Software architecture and design practices help separate responsibilities, manage complexity, and make the application easier to maintain, test, and extend.

Important concepts:
- **Business modelling and domain logic** – Representing business concepts, rules, and processes in software.    
- **Software structure** – Organizing code into modules, components, layers, and services.    
- **Architecture styles** – Defining how application components are organized and interact.    
- **Object-oriented and functional design** – Techniques for structuring code, managing dependencies, and controlling side effects.    
- **Interfaces and contracts** – Defining boundaries between components and specifying how they communicate.    

Relevant concepts:
- [[Software Engineering - Software architecture dimensions]]    
- Software Engineering - Domain-Driven Design (DDD)
- Software Engineering - Software Structure and Organization
- Software Engineering - Communication and Boundaries
- [[Software Engineering - Layered architecture]]    
- [[Software Engineering - Hexagonal architecture]]    
- [[Software Engineering - Clean architecture]]    
- [[Software Engineering - Microservices vs monoliths]]
- [[Software Engineering - Object-oriented design]]
- Software Engineering - Functional programming
- [[Software Engineering - Modularity]]
# 3. Communication and asynchronous processing
Components of a web application communicate through different mechanisms.
- **Synchronous communication** – A caller sends a request and waits for a response. Commonly implemented using HTTP or RPC.    
- **Asynchronous communication** – A caller sends a message or event without waiting for the recipient to finish processing it.    
- **Message brokers** – Infrastructure such as Kafka or RabbitMQ enables asynchronous communication between producers and consumers.    

Asynchronous processing is particularly useful for long-running operations. Instead of keeping an HTTP request open while processing takes place, the backend can submit a task to a message broker and return an acknowledgement. A background worker then processes the task.

The client can obtain the result later through polling, a webhook, WebSockets, or another communication mechanism.

Relevant concepts:
- [[Backend Engineering - Synchronous vs asynchronous communication]]
- [[Backend Engineering - Asynchronous request processing]]
- [[Software Engineering - Event-driven architecture (EDA)]]
- [[Software Engineering - Event-driven architecture - Message broker]]
- [[Networking - Protocols - gRPC]]
- [[Networking - Protocols - WebSockets]]
# 4. Concurrency and asynchronous programming
Web applications frequently handle many requests simultaneously. Concurrency techniques allow applications to process multiple operations without unnecessarily waiting for each other.

Important concepts:
- **Asynchronous programming** – Allows a program to suspend operations while waiting for I/O and continue executing other work.
- **Threads and processes** – Execution mechanisms that enable concurrent or parallel work.
- **Synchronization** – Techniques for coordinating concurrent operations and protecting shared resources.
- **Concurrency control** – Preventing conflicting operations from producing incorrect results.

Typical challenges include race conditions, deadlocks, lost updates, and inconsistent data.

Relevant concepts:
- [[Software Engineering - Concurrency]]
- [[Software Engineering - Async programming models]]
- Software Engineering - Concurrency patterns
- [[Software Engineering - Concurrency - Race conditions]]
- [[Software Engineering - Concurrency - Locks]]
- [[Software Engineering - Concurrency patterns - Optimistic Concurrency Control (OCC)]]
# 5. Distributed systems and reliability
Web applications often consist of multiple processes or services running on different machines. This introduces challenges that do not necessarily exist in a single-process application.

For example:
- Partial failures – One component can fail while other components continue running.
- Network problems – Requests can be delayed, lost, or duplicated.
- Data consistency – Different components can temporarily or permanently hold different versions of data.
- Distributed coordination – Multiple components may need to coordinate operations.

Common techniques for addressing these challenges include:
- Timeouts and retries with backoff.
- Idempotency.
- Circuit breakers and bulkheads.
- Replication and failover.
- Distributed transactions and the Saga pattern.
- Message delivery guarantees and dead-letter queues.

Relevant concepts:
- [[Backend Engineering - Distributed systems]]
- [[Backend Engineering - Fault tolerance - Distributed systems]]
- [[Software Engineering - Fault tolerance]]
- [[Backend Engineering - Distributed systems - Consistency models]]
- Backend Engineering - Data Consistency Patterns (distributed transactions)
- [[Software Engineering - Architecture patterns - Saga]]
# 6. Data storage and performance
Applications need to persist and retrieve data efficiently. Database design and performance optimization become particularly important as data volumes and request traffic increase.

Common techniques include:
- Database transactions and ACID properties.
- Indexing and query optimization.
- Caching frequently accessed data.
- Database replication and sharding.
- Request batching.

Relevant concepts:
- [[_Databases]]
- [[Software Engineering - Transactions]]
- [[Backend Engineering - Application communication - Performance optimization]]
- [[Backend Engineering - Caching]]
- [[Backend Engineering - Data storage - Replication]]
- [[Backend Engineering - Data storage - Sharding (partitioning)]]
# 7. Security
Applications must protect their data and functionality against unauthorized access and other threats.

Important areas include:
- Authentication – Establishing who the user is.
- Authorization – Determining what the user is allowed to do.
- Secure communication – Protecting data exchanged over networks using TLS/HTTPS.
- API protection – Rate limiting, API keys, access policies, and other mechanisms.

Relevant concepts:
- [[Backend Engineering - Security]]
- [[Backend Engineering - Security - Authorization vs authentication]]
- [[Backend Engineering - Security - Token-based authentication]]
- [[Backend Engineering - Security - OAuth2]]
- [[Backend Engineering - Rate limiting]]
- [[Networking - Security - HTTPS]]
# 8. Deployment and infrastructure
Applications need an environment in which they can run. Deployment practices and infrastructure tools make it possible to package, deploy, scale, and operate applications.

Important concepts:
- **Containers** – Package applications and their dependencies into isolated execution environments.
- **Deployment** – Release application versions into an environment.
- **Scaling** – Adjust available resources or application instances to handle demand.
- **Load balancing** – Distribute incoming traffic across multiple instances.
- **Configuration management** – Manage environment-specific settings.

Relevant concepts:
- [[Software Engineering - Deployment]]
- [[Software Engineering - Deployment - Scaling]]
- [[_Containers]]
- [[Backend Engineering - Distributed systems - Load balancing]]
- [[Software Engineering - Configuration management]]
# 9. Software development and maintenance practices
Besides application architecture and runtime infrastructure, software engineering practices help make development reproducible, reliable, and manageable over time.

Important practices:
- **Version control** – Track code changes and collaborate on development.
- **Dependency management** – Manage external libraries and their versions.
- **Build automation** – Automate compilation, packaging, and other build steps.
- **Testing** – Verify that individual components and the entire application behave as expected.
- **CI/CD** – Automate validation and delivery of application changes.
- **Reproducibility** – Ensure that development, testing, and deployment environments can be recreated consistently.

Relevant concepts:
- [[Software Engineering - Reproducibility]]
- [[_Software_Engineering_testing]]
- [[Software Engineering - Dependency management]]
# 10. Monitoring and observability
Once an application is running, we need to understand its behavior, detect problems, and investigate failures.

Three important sources of observability data are:
- **Logs** – Records of events that happened during application execution.
- **Metrics** – Numerical measurements of application and infrastructure behavior.
- **Traces** – Records of requests as they travel through different components and services.

Relevant concepts:
- [[Backend Engineering - Monitoring]]
- [[Backend Engineering - Monitoring - Tracing]]
- [[Backend Engineering - Monitoring - Traces vs metrics vs logs]]
- [[Backend Engineering - Monitoring - service-level indicators (SLIs) and service-level objectives (SLOs)]]