Tags: [[__DevOps]], [[__Infrastructure_Engineering]], [[__Cloud]] [[_GCP]]
#DevOps #InfrastructureEngineering #Cloud #GCP 

# Introduction
Operation is a type of action that lets us to define a SQL query and run it in BigQuery. Dataform will run the exact query without modifying it.

We define it like that:
```sql
config {
  type: "operations"
}

CREATE OR REPLACE TABLE my_dataset.events_copy AS
SELECT *
FROM my_dataset.events;
```

This operation will work the same as this table action:
```sql
config {
  type: "table"
}

SELECT *
FROM my_dataset.events;
```

So the difference between an operation and a table action is that:
- table action:
	- SQL code will be modified by Dataform and then executed in BigQuery
	- the new SQL code will contain something like `CREATE OR REPLACE TABLE ... AS SELECT ...
- operation action:
	- the exact SQL query which we define will be executed in BigQuery, without modifying it