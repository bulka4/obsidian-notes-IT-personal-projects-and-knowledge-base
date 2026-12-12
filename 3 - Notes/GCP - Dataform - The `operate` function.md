Tags: [[__DevOps]], [[__Infrastructure_Engineering]], [[__Cloud]] [[_GCP]]
#DevOps #InfrastructureEngineering #Cloud #GCP 

# Introduction
The `operate` function is used to create operations ([[GCP - Dataform - Operations|link]]).

For example, we can create a JavaScript module like this:
```javascript
tables.forEach((tableName) => {
  operate(`ext_${tableName}`, {
    hasOutput: true,
    project: getProject(),
    dataset: stagingDataset(),
    tags: ["external", "sisense"],
  }).queries((ctx) => `
    CREATE OR REPLACE EXTERNAL TABLE ${ctx.self()}
    OPTIONS (
      format = 'PARQUET',
      uris = ['gs://bucket_name/sisense/${tableName}/*.parquet']
    )
  `);
});
```

and here:
- `ext_${tableName}` is the name of the operation
- `project`, `dataset`, and `tags` will go to the `config` parameter in the created operation action
- `.queries()` defines the SQL query from the created operation action
- `ctx.self()` is the name of the operation

So this code will generate multiple operation actions for different values of the `tableName` variable, for example for `tableName = table_1` it will create an operation like this:
```sql
config{
	project: getProject(),
    dataset: stagingDataset(),
    tags: ["external", "sisense"],
}

CREATE OR REPLACE EXTERNAL TABLE ext_table_1
    OPTIONS (
      format = 'PARQUET',
      uris = ['gs://bucket_name/sisense/table_1/*.parquet']
    )
```