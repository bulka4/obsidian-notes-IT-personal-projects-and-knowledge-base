Tags: [[__Backend_Engineering]]
#BackendEngineering 

# Introduction
**Optimistic UI with rollback** is a technique in which an application updates its user interface immediately, assuming that an operation will succeed, and reverses the update if the operation later fails.
# General workflow
1. **Save the current state** so it can be restored if necessary.    
2. **Apply the change optimistically** in the UI without waiting for backend confirmation.    
3. **Send the operation** to the backend or another external system.    
4. **Commit the optimistic change** if the operation succeeds.    
5. **Rollback the change** by restoring the previous state if the operation fails.    
# Purpose
- Improve perceived responsiveness.    
- Avoid making users wait for network requests.    
- Maintain UI consistency with the authoritative backend state.    
- Recover from failed operations without leaving incorrect data displayed.    

It is a form of **client-side state management and failure recovery**, rather than a distributed transaction.