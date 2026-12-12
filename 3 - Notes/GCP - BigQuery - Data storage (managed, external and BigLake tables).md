Tags: [[__DevOps]], [[__Infrastructure_Engineering]], [[__Cloud]] [[_GCP]]
#DevOps #InfrastructureEngineering #Cloud #GCP 

# Introduction
There are 3 types of tables in Big Query which differs in where the data is stored and who manages it:

|Table type|Physical storage|Who manages the data files?|
|---|---|---|
|Native BigQuery table|BigQuery-managed storage|BigQuery|
|External table|GCS|You / external processing tools|
|BigLake managed Iceberg table|GCS|BigQuery|
