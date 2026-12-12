Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
Optimistic locking is a technique where we prevent two processes from updating the same data at the same time.

It is done by adding a version to a database entry and changing this version every time we modify the entry. Every time a process wants to update an entry, it:
- reads the entry from a database
- modifies it
- checks the version of the read entry and compares it with the current version in the database
- if the versions are the same, then progress with saving the updated entry, otherwise fail
# Example
For example, we might have an app for creating a to-do list with tasks and two users (or two requests from the same user) read the same task.

Initially, the database contains:

|id|status|version|
|---|---|---|
|1|todo|0|

What happens is:
- Both requests A and B retrieve the task and see version `0`.
- Request A commits first, changes the status and sets the version to 1
- Request B tries to commit later
	- it expects version = 0
	- actual version in the database is 1 (changed already by the request A)
	- commit fails because versions don't match
# Example implementation in Java
In Java, we can implement this using Spring `@Version` annotation - [[Java Spring Data - Optimistic locking with `@Version`]].