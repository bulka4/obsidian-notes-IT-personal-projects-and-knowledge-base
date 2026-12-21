Tags: [[__My_projects]]
#MyProjects 

# Frontend
## Logging
- In the `.env` file we can setup the `VITE_LOG_LEVEL` variable to enable logging in the browser's console
	- Logging will be done using a custom function from the `logger.ts` script 
	- Possible values for `VITE_LOG_LEVEL`: "TRACE" | "DEBUG" | "INFO" | "WARN" | "ERROR" | "OFF"
# Backend
## Logging
- Set up additional logging in `application.properties`: 
	- Enable additional logs for Spring Security tools - `logging.level.org.springframework.security=TRACE`
	- Enable custom logging (show messages from `slf4j.Logger`) - `logging.level.com.example.app=TRACE`