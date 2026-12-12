Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
When a client sends many requests at once, instead of processing all of them at once, we can:
- add requests to a queue
- process a limited number of requests at a time instead of all of them
- process one portion or requests, once completed process another portion

We can implement this in frontend, backend or both.

The important distinction is that a frontend scheduler controls traffic from that particular client, while a backend scheduler can control work across all clients.
# Example
Here is an example of how we can implement this in an app for creating a to-do list with tasks created using JavaScript and Java Spring Boot: [[Software Engineering - Concurrency - Techniques - Task queue and scheduling - To do app example]].