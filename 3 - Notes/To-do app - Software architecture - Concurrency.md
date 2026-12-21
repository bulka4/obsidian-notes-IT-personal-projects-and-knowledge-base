Tags: [[__My_projects]]
#MyProjects 

# Frontend
To practice concurrency, we introduce a fake delay when creating tasks. In the `App.tsx`, the function `addTask()`, we add:
```javascript
await new Promise(resolve => setTimeout(
	resolve,
	title === "a" ? 5000 : 1000
));
```

so when we create a task called `a`, we wait 5 sec, for other tasks we wait 1 sec.
## Adding multiple tasks simultaneously
We can add multiple tasks simultaneously because in the `TaskList.tsx` component, in the event handler `handleAdd` for a button, we use an asynchronous function `onAdd` for adding a task without using `await`:
```javascript
async function handleAdd() {
	// Execute the onAdd function that will add a task to the list
	if (!newTask.trim()) return;

	setError("");

	try {
		onAdd(newTask.trim());
		setNewTask("");
	} catch (error) {
		setError(
			error instanceof Error ? error.message : "Failed to add task"
		);
	}
}
```
## Displaying tasks in the order they were created
We display tasks in the order in which they were requested to create, not in the order in which they were finished creating.

So for example, in a situation when:
- we create a task called "a" and immediately create another task called "b"
- creating the task "b" is finished earlier then the task "a"

we still display at first the task "a" that was requested firstly to create.

It is implemented in the `addTask()` function in the `App.tsx`.
## Duplicated submission of the same task
### Submitting the same task before the previous one got created
If a user tries to create a task with the same title more than once before creation of this task is completed, then this task will still be created only once (subsequent submissions will be ignored).

Once creation of the task is completed, a user can create another task with the same title.