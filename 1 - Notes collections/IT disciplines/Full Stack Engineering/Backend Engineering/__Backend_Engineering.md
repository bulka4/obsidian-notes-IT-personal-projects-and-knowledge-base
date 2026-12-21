Tags: [[__Backend_Engineering]]
#BackendEngineering 

# Full Stack Engineering
Full Stack Engineering fundamentals helpful to understand frontend:
[[__Full_Stack_Engineering]]
# Materials to learn from
1. [[Backend Engineering - Materials to learn from]]
# Application communication
1. [[Backend Engineering - Application communication]]
## Application communication concepts
1. [[Backend Engineering - Latency and throughput]]
	1. [[Backend Engineering - Latency metrics]]
## Synchronous and asynchronous communication
1. [[Backend Engineering - Synchronous vs asynchronous communication]]
### Asynchronous request processing
1. [[Backend Engineering - Asynchronous request processing]]
	1. [[Backend Engineering - Asynchronous request processing - Benefits and drawbacks]]
	2. [[Backend Engineering - Asynchronous request processing - Message queue]]
	3. [[Backend Engineering - Asynchronous request processing - Event-driven architecture (EDA)]]
		1. [[Software Engineering - Event-driven architecture (EDA)]]
	4. [[Backend Engineering - Asynchronous request processing - Sending back a response]]
		1. [[Backend Engineering - Asynchronous request processing - Sending back a response using pooling]]
		2. [[Backend Engineering - Asynchronous request processing - Sending back a response using webhook (callback)]]
		3. [[Backend Engineering - Asynchronous request processing - Sending back a response using WebSockets]]
		4. [[Backend Engineering - Asynchronous request processing - Sending back a response via shared storage]]
## Networking
[[_Networking]]
### Protocols
1. [[Networking - Protocols]]
   Protocols for the application layer:
	1. [[Networking - Protocols - HTTP]]
	2. [[Networking - Protocols - gRPC]]
	3. [[Networking - Protocols - WebSockets]]
	4. [[Networking - Protocols - SOAP (Simple Object Access Protocol)]]

	Protocols for the transport layer:
	5. [[Networking - Protocols - TCP]]
	6. [[Networking - Protocols - UDP]]
## Performance optimization
1. [[Backend Engineering - Application communication - Performance optimization]]
	1. [[Backend Engineering - Request batching]]
	2. [[Backend Engineering - Caching]]
# APIs
## API concepts
1. [[Backend Engineering - API]]
	1. [[Backend Engineering - Running an API]]
	2. [[Backend Engineering - API endpoint, route and handler]]
	3. [[Backend Engineering - API (HTTP, gRPC, etc.) server]]
## API servers
### HTTP servers
1. [[Backend Engineering - 2 main types of HTTP servers]]
## API design
1. [[Backend Engineering - API design principles]]
	1. [[Backend Engineering - API design principles - API documentation]]
	2. [[Backend Engineering - Bulk endpoints]]
	3. [[Backend Engineering - API versioning]]
2. [[Backend Engineering - API architectures]]
	1. [[Backend Engineering - API architectures - REST]]
	2. [[Backend Engineering - API architectures - GraphQL]]
	3. [[Backend Engineering - API architectures - API gateway]]
	4. [[Backend Engineering - API architectures - RPC]]
	5. [[Backend Engineering - Streaming API Architecture]]
		1. [[Backend Engineering - Streaming API Architecture - Implementations comparison]]
		2. [[Networking - Protocols - WebSockets]]
		3. [[Backend Engineering - Streaming API Architecture - Server-Sent Events (SSE)]]
		4. [[Backend Engineering - Streaming API Architecture - Chunked HTTP]]
		5. [[Backend Engineering - Streaming API Architecture - gRPC streaming]]
# Security
1. [[Backend Engineering - Security]]
	1. Secure protocols:
		1. [[Networking - Security - TLS]]
		2. [[Networking - Security - HTTPS]]
	2. [[Backend Engineering - Security - Authorization vs authentication]]
	3. Authentication:
		1. [[Backend Engineering - Security - Token-based authentication]]
			1. [[Backend Engineering - Security - JWT access token format]]
			2. [[Backend Engineering - Security - API key]]
		2. [[Backend Engineering - Security - SASL (Simple Authentication and Security Layer)]]
	4. Authorization:
		1. [[Backend Engineering - Security - OAuth2]]
		2. [[Backend Engineering - Security - RBAC authorization]]
		3. [[Backend Engineering - Security - ABAC authorization]]
		4. [[Backend Engineering - Security - Policy engine]]
		5. [[Backend Engineering - Security - ACL (Access Control List)]]
	5. Others:
		1. [[Backend Engineering - API architectures - API gateway]]
		2. [[Backend Engineering - Rate limiting]]
			1. [[Backend Engineering - Token bucket]]
			2. [[Software Engineering - Fault tolerance - Circuit breakers]]
# Distributed systems
1. [[Backend Engineering - Distributed systems]]
	1. Important (commonly used):
	2. [[Backend Engineering - Fault tolerance - Distributed systems]]
		1. Important (commonly used):
		2. [[Backend Engineering - Distributed systems - Partial failures]]
		3. Less important (less commonly used):
		4. [[Backend Engineering - Distributed systems - Consensus]]
			1. [[Backend Engineering - Distributed systems - FLP impossibility]]
	3. [[Backend Engineering - Distributed systems - Service discovery]]
	4. [[Backend Engineering - Distributed systems - CAP theorem]]
	5. [[Backend Engineering - Distributed systems - Backpressure]]
	6. [[Backend Engineering - Distributed systems - Load balancing]]
	7. Less important (less commonly used):
	8. [[Backend Engineering - Distributed systems - Clock (time) synchronization]]
	9. [[Backend Engineering - Distributed systems - Logical clocks (timestamps)]]
		1. [[Backend Engineering - Distributed systems - Lamport logical clock]]
		2. [[Backend Engineering - Distributed systems - Vector clocks]]
	10. [[Backend Engineering - Distributed systems - Conflict resolution]]
		1. [[Backend Engineering - Conflict resolution - Last Write Wins (LWW)]]
		2. [[Backend Engineering - Conflict resolution - CRDTs (Conflict-free Replicated Data Types)]]
	11. [[Backend Engineering - Distributed systems - Reconcilliation]]
## Data Consistency Patterns
1. [[Backend Engineering - Distributed systems - Data Consistency Patterns (distributed transactions)]]
	1. [[Backend Engineering - Data Consistency Patterns - Consistency boundaries]]
	2. [[Backend Engineering - Data Consistency Patterns - Saga]]
		- [[Backend Engineering - Saga pattern - Choreography (event-driven) type]]
		- [[Backend Engineering - Saga pattern - Orchestration type]]
	3. [[Backend Engineering - Data Consistency Patterns - 2PC]]
	4. [[Backend Engineering - Data Consistency Patterns - TCC]]
	5. [[Backend Engineering - Data Consistency Patterns - Outbox pattern]]
		- [[To-do app - Transactions - Delete tasks + update statistics + send event - Outbox pattern]]
	6. [[Backend Engineering - Data Consistency Patterns - Saga]]
		- Examples:
			- [[To-do app - Transactions - Delete tasks + update statistics + send event - Saga pattern]]
		- Types:
			- [[Backend Engineering - Saga pattern - Choreography (event-driven) type]]
			- [[Backend Engineering - Saga pattern - Orchestration type]]
	7. [[Backend Engineering - Data Consistency Patterns - Optimistic UI with rollback]]
## Consistency models
1. [[Backend Engineering - Distributed systems - Consistency models]]
	1. [[Backend Engineering - Consistency models - Strong consistency]]
	2. [[Backend Engineering - Consistency models - Sequential consistency]]
	3. [[Backend Engineering - Consistency models - Causal consistency]]
	4. [[Backend Engineering - Consistency models - Eventual consistency]]
	5. [[Backend Engineering - Consistency models - Weak consistency]]
	6. [[Backend Engineering - Consistency models - Read-your-writes  consistency]]
	7. [[Backend Engineering - Consistency models - Monotonic reads consistency]]
	8. [[Backend Engineering - Consistency models - Session consistency]]
# Preventing handling too many requests
1. [[Software Engineering - Concurrency - Techniques - Semaphores|Semaphores]] 
2. [[Software Engineering - Concurrency - Techniques - Thread pools|Thread pools]] 
3. [[Software Engineering - Concurrency - Techniques|Concurrency - Techniques]] 
	1. [[Software Engineering - Concurrency - Techniques - Semaphores|Semaphores]] 
	2. [[Software Engineering - Concurrency - Techniques - Thread pools|Thread pools]] 
	3. [[Software Engineering - Concurrency - Techniques - Task queue and scheduling|Task queue and scheduling]] 
		1. [[Software Engineering - Concurrency - Techniques - Task queue and scheduling - To do app example|To do app example]] 
	4. [[Software Engineering - Concurrency - Techniques - Coordinating multiple asynchronous operations|Coordinating multiple asynchronous operations]] 
	5. [[Software Engineering - Concurrency - Techniques - Optimistic locking|Optimistic locking]] 
	6. [[Software Engineering - Concurrency - Techniques - Pessimistic locking|Pessimistic locking]] 
	7. [[Software Engineering - Concurrency - Techniques - Transaction isolation|Transaction isolation]] 
	8. [[Software Engineering - Concurrency - Techniques - Using an idempotency key|Using an idempotency key]] 
	9. [[Software Engineering - Concurrency - Techniques - Preventing out-of-order changes in UI|Preventing out-of-order changes in UI]] 
	10. [[Software Engineering - Concurrency - Techniques - Preventing submitting the same request before the previous was finished|Preventing submitting the same request before the previous was finished]] 
4. [[Backend Engineering - Distributed systems - Backpressure|Backpressure]] 
5. [[Backend Engineering - Load shedding|Load shedding]] 
# Monitoring
1. [[Backend Engineering - Monitoring]]
	1. [[Backend Engineering - Monitoring - Tracing]]
		1. [[Backend Engineering - Tracing - Monolithic vs distributed tracing]]
		2. [[Backend Engineering - Tracing - Context Propagation]]
		3. [[Backend Engineering - Tracing - ]]
		4. [[Backend Engineering - Tracing - ]]
		5. [[Backend Engineering - Tracing - ]]
		6. [[Backend Engineering - Tracing - ]]
		7. [[Backend Engineering - Tracing - ]]
	2. [[Backend Engineering - Monitoring - Traces vs metrics vs logs]]
	3. [[Backend Engineering - Monitoring - Correlation ID]]
	4. [[Backend Engineering - Monitoring - service-level indicators (SLIs) and service-level objectives (SLOs)]]
	5. [[Backend Engineering - Monitoring - Tools for logging]]
		1. [[Python - Tools - Monitoring - The logging module]]
		2. [[Containers - Monitoring - Container log files]]
# Data storage
1. [[Backend Engineering - Data storage - Replication]]
2. [[Backend Engineering - Data storage - Sharding (partitioning)]]
	1. [[Backend Engineering - Sharding (partitioning) - Range partitioning]]
	2. [[Backend Engineering - Sharding (partitioning) - Hash partitioning]]
	3. [[Backend Engineering - Sharding (partitioning) - Directory-based partitioning]]
	4. [[Backend Engineering - Sharding (partitioning) - Consistent hashing]]
## Databases
[[_Databases]]
# Backend infrastructure
1. [[Backend Engineering - Infrastructure - Serverless API]]
# Tools
1. [[Backend Engineering - Tools - Backend frameworks]]