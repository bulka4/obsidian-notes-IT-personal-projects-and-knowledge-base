Tags: [[__Software_Engineering]]
#SoftwareEngineering 

This is a collection of notes related to software engineering.

# High-level overview notes
Notes covering very broad topics which relate to many other, detailed notes:
1. [[Software Engineering - Web Application Architecture and Engineering Practices]]
# Business modelling
[[_IT_Business_Modelling]]
# General concepts
1. [[Software Engineering - State]]
	1. [[Software Engineering - State - Stateful vs stateless service]]
# Software development practices
1. [[Software Engineering - Reproducibility]]
2. [[_Software_Engineering_testing]]

Other topics that might be included:
- Version control
- Dependency management
- Build automation
- CI/CD
# Software architecture
## Software architecture dimensions
1. [[Software Engineering - Software architecture dimensions]]
### Domain-Driven Design (DDD) / Business Modeling
Less important:
1. [[Software Engineering - Architecture concepts - Domain-Driven Design (DDD)]]
	1. [[Software Engineering - Architecture concepts - Domain]]
	2. [[Software Engineering - Architecture concepts - Business (domain) logic]]
	3. [[Software Engineering - Architecture concepts - Domain objects]]
		1. [[Software Engineering - Architecture concepts - Entity]]
		2. [[Software Engineering - Architecture concepts - Use case]]
		3. [[Software Engineering - Architecture concepts - Application Service]]
		4. [[Software Engineering - Architecture concepts - Value object]]
		5. [[Software Engineering - Architecture concepts - Aggregate]]
		6. [[Software Engineering - Architecture concepts - Domain Service]]
	4. [[Software Engineering - Architecture concepts - Domain event]]
### Software Structure and Organization
Less important:
1. [[Software Engineering - Architecture concepts - Software Structure and Organization]]
	1. [[Software Engineering - Architecture concepts - Module]]
	2. [[Software Engineering - Architecture concepts - Component]]
	3. [[Software Engineering - Architecture concepts - Layer]]
	4. [[Software Engineering - Architecture concepts - Service]]
### Communication and Boundaries
1. [[Software Engineering - Architecture concepts - Communication and Boundaries]]
	Important:
	1. [[Software Engineering - Architecture concepts - Interface]]
	2. [[Software Engineering - Architecture concepts - API contracts]]
	3. [[Software Engineering - Event-driven architecture - Contracts]]

	Less important:
	4. [[Software Engineering - Architecture concepts - Repository]]
	5. [[Software Engineering - Architecture concepts - Interface adapters]]
## Architecture styles
1. [[Software Engineering - Software architecture]]
	Important:
	1. [[Software Engineering - Layered architecture]]
	2. [[Software Engineering - Hexagonal architecture]]
	3. [[Software Engineering - Clean architecture]]
	4. [[Software Engineering - Microservices vs monoliths]]
	5. [[Software Engineering - Event-driven architecture (EDA)]]
		1. [[Software Engineering - Event-driven architecture - Benefits and drawbacks]]
		2. [[Software Engineering - Event-driven architecture - Events and messages]]
		3. [[Software Engineering - Event-driven architecture - Producer and consumer]]
		4. [[Software Engineering - Event-driven architecture - Message broker]]
		5. [[Software Engineering - Event-driven architecture - Queues (point-to-point)]]
		6. [[Software Engineering - Event-driven architecture - pub-sub (topics and consumer groups)]]
		7. [[Software Engineering - Event-driven architecture - Contracts]]
		8. [[Software Engineering - Event-driven architecture - Partitioning]]
			1. [[Software Engineering - Event-driven architecture - Partition replication]]
		9. [[Software Engineering - Fault tolerance - Event-driven architecture]]
			1. [[Software Engineering - Event-driven architecture - Dead Letter Queue (DLQ)]]
			2. [[Software Engineering - Event-driven architecture - Idempotency]]
			3. [[Software Engineering - Event-driven architecture - Ordering]]
			4. [[Software Engineering - Event-driven architecture - Delivery Guarantees]]

Other styles:
- Service-oriented architecture (SOA)
- Pipe-and-filter architecture
- Client-server architecture
## System architecture patterns
1. [[Software Engineering - System architecture patterns]]
	Important: 
	1. [[Software Engineering - Architecture patterns - CQRS]]
	2. [[Software Engineering - Architecture patterns - Backend-for-Frontend]]
	3. [[Software Engineering - Architecture patterns - Event sourcing]]
		1. [[Software Engineering - Event sourcing - Event schema evolution]]
		2. [[Software Engineering - Event sourcing - Event replay]]
	4. [[Software Engineering - Architecture patterns - Saga]]
		- [[Software Engineering - Saga pattern - Choreography (event-driven) type]]
		- [[Software Engineering - Saga pattern - Orchestration type]]
## Software composition & modularity
Important:
1. [[Software Engineering - Plugins]]
2. [[Software Engineering - Modularity]]

Less important:
1. [[Software Engineering - Dependency management]]
	1. [[Software Engineering - Dependency injection]]
2. [[Software Engineering - Configuration management]]
# Programming
## Process / program execution
Less important:
1. [[Software Engineering - Runtime]]
2. [[Software Engineering - Execution unit]]
3. [[Software Engineering - Threads]]
4. [[Software Engineering - Memory leak]]
5. [[Software Engineering - Execution path]]

Other topics that might be included:
- Compilation
- Interpretation
- Virtual Machines
- Memory Management
- Garbage Collection
## Programming / application design
### Application Design
1. [[Software Engineering - Application Design]]
	1. [[Software Engineering - Application Design - Application (workflow) orchestration layer]]
### Object-oriented design
1. [[Software Engineering - Object-oriented design]]
	Important:
	1. [[Software Engineering - Object-oriented design - SOLID]]
	2. [[Software Engineering - Object-oriented design - Aggregation vs composition vs inheritance]]
	3. [[Software Engineering - Object-oriented design - Interfaces]]
	4. [[Software Engineering - Object-oriented design - Protocols]]
	5. [[Software Engineering - Object-oriented design - Design patterns]]
		Less important:
		1. [[Software Engineering - Design patterns - Factory]]
		2. [[Software Engineering - Design patterns - Facade]]
		Important:
		3. [[Software Engineering - Design patterns - Singleton]]
		4. [[Software Engineering - Design patterns - Adapter]]
		5. [[Software Engineering - Design patterns - Decorator]]
		6. [[Software Engineering - Design patterns - Strategy]]
		7. [[Software Engineering - Design patterns - Observer]]
		8. [[Software Engineering - Design patterns - Command]]
		9. [[Software Engineering - Design patterns - DTO (Data Transfer Object)]]
		10. [[Software Engineering - Design patterns - Query]]
		11. [[Software Engineering - Design patterns - Builder pattern]]
### Functional programming
Important:
1. [[Software Engineering - Functional programming - Immutability]]
2. [[Software Engineering - Functional programming - Pure Functions]]
3. [[Software Engineering - Functional programming - Side effects]]
4. [[Software Engineering - Functional programming - Effect separation]]
5. [[Software Engineering - Functional programming - Higher-Order Functions]]
6. [[Software Engineering - Functional programming - Function composition]]
7. [[Software Engineering - Functional programming - Option (Maybe) variable type]]
8. [[Software Engineering - Functional programming - Result (Either) variable type]]
9. [[Software Engineering - Functional programming - Declarative & Imperative Programming]]
10. [[Software Engineering - Functional programming - Monads]]
11. [[Software Engineering - Functional programming - Lazy Evaluation]]
12. [[Software Engineering - Functional programming - Functional Concurrency]]
13. [[Software Engineering - Functional programming - Callbacks]]

Less important:
9. [[Software Engineering - Functional programming - Pattern Matching]]
# Concurrency and parallelism
1. [[Software Engineering - Concurrency]]
	Important:
	1. [[Software Engineering - Concurrency - Parallelism|Parallelism]] 
	2. [[Software Engineering - Concurrency - Threads & processes|Threads & processes]] 
	3. [[Software Engineering - Concurrency - Shared resources|Shared resources]] 
	4. [[Software Engineering - Concurrency - Critical section|Critical section]] 
	5. [[Software Engineering - Concurrency - Locks|Locks]] 
		1. [[Software Engineering - Concurrency - Mutex|Mutex]] 
		2. [[Software Engineering - Concurrency - Read-write lock|Read-write lock]] 
		3. [[Software Engineering - Concurrency - Distributed lock|Distributed lock]] 
	6. [[Software Engineering - Concurrency - Semaphores|Semaphores]] 
	7. [[Software Engineering - Concurrency - Thread pools|Thread pools]] 
	8. [[Software Engineering - Concurrency - Synchronization bugs|Synchronization bugs]] 
		1. [[Software Engineering - Concurrency - Lost notification|Lost notification]] 
		2. [[Software Engineering - Concurrency - Incorrect lock usage|Incorrect lock usage]] 
		3. [[Software Engineering - Concurrency - Visibility problems|Visibility problems]] 
		4. [[Software Engineering - Concurrency - Race conditions|Race conditions]] 
			1. [[Software Engineering - Concurrency - Race conditions - Lost update|Lost update]] 
			2. [[Software Engineering - Concurrency - Race conditions - Duplicate processing|Duplicate processing]] 
			3. [[Software Engineering - Concurrency - Race conditions - Out-of-order operations|Out-of-order operations]] 
		5. [[Software Engineering - Concurrency - Deadlocks|Deadlocks]] 
		6. [[Software Engineering - Concurrency - Concurrency anomaly|Concurrency anomaly]] 
			1. [[Software Engineering - Concurrency - Concurrency anomaly - Inconsistent reads|Inconsistent reads]] 
	9. [[Software Engineering - Concurrency - Techniques|Concurrency - Techniques]] 
		1. [[Software Engineering - Concurrency - Techniques - Task queue and scheduling|Task queue and scheduling]] 
			1. [[Software Engineering - Concurrency - Techniques - Task queue and scheduling - To do app example|To do app example]] 
		2. [[Software Engineering - Concurrency - Techniques - Coordinating multiple asynchronous operations|Coordinating multiple asynchronous operations]] 
		3. [[Software Engineering - Concurrency - Techniques - Optimistic locking|Optimistic locking]] 
		4. [[Software Engineering - Concurrency - Techniques - Pessimistic locking|Pessimistic locking]] 
		5. [[Software Engineering - Concurrency - Techniques - Transaction isolation|Transaction isolation]] 
		6. [[Software Engineering - Concurrency - Techniques - Using an idempotency key|Using an idempotency key]] 
		7. [[Software Engineering - Concurrency - Techniques - Preventing out-of-order changes in UI|Preventing out-of-order changes in UI]] 
		8. [[Software Engineering - Concurrency - Techniques - Preventing submitting the same request before the previous was finished|Preventing submitting the same request before the previous was finished]] 
	10. [[Software Engineering - Concurrency - Example problems and solutions|Example problems and solutions]] 
		
		Less important:
	11. [[Software Engineering - Concurrency - Condition variables]]
	12. [[Software Engineering - Concurrency - Monitors]]
	13. [[Software Engineering - Concurrency - Actor model]]
	14. [[Software Engineering - Concurrency - Deterministic schedulers]]
## Concurrency patterns
1. [[Software Engineering - Concurrency patterns - Reactor]]
2. [[Software Engineering - Concurrency patterns - Optimistic Concurrency Control (OCC)]]
3. Proactor pattern
4. Thread pool pattern
## Asynchronous programming
Important:
1. [[Software Engineering - Async programming models]]
	1. [[Software Engineering - Async programming models - Coroutines & tasks]]
	2. [[Software Engineering - Async programming models - Event loops]]
	3. [[Software Engineering - Async programming models - Concurrency]]
	4. [[Software Engineering - Async programming model vs multiple threads]]
## I/O operations
Less important:
1. [[Software Engineering - I-O operations]]
	1. [[Software Engineering - I-O resources]]
	2. [[Software Engineering - I-O events]]
	3. [[Software Engineering - Blocking vs non-blocking I-O]]
	4. [[Linux & Bash - Epoll]]
# System reliability
Important:
1. [[Software Engineering - Transactions]]
	1. [[Software Engineering - Transaction boundaries]]
	2. [[Software Engineering - ACID transactions]]
	3. [[Software Engineering - Transaction rollback]]
## Fault tolerance
1. [[Software Engineering - Fault tolerance]]
	1. [[Software Engineering - Fault tolerance - Timeouts]]
	2. [[Software Engineering - Fault tolerance - Retries with backoff]]
	3. [[Software Engineering - Fault tolerance - Circuit breakers]]
	4. [[Software Engineering - Fault tolerance - Idempotency]]
	5. [[Software Engineering - Fault tolerance - Bulkheads]]
	6. [[Software Engineering - Fault tolerance - Health checks]]
		1. [[Software Engineering - Deployment - Readiness & liveness probes]]
	7. [[Software Engineering - Fault tolerance - Heartbeats]]
	8. [[Software Engineering - Fault tolerance - Redundancy]]
		1. [[Software Engineering - Fault tolerance - Replication]]
	9. [[Software Engineering - Fault tolerance - Failover]]
	10. [[Backend Engineering - Fault tolerance - Distributed systems]]
		1. [[Backend Engineering - Distributed systems - Partial failures]]
		2. [[Backend Engineering - Distributed systems - Consensus]]
	11. [[Software Engineering - Fault tolerance - Event-driven architecture]]
		1. [[Software Engineering - Event-driven architecture - Dead Letter Queue (DLQ)]]
		2. [[Software Engineering - Event-driven architecture - Idempotency]]
		3. [[Software Engineering - Event-driven architecture - Ordering]]
		4. [[Software Engineering - Event-driven architecture - Delivery Guarantees]]
# Data formats and communication
## Serialization
1. [[Software Engineering - Serialization]]
	1. [[Software Engineering - Protocol Buffers]]
	2. [[Software Engineering - Avro]]
## Schema definition / validation formats
1. [[Software Engineering - Schema definition (validation) formats]]
	1. [[Software Engineering - JSON schema]]
# Algorithms and data structures
1. [[Software Engineering - Data structures]]
	1. [[Software Engineering - Data structures - Hash tables]]
	2. [[Software Engineering - Data structures - Trees]]
	3. [[Software Engineering - Data structures - Graphs]]
	4. [[Software Engineering - Data structures - Queues]]
	5. [[Software Engineering - Data structures - Heaps]]

2. [[Software Engineering - Algorithms]]
	1. [[Software Engineering - Complexity analysis]]
	2. [[Software Engineering - Searching]]
	3. [[Software Engineering - Sorting]]
	4. [[Software Engineering - Two pointers]]
	5. [[Software Engineering - Sliding window]]
	6. [[Software Engineering - Divide and conquer]]
	7. [[Software Engineering - Greedy algorithms]]
	8. [[Software Engineering - Dynamic programming]]
	9. [[Software Engineering - Backtracking]]
# Deployment
1. [[Software Engineering - Deployment]]
	1. [[Software Engineering - Deployment - Scaling]]
	2. [[Software Engineering - Deployment - Readiness & liveness probes]]
	3. [[Software Engineering - Deployment - Graceful shutdown]]
	4. [[Software Engineering - Deployment - Zero-downtime deployment]]
	5. [[Software Engineering - Deployment - Deployment rollback]]
	6. [[Software Engineering - Deployment - Resource requests and limits]]
	7. [[Software Engineering - Deployment - Autoscaling]]
	8. [[Software Engineering - Deployment - Deployment strategies]]
		1. [[Software Engineering - Deployment strategies - Rolling deployment]]
		- [[Software Engineering - Deployment strategies - Blue-green deployment]]
		- [[Software Engineering - Deployment strategies - Canary deployment]]
		- [[Software Engineering - Deployment strategies - Recreate deployment]]
# Operating systems and hardware
## Hardware
1. [[_Computer_hardware]]
2. [[_Hardware_abstraction]]
## Operating systems
1. [[_Linux & bash]]
2. [[__Operating_systems]]
### Containers
1. [[_Containers]]
# Tools
- Version control:
	- [[_Git]]
- Containers:
	- [[_Docker]]
- Event-driven systems:
	- [[_Kafka]]
- Programming languages
	1. [[__Programming_languages]]
# Projects to do
- [[Software Engineering - Projects to do]]
	- [[Software Engineering - Projects to do - Data and ML platform]]
		- [[Software Engineering - Projects to do - Data and ML platform - Python SDK]]
	- [[Software Engineering - Projects to do - RAG system]]
	- [[Software Engineering - Projects to do - Data governance app]]
# Topics to learn
## Topics to explore more
- (done) **Software architecture**
- (done) **Distributed systems**
- (done) **Object-oriented design**
- **Concurrency and asynchronous programming**
- **Networking and communication protocols**
- **Data storage and databases**
- **System reliability and fault tolerance**
- **API design**
- **Software engineering practices**
- **Event-driven architecture**
- **Security**
- **Operating systems and Linux**
- **Containers and infrastructure**
- **Algorithms and data structures**
- **Serialization and data formats**
- **Monitoring and observability**
- **Hardware fundamentals**
## Others
- search and recommendation systems (search indexing, ElasticSearch, OpenSearch)
- real-time systems
- System architecture patterns - [[Software Engineering - System architecture patterns|link]] 
## CI/CD
## Observability
- distributed tracing
- dashboards
- alerts
## Theoretical fields
- Algorithms and data structures
- Theory of computation
- programming language theory
- software engineering theory
- formal methods
- concurrent and distributed computing theory
- database theory
- computer systems theory
- information theory
- systems theory
### Deep theoretical, mathematical topics
- program semantics, especially denotational semantics - describing the meaning of programs mathematically
- Lambda calculus
- Type theory
- Formal verification