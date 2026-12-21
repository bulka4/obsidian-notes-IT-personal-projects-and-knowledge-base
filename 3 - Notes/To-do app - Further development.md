Tags: [[__My_projects]]
#MyProjects 

# To do next
- think about concurrent processing of multiple tasks
# Frontend
## Error handling
potentially:
- remove displaying error in the `TaskList` component as the `addTask` function errors are handled in the `App` component.
- or handle errors from the `addTask` only in the `TaskList` component using the same `handleApiError` function from the `App` component. Then, the `TaskList` component will have access to the states of the `App` component and will be able to modify them through the `handleApiError` function. 
# Concurrent processing of multiple tasks
[[To-do app - Further development - Concurrency]]
# Handling too many incoming requests
This is another thing I'd definitely implement.

Imagine 10,000 requests arrive within a few seconds.

You don't want to create an unlimited number of threads or overload your database.

Introduce several mechanisms.
## 1. Thread pool
Use a bounded thread pool ([[Java Spring - Creating a thread pool with `@Async`|link]]) to limit concurrent execution.

For example:
```
Incoming requests: 10,000

Worker threads: 20
Maximum queued requests: 100

Remaining requests:
  Rejected or deferred
```

In Spring MVC, learn how request handling uses the servlet container's thread pool. Then experiment with a separate `ThreadPoolExecutor` for background tasks.
## 2. Semaphores
Use semaphores ([[Java - Concurrency tools - Semaphores|link]]) to limit number of threads that can access database at the same time.
## 3. Rate limiting
Use rate limiting to limit requests (e.g. 100 requests per 1 minute) per user or API key, for example like explained here:
1. [[Java - Rate limiting - Guava RateLimiter]]
2. [[Java - Rate limiting - Bucket4j]]
## 5. Load shedding
Use load shedding ([[Backend Engineering - Load shedding|link]]) - when the system is overloaded, reject lower-priority requests rather than allowing the entire application to become unresponsive.
# Concurrent bulk operations and transactions
Transactions to implement:
- Delete tasks + update statistics + send event
- Edit task + optimistic UI update

Implementation ideas:
- Delete tasks + update statistics + send event
	- [[To-do app - Transactions - Delete tasks + update statistics + send event - Outbox pattern|Outbox pattern]] 
	- [[To-do app - Transactions - Delete tasks + update statistics + send event - Saga pattern|Saga pattern]] 
- Edit task + optimistic UI update
	- [[To-do app - Transactions - Edit task + optimistic UI update|Edit task + optimistic UI update]] 

Other ideas:
- 2PC
# Code testing
[[To-do app - Code testing]]
# Pagination
[[To-do app - Pagination]]
# Database migrations
Example implementation - [[Databases - Migrations implementation example - Flyway, Spring Data JPA, SQL]].
# Observability
- Metrics - [[To-do app - Metrics]]
- Traces - [[To-do app - Traces]]
# Other ideas to implement
Priority 1:
- monitoring / observability / Logging (metrics, logs, traces)
- API documentation (OpenAPI/Swagger)
- Scheduled jobs
	- Spring Scheduler, background tasks, job state, handling overlapping executions
	- for example update some statistics
- Caching
	- Redis or local caching, cache invalidation, stale data, cache-aside pattern
- searching through tasks

Priority 2:
- Live updates using WebSockets or SSE
	- allow multiple users to edit the same task and see each other updates without refreshing the page
- Offline modifications and synchronization
	- Allow users to update tasks offline, save changes in a local database in the frontend
	- When the connection returns, the application must synchronize local modifications with the server

Priority 3:
- Event sourcing / audit log
	- use logs / events to: show task history, audit changes, investigate unexpected modifications, rebuild a statistics projection
	- reconstruct task from its events
- handle duplicate event delivery - Process the same task event multiple times

Other ideas to think about:
- other authentication mechanisms (e.g. SSO using a Google account)
- Develop some plugins
- Dependency management (maybe something else than dependency injection?)