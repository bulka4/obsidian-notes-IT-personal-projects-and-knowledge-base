Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
An out-of-order change in UI ([[Software Engineering - Concurrency - Race conditions - Out-of-order operations|link]]) can appear for example in an app where we create a to-do list with tasks. It is for example a situation where:
1. User changes task status to `in progress`. Request A is sent.
2. User quickly changes it to `done`. Request B is sent.
3. Request B finishes first and saves done.
4. Request A finishes later and saves `in progress`.

To prevent, we can for example use code like this:
```javascript
async function addTask(title: string) {
	...
	const requestId = requestCounter.current++;
	
	const task = await api.createTask(title, token);
	
	completedTasks.current.set(requestId, task);
	
	while (completedTasks.current.has(nextToDisplay.current)) {
		const nextTask = completedTasks.current.get(nextToDisplay.current)!;
	
		setTasks(prev => [...prev, nextTask]);
	
		completedTasks.current.delete(nextToDisplay.current);
		nextToDisplay.current++;
	}
	...
}
```

here's how it works:
- `requestId` - ID of a request / task. Indicates the order in which tasks were created - the first task has ID = 0, subsequent tasks have higher IDs
- `completedTasks` - indicates which tasks are prepared, ready to display
- `nextToDisplay` - indicates the ID of the task that we should display now