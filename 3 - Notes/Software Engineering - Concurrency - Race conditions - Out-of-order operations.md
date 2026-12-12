Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
Requests from the same client can finish in a different order from the order in which they were sent.

Example:
1. User changes task status to `in progress`. Request A is sent.
2. User quickly changes it to `done`. Request B is sent.
3. Request B finishes first and saves done.
4. Request A finishes later and saves `in progress`.

The final status is incorrect from the user's perspective.

Or another example is when changes in UI happen in different order than the requests were made that cause those UI changes.

Solutions:
- Version numbers / optimistic concurrency control.
- Request sequencing or cancellation of outdated requests.
- Serialize operations when ordering matters.

This can happen even with a single user and a single frontend.