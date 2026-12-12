Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# `Promise`
A Promise is an object representing the result of an operation that may not have finished yet. We can obtain that Promise immediately, without waiting for the operation to complete.
# `async`
We need to create an asynchronous function ([[Software Engineering - Async programming models|link]]), if we want to use `await` inside of it. Returned value is automatically wrapped in a `Promise`. For example:
```JavaScript
async function getTasks(): Promise<Task[]> {
	// tasks is of the Task[] type
    const tasks: Task[] = await fetchTasks(); 
    
    // returned value is automatically wrapped in a promise and it is
    // of the Promise<Task[]> type 
	return tasks; 
}
```

When a function returns a `Promise`, we don't need to mark it as `async`.
# Getting value of a promise
To get and use a value of a promise, we need to use either `await` or `.then()`.
## `await`
When using `await`, we wait for an async function to finish and get its returned value, not a promise. For example:
```JavaScript
async function main(): {
	const tasks = await getTasks();
	console.log(tasks)
}
```

The `tasks` variable will be of the `Task[]` type, not `Promise<Task[]>`, and the rest of the code will wait for the `getTasks()` to finish, so the `console.log` command will run after the `getTasks()` finishes.

So using `await` blocks execution of all the further code inside the function where we use `await` (but other functions and event handlers can run in the meantime). If we want to block only a part of a function and let the rest of the code run, we can use the `.then()` method.
## `.then()`
Using `.then()` method, we define what to do when an async function finishes and we don't block all the further code like in case of `await`. Only a specific part of code will wait for the completion of the async function.

For example:
```JavaScript
async function main(): {
	const task = createTask(title)
		.then(task => console.log(task))
		.catch(error => console.log(error));
		
	console.log("completed")
}
```

When running this code, we will see the log `completed` immediately, before the `createTask()` finishes. Only the code defined in the `.then()` will wait for the `createTask()` to complete.

In this code:
- The `task` variable that is returned by the `.then()` method (i.e. `const task = createTask(title).then()`) is a promise
- The `task` variable inside of the `.then()` (i.e. `.then(task => ...)`) method is a value of that promise
## Get an output value of multiple async functions running at the same time
In order to run multiple async functions concurrently (at the same time), wait for them to finish and get their results, we can use `Promise.all`.

If functions `func1` and `func2` are asynchronous, then:
```JavaScript
const [result1, result2] = await Promise.all([
    func1(),
    func2()
]);
```
# Running multiple async functions concurrently (at the same time)
To run multiple async functions concurrently, we can:

1. Use `Promise.all`
Use `Promise.all` like explained earlier. It waits for multiple async functions to finish (which run concurrently) and get their results.

2. Run them without `await`
We can run multiple async functions without using `await`. Then, they will be all started one by one, without waiting for them to finish. While they run, we can execute some other code and later get the results of those functions, for example:
```JavaScript
async function example() {
    // Start both operations without waiting
    const tasksPromise = getTasks();
    const usersPromise = getUsers();

    // Do other things while requests are running
    console.log("Requests started!");

    // Wait for both and retrieve their results
    const [tasks, users] = await Promise.all([
        tasksPromise,
        usersPromise
    ]);

    console.log(tasks);
    console.log(users);
}
```
# Handling errors
If we run an async function without using `await`, for example `getTasks()`:
```javascript
async function example() {
    try {
	    // run async function `getTasks` without waiting
	    const tasksPromise = getTasks();
	} catch {...}
	
	console.log("completed");
}
```

and this async function `getTasks()` throw an error, it will not be caught and handled here.

In order to catch such an error and at the same time don't block execution of the rest of the code from the `example()` function (i.e. printing "completed"), we need to use `.then()` and `.catch()`:
```javascript
async function example() {
    const tasksPromise = getTasks()
	    .then(() => ...)
        .catch(error => console.log(error));
        
    console.log("completed");
}
```

With this code, right after starting the `getTasks()` function we start printing "completed" and at the same time, when `getTasks()` throws an error, it will be handled.
# Building an asynchronous function from scratch
To create an asynchronous function, we need to construct a promise and use some mechanism that allows execution to continue independently of the current operation, for example:
- `setTimeout()` – schedule execution for later.    
- Web Workers – execute JavaScript on another thread.    
- Browser APIs – perform operations such as network requests.    
- Node.js APIs – perform filesystem and other asynchronous operations.

Example asynchronous function using `setTimeout()`:
```JavaScript
function myAsyncFunction(): Promise<string> {
    return new Promise((resolve) => {
        setTimeout(() => {
            const result = "Hello";
            resolve(result);
        }, 2000);
    });
}
```

This function returns a promise immediately but `setTimeout()` schedules the code to run after 2 seconds, so:
- If we use `myAsyncFunction()`, we get a promise immediately
- If we use `await myAsyncFunction()`, we get the result after 2 seconds