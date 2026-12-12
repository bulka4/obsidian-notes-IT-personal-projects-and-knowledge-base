
# Run two servers - React and Spring separately
For development it is easier to run two HTTP servers:
- One using Vite that serves React frontend
- another using Tomcat that runs Java Spring backend
# Mounting
We mount local files to the deployed pods. More info about it is here - [[To do list app using different languages and frameworks - Infrastructure - Mounting local files to the kubernetes pods]].
# Vite automatic restart when changing files
When we change source files for Vite, it automatically restarts to reflect changes:
- this works when we start the Vite using `npm run dev`
- this is set up in:
	- `vite.config.ts` > the `server` field in the `export default defineConfig`
	- `package.json` > `scripts.dev = "vite"` config
# Spring restart when changing files
We need to manually restart Spring when we change files. To do this, run this command when starting the pod (defined in the `helm_chart/templates/spring-deployment.yaml`):
```yaml
command: ["sh", "-c", "sleep infinity"]
```

Then, connect to the created pod:
```bash
# check name of the created pod
kubectl get pod

# connect to the created pod
kubectl exec -it <pod-name> -- /bin/bash
```

run the app:
```bash
mvn spring-boot:run
```

and every time we change files, stop the app (press ctrl + c) and run it again using `mvn spring-boot:run`.
# Spring logging
To enable additional logging to see more info about what actions Spring performs, to help with debugging, we set up in the Java app, in the `resources/application.properties` file:
```
logging.level.root=INFO
logging.level.org.springframework.security=TRACE
```
