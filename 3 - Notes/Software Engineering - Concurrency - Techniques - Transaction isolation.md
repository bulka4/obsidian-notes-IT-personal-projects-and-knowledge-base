Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
saction isolation is a property that defines how much one database transaction can observe the effects of other concurrently running transactions.

For example, imagine two transactions:
- Transaction A reads a task whose status is `PENDING`.    
- Transaction B changes the status to `COMPLETED` and commits.    
- Transaction A reads the task again.    

Depending on the isolation level, transaction A might see `PENDING` again or see the updated `COMPLETED` value.

Isolation levels define which concurrency anomalies are allowed.
# Isolation levels

|Isolation level|Behavior|
|---|---|
|`READ_UNCOMMITTED`|May allow reading uncommitted changes from other transactions (dirty reads).|
|`READ_COMMITTED`|Reads only committed data, but repeated reads may return different values.|
|`REPEATABLE_READ`|Re-reading previously read data generally returns the same values; exact guarantees depend on DB.|
|`SERIALIZABLE`|Strongest standard isolation; transactions behave as if executed one after another, though the database may use different mechanisms to achieve this.|

For example, under `READ_COMMITTED`:
1. Transaction A reads `PENDING`.    
2. Transaction B updates the task to `COMPLETED` and commits.    
3. Transaction A reads it again and sees `COMPLETED`.    

This is called a non-repeatable read.