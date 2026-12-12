Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
Idempotency means that performing the same operation multiple times has the same final effect as performing it once.

For example, a HTTP request can be idempotent when performing the same request multiple times ends up with the same result as if performed once.

It is important to make sure we don't end up with duplicated when failures occur and we perform retries.

For example, in an app for creating a to-do list, we might have a scenario where:
- User creates a task
- frontend sends a request to backend and task is created in the database
- some error occurs (e.g. frontend can't talk to backend) and the response from backend doesn't reach the frontend
- frontend assumes that the request failed and retries creating the same task
- the same task is created twice

To prevent this, when sending a request to create a task, we could add to this request a unique idempotency key and store it in the database together with the task data.