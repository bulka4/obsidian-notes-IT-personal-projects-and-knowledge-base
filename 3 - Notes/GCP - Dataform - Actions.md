Tags: [[__DevOps]], [[__Infrastructure_Engineering]], [[__Cloud]] [[_GCP]]
#DevOps #InfrastructureEngineering #Cloud #GCP 

# Introduction
Actions are defined in `.sqlx` files. They contain:
- configuration
- SQL query

They look like this:
```sql
config {
  type: "table"
}

SELECT *
FROM my_dataset.events;
```

There are different types of actions. We specify the type using the `config.type` parameter in the action definition.