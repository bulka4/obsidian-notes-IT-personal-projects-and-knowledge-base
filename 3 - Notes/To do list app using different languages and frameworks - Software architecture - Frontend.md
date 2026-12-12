Tags: [[__My_projects]]
#MyProjects 

# Introduction
We have two frontend apps: 
- The `frontend_no_backend` folder - doesn't require our Java Spring backend to run. We can run it with Vite like described here - [[To do list app using different languages and frameworks - Infrastructure setup guide - Vite setup for a local React development|link]] 
- The `frontend` folder - also runs with Vite but interacts with Java Spring backend. We can run it on the kind (a local kubernetes cluster) like described here - [[To do list app using different languages and frameworks - Infrastructure setup guide - Java backend on kind|link]] 
# Concurrency
[[To do list app using different languages and frameworks - Software architecture - Concurrency]]
# Error handling
Error handling mechanisms are defined in 3 components:
- App
- TaskList
- Login

How errors are handled:
- When an error appears in the `handleLogin` function, it is handled in the Login component (a proper message is displayed)
- When an error appears in the `addTask` function, it is handled in the `App` and `TaskList` components (both components displays a message about it. The message in the `App` component provides more details)
# Components
- `App`
- `TaskList`
- `TaskItem`
- `Login`
# States
- In the App component:
	- `IsLoggedIn` - indicating whether or not the user is logged in
	- `tasks` - list of tasks
- In the `TaskList` component:
	- `newTask` - name of a new task to add to the list
# Authentication
Authentication is using JWT token. It is stored by frontend in a browser's local memory (using JavaScript `localStorage` module).
# Debugging
[[To do list app using different languages and frameworks - Debugging]]