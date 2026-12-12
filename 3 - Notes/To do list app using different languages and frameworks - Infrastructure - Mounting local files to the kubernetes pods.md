Tags: [[__My_projects]]
#MyProjects 

# Introduction
We mount local files to the kubernetes pods so we can change the code locally and run it in pods without rebuilding all the images.

We make the local `to_do_app/backend` folder available in the Spring pod and the `to_do_app/frontend` folder available in the Vite pod.
# How it works
We configure in the `kind-config.yaml` to make the local repository `to_do_app` available in kind nodes:
```yaml
extraMounts:
  # Mounting code with services to run in pods
  - hostPath: C:/Users/mbulka/Documents/projects/my_projects/learning/to_do_app
	containerPath: /app
```

then, in Helm manifests, we mount those local folders to created pods:

`kubernetes/helm_chart/templates/spring-deployment.yaml`
```yaml
volumeMounts:
	- name: app-volume
	  mountPath: /app
volumes:
	- name: app-volume
	  hostPath:
		path: /app/backend
		type: Directory
```

`kubernetes/helm_chart/templates/vite-deployment.yaml`
```yaml
volumeMounts:
	- name: app-volume
	  mountPath: /app
volumes:
	- name: app-volume
	  hostPath:
		path: /app/frontend
		type: Directory
```

This makes the local `to_do_app/backend` folder available in the Spring pod and the `to_do_app/frontend` folder available in the Vite pod.