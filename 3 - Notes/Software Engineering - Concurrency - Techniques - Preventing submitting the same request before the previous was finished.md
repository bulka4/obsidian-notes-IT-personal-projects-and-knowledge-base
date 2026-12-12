Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
There might be a situation where:
- user make a request from UI (e.g. clicks on a button)
- before the request is finished, user makes the same request again

For example, in an app for creating a to-do list with tasks, user might create a task with the same title twice.

To prevent this, we can create a function for creating tasks like this:
```javascript
const pendingTitles = useRef(new Set<string>());
    
async function addTask(title: string) {
	// Check if the user was already submitting a task with the same title
	if (pendingTitles.current.has(title)) {
		return;
	}
	
	// Add the title of the task that is currently being created to the list of tasks for which we are waiting
	// to be created
	pendingTitles.current.add(title);
	
	try {
		const task = await api.createTask(title, token);
		// do something with the `task` to update UI
	} finally {
		pendingTitles.current.delete(title);
	}
}
```
