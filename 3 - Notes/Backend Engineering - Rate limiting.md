Tags: [[__Backend_Engineering]]
#BackendEngineering 

# Introduction
Rate limiting is a technique for limiting how many times a section of code is allowed to be executed over time. For example, it can allow for max 100 API calls per minute per API key ([[Backend Engineering - Security - API key|link]]).

If someone sends more requests than the allowed limit, the server sends response `429 Too many requests`.
# Storing information about number of requests made by users
For example Redis database can be used to store information about how many requests each user has already made.

It can be a shared database used by many Kubernetes pods running application.
# Techniques for implementing rate limiting
- Token bucket - [[Backend Engineering - Token bucket|link]] 
- Circuit braker - [[Software Engineering - Fault tolerance - Circuit breakers|link]] 
# Example implementation
1. [[Java - Rate limiting]]