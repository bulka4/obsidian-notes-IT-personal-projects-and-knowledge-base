Tags: [[__DevOps]], [[__Infrastructure_Engineering]], [[__Cloud]] [[_GCP]]
#DevOps #InfrastructureEngineering #Cloud #GCP 

# Introduction
Secrets stored in Google Secret Manager can be accessed using Python SDK.

We need the library: `pip install google-cloud-secret-manager`.

Python code for accessing a secret:
```python
from google.cloud import secretmanager

client = secretmanager.SecretManagerServiceClient()

name = "projects/my-project/secrets/external-api-token/versions/latest"

response = client.access_secret_version(
    request={"name": name}
)

token = response.payload.data.decode("UTF-8")

# Use the token
headers = {
    "Authorization": f"Bearer {token}"
}
```

Python script running in the Cloud Run can use attached service account to access the secret.

We can create a secret using the Google Cloud CLI:
```bash
printf '%s' 'my-external-api-token' | \
  gcloud secrets create external-api-token \
  --data-file=-
```