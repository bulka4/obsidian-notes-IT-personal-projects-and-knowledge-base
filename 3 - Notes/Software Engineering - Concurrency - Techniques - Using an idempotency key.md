Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
To prevent duplicate processing ([[Software Engineering - Concurrency - Race conditions - Duplicate processing|link]]), we can use an idempotency key.
# How it works
For example, in an app where we create a to-do list with tasks, there might be a situation where:
- User creates a task
- frontend sends a request to backend and task is created in the database
- some error occurs (e.g. frontend can't talk to backend) and the response from backend doesn't reach the frontend
- frontend assumes that the request failed and retries creating the same task
- the same task is created twice

To prevent this, when sending a request to create a task, we could add to this request a unique key and store it in the database together with the task data.