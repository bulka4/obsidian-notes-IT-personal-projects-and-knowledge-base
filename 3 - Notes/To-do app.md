Tags: [[__My_projects]]
#MyProjects 

# Introduction
Create one app using different tech stacks:
- Frontend - React + TypeScript
- Backend:
	- Java + Spring
	- C# + .NET

This is an app allowing users to create a to do list with tasks and adding statuses to those tasks (to do, in progress, completed).
# Further development
- [[To-do app - Further development|Further development]] 
	- [[To-do app - Further development - Concurrency|Concurrency]] 
	- transactions:
		- Delete tasks + update statistics + send event
			- [[To-do app - Transactions - Delete tasks + update statistics + send event - Outbox pattern|Outbox pattern]] 
			- [[To-do app - Transactions - Delete tasks + update statistics + send event - Saga pattern|Saga pattern]] 
		- [[To-do app - Transactions - Edit task + optimistic UI update|Edit task + optimistic UI update]] 
	- [[To-do app - Code testing|Code testing]] 
	- [[To-do app - Large dataset handling in frontend]]
		- [[To-do app - Pagination]]
		- [[Frontend - Infinite scrolling with virtualization and cache management]]
	- [[Databases - Migrations implementation example - Flyway, Spring Data JPA, SQL|Database migrations]] 
	- Observability
		- [[To-do app - Metrics|Metrics]] 
		- [[To-do app - Traces|Traces]] 
# Software architecture
[[To-do app - Software architecture]]
- [[To-do app - Software architecture - Frontend]]
- [[To-do app - Software architecture - Backend]]
- [[To-do app - Software architecture - Concurrency]]
# Infrastructure
[[To do list app using different languages and frameworks - Infrastructure]]
- [[To-do app - Infrastructure - Docker image for interacting with kind]]
- [[To-do app - Infrastructure - Mounting local files to the kubernetes pods]]
- [[To-do app - Infrastructure - Setup for development and debugging]]
## Infrastructure setup guide
[[To do list app using different languages and frameworks - Infrastructure setup guide]]
- [[To-do app - Infrastructure setup guide - Java backend on kind]]
	- [[To-do app - Infrastructure - Mounting local files to the kubernetes pods]]
- [[To-do app - Infrastructure setup guide - Vite setup for a local React development]]
# ChatGPT prompts
[[To do list app using different languages and frameworks - ChatGPT prompts]]
# Questions
# Debugging
[[To-do app - Debugging]]
## Potential things to check
- 