Tags: [[__Backend_Engineering]]
#BackendEngineering 

# Introduction
Load shedding is a technique where a system deliberately rejects or drops some incoming requests when it is overloaded, to prevent its performance from degrading or the entire system from failing.

Instead of accepting more work than it can handle, it protects its available capacity.

It doesn't create a queue where requests wait to be handled later, they are rejected.
# Example a to-do app
Let's consider as an example an app for creating a to-do list with tasks.

Imagine your backend can comfortably process 100 concurrent requests, but suddenly receives 1,000.

Without load shedding:
- Requests accumulate in queues.    
- Response times increase.    
- Threads and memory may become exhausted.    
- Eventually, the application may become unresponsive or fail.    

With load shedding:
- The backend accepts requests while capacity is available.    
- When it reaches its limit, it rejects additional requests.    
- Rejected clients can retry later.