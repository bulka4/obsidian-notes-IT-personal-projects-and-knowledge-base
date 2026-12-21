Tags: [[__My_projects]]
#MyProjects 

# Introduction
The `interacting.kind.Dockerfile` file is used to build an image from which we can interact with kind through CLI using Helm and kubectl.

From inside of that image we can:
- Deploy Helm charts
- Interact with Kubernetes pods (checking statuses, logs, connecting to them and executing CLI commands)
