Tags: [[__Backend_Engineering]]
#BackendEngineering 

# Introduction
Saga pattern is a data consistency pattern ([[Backend Engineering - Distributed systems - Data Consistency Patterns (distributed transactions)|link]]) used in distributed microservices ([[Backend Engineering - Distributed systems|link]]).

In case of partial failures (some operations succeeded and some failed), in the Saga pattern we use compensating actions which can cancel actions performed earlier. 
# Examples
## E-commerce app
For example, when we have services like:
- Order Service → create order
- Payment Service → charge card
- Inventory Service → reserve stock

and service 3 failed - product can't be sent, then we can perform as compensating steps - return money and cancel the order.
## To-do app
[[To-do app - Transactions - Delete tasks + update statistics + send event - Saga pattern]]
# Two types
- [[Backend Engineering - Saga pattern - Choreography (event-driven) type]]
- [[Backend Engineering - Saga pattern - Orchestration type]]
