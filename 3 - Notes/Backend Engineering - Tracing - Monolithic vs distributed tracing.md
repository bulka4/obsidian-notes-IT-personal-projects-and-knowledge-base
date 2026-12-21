Tags: [[__Backend_Engineering]]
#BackendEngineering 

## Monolithic
In a monolithic application, one request usually goes through one process:
```
User → Application → Database
```

Tracing will show us how much time different functions within a single application took:
```
Request
 ├─ authenticateUser()     10 ms
 ├─ calculatePrice()       50 ms
 ├─ queryDatabase()       200 ms  ← bottleneck
 └─ generateResponse()     20 ms
```
## Distributed
In a microservices system, the same request may travel through many services and tracing will show us how much time each service took to process the request:
```
User
 |
API Gateway        <- 10ms
 |
Auth Service       <- 20ms
 |
Order Service      <- 50ms
 |
Payment Service    <- 1000ms
 |
Inventory Service  <- 30ms
 |
Database           <- 10ms
```