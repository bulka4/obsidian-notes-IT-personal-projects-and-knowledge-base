Tags: [[__DevOps]], [[__Infrastructure_Engineering]], [[__Cloud]] [[_GCP]]
#DevOps #InfrastructureEngineering #Cloud #GCP 

# Introduction
Options for storing secrets:
1. **Google Secret Manager** ([[GCP - Secrets - Google Secret Manager|link]]) – dedicated service for storing secrets.
2. **Environment variables** ([[GCP - Secrets - Environment variables|link]]) – pass secrets to the application when it starts.
3. **Mounted files** – make secrets available as files inside the application environment.
4. **Encrypted configuration files** – store encrypted secrets and decrypt them at runtime.
