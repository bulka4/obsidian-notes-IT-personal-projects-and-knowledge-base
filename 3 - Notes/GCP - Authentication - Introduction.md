Tags: [[__DevOps]], [[__Infrastructure_Engineering]], [[__Cloud]] [[_GCP]]
#DevOps #InfrastructureEngineering #Cloud #GCP 

# Introduction

# User credentials (local development)
You authenticate using your own Google account.

Install the Google Cloud CLI and run:
```bash
gcloud init
gcloud auth application-default login
```

This opens a browser where you sign in with your Google account.

Google saves credentials locally. When your Python script calls:
```python
client = storage.Client()
```

the SDK automatically discovers and uses those credentials.

Your Google account must have the necessary IAM permissions to access the bucket.

**When to use it:** Local development, testing and running scripts manually on your computer.
# Service account with a JSON key (local development)
We can create a service account, grant it permissions to access GCS, and generate a JSON key.

This key could be also saved in a secret store and read by a script running in the Cloud Run, but better option is the attached service account for this.

We can save it in a file:
```
credentials/
    gcs-service-account.json
```

and authenticate explicitly:
```python
from google.cloud import storageclient = storage.Client.from_service_account_json(    "credentials/gcs-service-account.json")
```

Alternatively, we can configure an environment variable:
```python
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/gcs-service-account.json"
```

Then use the ordinary client initialization:
```python
client = storage.Client()
```
# Attached service account (recommended for Google Cloud workloads)
We can associate a service account with the compute resource running our script, e.g. Cloud Run.

In this case `storage.Client()` automatically requests credentials and GCP provides short-lived access tokens.