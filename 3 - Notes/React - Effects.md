Tags: [[__Frontend_engineering]] [[_React]]
#Frontend #React 

# Introduction
Effect function is defined in a component function like this:
```typescript
function component(){
	useEffect(() => {
		...
		return () => {}
	}, [variable1, variable2, ...])
}
```
# When effect function is executed and dependency array (variables)
The `[variable1, variable2, ...]` array is a dependency array with dependency variables.

Effect is executed:
- After the component renders for the first time.
- Again whenever any variable from the dependency array changes.

Usually, variables in a dependency array are state variables ([[React - The `useState` hook|link]]) or other variables that depends on them, so their value can change during using the frontend.
# Cleanup function
The returned function `return () => {}` is a cleanup function. 

React executes this cleanup function:
- Before running the effect again because a variable rom a dependency array changed.
- When the component is unmounted (removed from the UI).

It does not execute the cleanup function immediately when `return` is reached. It saves the function and calls it later when cleanup is needed.
## Variables access
The cleanup function can access and modify variables defined in the effect's scope, for example here the cleanup function can access the `cancelled` variable:
```typescript
useEffect(() => {
    let cancelled = false;

    function doSomething() {
        console.log(cancelled); // OK
    }

    return () => {
        cancelled = true; // OK
        const x = 10;
    };
}, []);
```
# Asynchronous operations
If we use an asynchronous function in an effect, it can happen that:
- Effect runs, reaches an asynchronous operation and waits for its completion
- In the meantime, a dependency variable changes and the next run of the effect function starts (since the first run still waits for an async operation to finish)
- The second effect run finishes
- The first effect run continues when its async operation has been finished

So the first run of the effect can finish after the second run because of waiting for an async operation to finish and it can override effects of the second run.

That's why it is good to implement a logic where we cancel an effect run if the next run has already started. We can use for that the cleanup function and for example a logic with a `cancelled` variable like below:
```typescript
useEffect(() => {
	let cancelled = false;

	// api.getTasks is an async operation
	const result = await api.getTasks(token!); 
	
	if (!cancelled) {
		setTasks(result);
	}

	return () => {
		cancelled = true;
	};
}, [token]);
```

In this example:
- `api.getTasks` is an async operation. When TypeScript waits for its completion, the effect can run again if the dependency variable `token` has changed
- Before the effect runs again, TypeScript runs the cleanup function which sets up `cancelled = true`
- The second run finishes. It ran the `setTasks(result)` function because this run created a new its own variable `cancelled = false`, so the condition `if (!cancelled)` is satisfied.
- the first run is resumed, starting from the next operation after `const result = await api.getTasks(token!);`
- Since the cleanup function already ran, it set `cancelled = true` for the `cancelled` variable from the first run, so now the condition `if (!cancelled)` is not satisfied in this run, so the code will not run and not override effects of the first run.

So each effect run creates its own variables and the cleanup function can access and modify variables that belong to the previous run.
# Multiple effects
We can define multiple effects in a component like this:
```typescript
function App() {
    useEffect(() => {
        console.log("Effect 1");
    }, []);

    useEffect(() => {
        console.log("Effect 2");
    }, []);

    useEffect(() => {
        console.log("Effect 3");
    }, []);

    return <div>Hello</div>;
}
```

Each effect is independent.