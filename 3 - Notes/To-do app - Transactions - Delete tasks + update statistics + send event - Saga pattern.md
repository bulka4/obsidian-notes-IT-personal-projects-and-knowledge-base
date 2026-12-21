Tags: [[__My_projects]]
#MyProjects 

# Introduction
This document describes how to implement a transaction in a to-do app ([[To-do app|link]]) consisting of operations:
- Delete tasks
- update statistics 
- send event (using async communication ([[Software Engineering - Event-driven architecture (EDA)|link]]))

It is a transaction so either all operations succeed or none takes effect.

We will use the Saga pattern ([[Backend Engineering - Data Consistency Patterns - Saga|link]]). 

This is an idea, not implemented yet.
# Workflow overview
```mermaid
flowchart TD
    A[Start Saga] --> B[Delete tasks]
    B --> C[Update statistics]
    C --> D[Publish event]
    D --> E[COMPLETED]

    B -->|Failure| F[FAILED]
    C -->|Failure| G[Restore deleted tasks]
    D -->|Failure| H[Reverse statistics]
    H --> I[Restore deleted tasks]
    G --> J[COMPENSATED]
    I --> J
```
# Data
We can use such a table for storing information about the progress of a task deletion workflow:
```sql
CREATE TABLE deletion_workflows (
    id UUID PRIMARY KEY,
    status VARCHAR(30) NOT NULL,
    task_count INT NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    tasksDeleted,
    statisticsUpdated,
    eventPublished,
    statisticsCompensated,
    tasksRestored,
    errorMessage,
    
);
```

If application restarts during a workflow, using this data we will know where we finished at.

Possible states:
- `STARTED`    
- `TASKS_DELETED`    
- `STATISTICS_UPDATED`    
- `EVENT_PUBLISHED`    
- `COMPLETED`    
- `FAILED`    
- `COMPENSATING`    
- `COMPENSATION_FAILED`    

The orchestrator would:
1. Create a workflow record.    
2. Delete tasks.    
3. Update statistics.    
4. Publish the event.    
5. Mark the workflow completed.    

If a step fails, it can decide whether to retry, compensate, or leave the workflow pending for recovery.
## Why track workflow state?
Suppose the application crashes after deleting tasks but before updating statistics.

Without a workflow record, it's difficult to know which operations have already succeeded.

With a record, a recovery process can find unfinished workflows and resume from the appropriate step.
# Saga orchestrator code
`SagaExecution` - `@Entity` class representing a database record
```java
@Entity
@Table(name = "saga_executions")
public class SagaExecution {
    @Id
    private UUID id;

    @Column(nullable = false)
    private String status;
    
    // Define the rest of the columns: tasksDeleted, statisticsUpdated, etc.
    ...
    
    protected SagaExecution() {}

    public SagaExecution(UUID id) {
        this.id = id;
        this.status = "STARTED";
    }
}
```

`SagaStatus` enum:
```java
public enum SagaStatus {
    STARTED,
    IN_PROGRESS,
    COMPENSATING,
    COMPLETED,
    FAILED,
    COMPENSATION_FAILED
}
```

`SagaExecutionRepository` - for working with a database:
```java
public interface SagaExecutionRepository
        extends JpaRepository<SagaExecution, UUID> {
}
```

State management service:
```java
@Service
public class SagaStateService {
    private final SagaExecutionRepository repository;

    public SagaStateService(SagaExecutionRepository repository) {
        this.repository = repository;
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public SagaExecution create() {
    // create an entry in the database table `saga_executions` with a random ID
        SagaExecution saga =
                new SagaExecution(UUID.randomUUID());

        return repository.save(saga);
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void update(
            UUID id,
            Consumer<SagaExecution> updateAction) {
	// Update a specific entry in the database table `saga_executions`
        SagaExecution saga = repository.findById(id)
                .orElseThrow();

        updateAction.accept(saga);
        repository.save(saga);
    }
}
```

Saga orchestrator for deleting tasks:
```java
@Service
public class DeleteTasksSaga {
    private final TaskService taskService;
    private final StatisticsClient statisticsClient;
    private final EventClient eventClient;
    private final SagaStateService sagaStateService;

    public DeleteTasksSaga(
            TaskService taskService,
            StatisticsClient statisticsClient,
            EventClient eventClient,
            SagaStateService sagaStateService) {

        this.taskService = taskService;
        this.statisticsClient = statisticsClient;
        this.eventClient = eventClient;
        this.sagaStateService = sagaStateService;
    }

    public void execute(List<Long> taskIds) {
        SagaExecution saga = sagaStateService.create();
        UUID sagaId = saga.getId();

        List<Task> deletedTasks = null;

        // STEP 1: Delete tasks
        try {
            // delete a task in a database
            deletedTasks = taskService.deleteTasks(taskIds);

			// update saga workflow state - add info about deleting tasks
            sagaStateService.update(sagaId, s -> {
                s.setTasksDeleted(true);
                s.setStatus("IN_PROGRESS");
            });
        } catch (Exception e) {
            fail(sagaId, e);
            throw new SagaFailedException("Task deletion failed", e);
        }

        // STEP 2: Update statistics
        try {
            // update statistics (by making API call)
            statisticsClient.incrementDeletedTasks(
                    deletedTasks.size()
            );

			// update saga workflow state - add info about updating statistics
            sagaStateService.update(sagaId, s ->
                    s.setStatisticsUpdated(true)
            );
        } catch (Exception e) {
            compensate(sagaId, deletedTasks);
            fail(sagaId, e);
            throw new SagaFailedException("Statistics update failed", e);
        }

        // STEP 3: Publish event
        try {
            eventClient.publishTasksDeleted(taskIds);

            sagaStateService.update(sagaId, s ->
                    s.setEventPublished(true)
            );

        } catch (Exception e) {
            compensate(sagaId, deletedTasks);
            fail(sagaId, e);
            throw new SagaFailedException("Event publishing failed", e);
        }

        sagaStateService.update(sagaId, s ->
                s.setStatus("COMPLETED")
        );
    }

    private void compensate(
            UUID sagaId,
            List<Task> deletedTasks) {
	// function for compensating performed tasks
        sagaStateService.update(sagaId, s ->
                s.setStatus("COMPENSATING")
        );

        try {
	        // undo the statistic change we made
            statisticsClient.decrementDeletedTasks(
                    deletedTasks.size()
            );

			// update the saga state - add info about undoing stastic change
            sagaStateService.update(sagaId, s ->
                    s.setStatisticsCompensated(true)
            );

        } catch (Exception e) {
            recordCompensationFailure(sagaId, e);
        }

        try {
            // restore deleted tasks
            taskService.restoreTasks(deletedTasks);

			// update the saga state - add info about restored tasks
            sagaStateService.update(sagaId, s ->
                    s.setTasksRestored(true)
            );

        } catch (Exception e) {
            recordCompensationFailure(sagaId, e);
        }
    }

    private void fail(UUID sagaId, Exception e) {
        sagaStateService.update(sagaId, s -> {
            s.setErrorMessage(e.getMessage());
            s.setStatus("FAILED");
        });
    }

    private void recordCompensationFailure(
            UUID sagaId,
            Exception e) {

		// update the saga state - add info about failed compensation
        sagaStateService.update(sagaId, s -> {
            s.setErrorMessage(e.getMessage());
            s.setStatus("COMPENSATION_FAILED");
        });
    }
}
```
# Important improvements still needed
This is a high-level implementation, not yet crash-safe. There are several things to address before relying on it:
1. **Persist compensation intent before executing it.** Otherwise, a crash between a compensation and its state update can make recovery ambiguous.    
2. Store the original task data (or a durable snapshot/reference) so that deleted tasks can be restored after a restart. A Java `List<Task>` in memory isn't sufficient.    
3. Add a recovery worker that finds unfinished Saga executions and resumes or retries their pending steps.    
4. Use idempotency keys for HTTP operations. For example, the Statistics service should recognize a repeated `incrementDeletedTasks` request for the same Saga.    
5. Use separate transactions for every business step and compensation, as well as the Saga state updates.    

**One particularly important issue:** the current code compensates the statistics operation whenever event publishing fails, but doesn't check whether statistics compensation has already succeeded. If the process crashes and resumes, it could decrement the counter twice. Persisting compensation progress and making compensations idempotent solves this.

For now, this structure gives you the basic architecture: an orchestrator, a durable workflow record, individual steps, and compensating actions.
# Ideas what to add
- A production Saga may use an orchestrator, a workflow engine, or a custom state machine. For learning, a custom Spring service and DB table are sufficient.