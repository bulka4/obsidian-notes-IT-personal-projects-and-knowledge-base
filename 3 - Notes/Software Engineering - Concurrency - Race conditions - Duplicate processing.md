Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
Two requests attempt to perform an operation that should happen only once.

Examples: 
- A user clicks the "Pay" button twice,
- Two requests arrive because the frontend retries after a timeout.

Both requests might charge the user.

Solutions:
- Idempotency keys.
- Database unique constraints.
- Atomic database operations.

An idempotency key is a unique identifier associated with an operation. If the same request is received again with the same key, the backend returns the previous result instead of performing the operation again.
# Examples
## Checking and inserting
Imagine a user registering with an email address.

Two registration requests arrive simultaneously:
1. Request A checks whether the email exists. It doesn't.
2. Request B checks whether the email exists. It doesn't.
3. Request A inserts the user.
4. Request B also tries to insert the user.

Without proper protection, you might end up with duplicate accounts.

Solutions:
- Database UNIQUE constraint on email.
- Handle unique-constraint violations in the backend.
- Don't rely exclusively on checking before inserting.
## Duplicate background job execution
Imagine you have a background worker processing orders.

Two workers accidentally pick up the same order and both process it.

Example: Both workers send a confirmation email or generate the same invoice.

Solutions:
- Atomic job claiming.
- Distributed locks.
- Idempotent job processing.
- Database constraints to prevent duplicate results.
## Submitting the same request after an error (retry)
There might be a situation where:
- frontend sends a request to backend and it is processed successfully in the backend
- some error occurs (e.g. frontend can't talk to backend) and the response from backend doesn't reach the frontend
- frontend assumes that the request failed and retries sending the same request
- the request is processed twice (e.g. item is added twice to a shopping cart)

To prevent this, we can use an idempotency key ([[Software Engineering - Concurrency - Techniques - Using an idempotency key|link]]) - when sending a request to create a task, we could add to this request a unique key and store it in the database together with the task data.
## Submitting the same request before the previous one was finished
There might be a situation where:
- user make a request from UI (e.g. clicks on a button)
- before the request is finished, user makes the same request again

For example, in an app for creating a to-do list with tasks, user might create a task with the same title twice.

We might want to prevent situations like that, for example like here - [[Software Engineering - Concurrency - Techniques - Preventing submitting the same request before the previous was finished|link]].