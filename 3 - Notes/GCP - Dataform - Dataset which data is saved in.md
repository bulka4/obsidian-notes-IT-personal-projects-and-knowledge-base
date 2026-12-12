Tags: [[__DevOps]], [[__Infrastructure_Engineering]], [[__Cloud]] [[_GCP]]
#DevOps #InfrastructureEngineering #Cloud #GCP 

# Introduction
In which dataset Dataform will save data depends on how we run it:
# Running code from a development workspace
When we run Dataform code from a development workspace, then data is saved in a dataset called `<schema>_<workspace>`, where:
- `<schema>` is the name of the schema specified in the Dataform code (`config.schema`)
- `<workspace>` is the name of the development workspace
# Running code using a release configuration
When running Dataform code using a release configuration ([[GCP - Dataform - Release configuration|link]]), we can specify the `schemaSuffix` parameter. 

Data will be saved in the dataset called `<schema>_<schemaSuffix>`, where:
- `<schema>` is the name of the schema specified in the Dataform code (`config.schema`)
- `<schemaSuffix>` is a parameter from a release configuration used