Tags: [[__My_projects]]
#MyProjects 

# Introduction
This document describes how to implement a transaction in a to-do app ([[To-do app|link]]) consisting of operations:
- Delete tasks
- update statistics
- send event (using async communication ([[Software Engineering - Event-driven architecture (EDA)|link]]))

It is a transaction so either all operations succeed or none takes effect.

We will use the Outbox pattern ([[Backend Engineering - Data Consistency Patterns - Outbox pattern|link]]).

This is an idea, not implemented yet.

The process is:
- receive delete request
- begin db transaction
- delete 100 tasks
- insert `tasksDeleted` event into the outbox table
- commit db transaction
- background publisher reads the outbox table and:
	- publishes event to broker
	- marks event as published
	- updates statistics

The key guarantee is:
- If deletion fails, an event is not published.    
- If the deletion commits, the event is persisted in the outbox table in the database and can be published later.    
- If the broker ([[Software Engineering - Event-driven architecture - Message broker|link]]) is temporarily unavailable, the publisher can retry.   
# Why not publish directly to broker inside the transaction?
Imagine:
```java
@Transactional
public void deleteTasks(List<Long> ids) {
    taskRepository.deleteAllById(ids);

    kafkaTemplate.send("tasks-deleted", new TasksDeletedEvent(ids));
}
```

Potential failure:
- Kafka accepts the event.    
- The database transaction subsequently fails and rolls back.    
- Statistics service receives an event claiming tasks were deleted, but they still exist in the DB.    

The Outbox avoids this inconsistency by storing the event in the same DB transaction as the deletion.
# Database structure
For example, we might have:
```sql
CREATE TABLE outbox_events (
    id UUID PRIMARY KEY,
    event_type VARCHAR(100) NOT NULL,
    payload JSON NOT NULL,
    created_at TIMESTAMP NOT NULL,
    published_at TIMESTAMP NULL
);
```
# Spring implementation
When deleting a task, we save information about the event in the `outbox_events` table:
```java
@Transactional
public void deleteTasks(List<Long> taskIds) {
    List<Task> tasks = taskRepository.findAllById(taskIds);

    taskRepository.deleteAll(tasks);

    TasksDeletedEvent event =
        new TasksDeletedEvent(taskIds, tasks.size());

    outboxRepository.save(
        OutboxEvent.from(event)
    );
}
```

A separate publisher periodically reads unpublished outbox events and sends them to the broker.
```java
@Scheduled(fixedDelay = 1000)
public void publishOutboxEvents() {
    List<OutboxEvent> events =
        outboxRepository.findUnpublished();

    for (OutboxEvent event : events) {
        try {
            eventPublisher.publish(event);
            event.markPublished();
            outboxRepository.save(event);
        } catch (Exception e) {
            log.error("Failed to publish event {}", event.getId(), e);
        }
    }
}
```

This is also simplified. In a real implementation, you'd need to consider concurrent publishers, locking or claiming events, retry delays, and marking events published safely.
# What if publishing an event succeeds but marking the event fails?
This can happen:
1. Publisher sends event successfully.    
2. Broker accepts event.    
3. Publisher crashes before marking it published.    
4. Publisher restarts and publishes the event again.    

So **the Outbox pattern typically provides at-least-once delivery, not exactly-once delivery**.

Consumers should be idempotent, for example by storing processed event IDs and ignoring duplicate events.
# What about statistics?
The statistics service which updates statistics, can:
- consume `TasksDeleted` event from a broker and update statistics
- or read the event from the outbox table and update statistics

For example, by reading an event:
```java
@Transactional
public void handle(TasksDeletedEvent event) {
    if (processedEventRepository.existsById(event.id())) {
        return;
    }

    statisticsRepository.incrementDeletedTasks(
        event.taskCount()
    );

    processedEventRepository.save(
        new ProcessedEvent(event.id())
    );
}
```

The statistics update and processed-event record should be committed in the same transaction.

This gives us a workflow where:
- Task deletion is immediately consistent in the Todo DB.    
- Event publishing is retried until successful.    
- Statistics update eventually becomes consistent.    
- Duplicate event deliveries don't double-count, assuming the consumer's idempotency mechanism is implemented correctly.    