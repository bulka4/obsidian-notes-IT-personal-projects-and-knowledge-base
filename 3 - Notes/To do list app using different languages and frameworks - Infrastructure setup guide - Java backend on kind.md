Tags: [[__My_projects]]
#MyProjects 

# Introduction
This document describes how to set up Vite running React frontend and Java Spring backend as two separate deployments on the kind (a local kubernetes cluster) that works together.
# Preparing images and a kind cluster
- Start Docker engine
- Start the kind cluster:
	```bash
	# Run this from the repo root folder
	kind create cluster --name to-do-app --config kind-config.yaml
	```
- Build Docker images:
	```bash
	docker build -t vite -f frontend/vite.Dockerfile frontend
	docker build -t spring -f backend/spring.Dockerfile backend
	```
- Push images to kind:
	```bash
	kind load docker-image vite --name to-do-app
	kind load docker-image spring --name to-do-app
	```
- Copy the `.kube` folder (usually located at `C:\Users\username`) into the repo root folder 
	- so it can be copied into the image we build in the next step
	- It will be used for interacting with kind from the container
- Build and run the image for interacting with kind ([[To do list app using different languages and frameworks - Infrastructure - Docker image for interacting with kind|link]]):
```bash
# Run this from the repo root folder
docker build -t interacting-kind -f interacting.kind.Dockerfile .
docker run -it --rm interacting-kind bash
```
# Cleanup
How to clean up resources when we are done.

Cleanup of Docker images:
```bash
# remove all containers
docker rm $(docker ps -aq)

# remove all images
docker rmi $(docker image ls -aq)

# remove build cache
docker image prune -a
docker builder prune -a

# remove everything (images, containers, cache, volumes)
docker system prune --all --volumes
```

Delete the kind cluster:
```bash
kind delete cluster --name to-do-app
```
# Deploy HTTP servers
Install the Helm chart deploying HTTP servers:
```bash
# Run this from the /root/kubernetes/helm_chart folder
helm install todo-app .
```

run the java app:
```bash
java -jar target/todo-backend-0.0.1-SNAPSHOT.jar --server.address=0.0.0.0
```
# Important info about development
Important info about code development on kind: [[To do list app using different languages and frameworks - Infrastructure - Setup for development and debugging]].