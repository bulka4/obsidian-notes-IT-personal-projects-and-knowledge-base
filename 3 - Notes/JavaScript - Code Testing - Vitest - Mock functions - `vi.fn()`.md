Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
A mock function is a substitute for a real function that allows us to control and observe its behavior during testing.

Vitest provides `vi.fn()` to create mock functions.

A mock function:
- Can be called like a normal function.    
- Records whether it was called.    
- Records how many times it was called.    
- Records what arguments were passed to it.    
- Can be configured to return specific values or simulate asynchronous behavior.    

Example:
```JavaScript
const onAdd = vi.fn();
```

We can pass this function to a React component:
```JavaScript
<TaskList onAdd={onAdd} />
```

When the component calls `onAdd`, Vitest records that invocation.

We can then check its behavior:
```JavaScript
expect(onAdd).toHaveBeenCalled();
expect(onAdd).toHaveBeenCalledTimes(1);
expect(onAdd).toHaveBeenCalledWith("Buy groceries");
```

This is useful when we want to verify that a component calls a particular function correctly, without executing the actual implementation.

For example, we don't need to execute the real `addTask()` function, send an HTTP request or save something in the database. We only need to check whether the component invokes the callback with the correct arguments.
# Useful methods
- `mockResolvedValue` - [[JavaScript - Code Testing - Vitest - `vi.fn().mockResolvedValue()`|link]] 

Other useful methods:
```JavaScript
// Return a specific value
vi.fn().mockReturnValue(123);

// Return a rejected Promise
vi.fn().mockRejectedValue(new Error("Failed"));

// Return a resolved Promise
vi.fn().mockResolvedValue("Success");
```
# Example
```javascript
import { render, screen, fireEvent, waitFor }
    from "@testing-library/react";
import { describe, it, expect, vi } from "vitest";
import TaskList from "./TaskList";

describe("TaskList", () => {
    it("should add a task with trimmed title", async () => {
		// onAdd function will saved created task in the database
        const onAdd = vi.fn().mockResolvedValue(undefined);

        render(
            <TaskList
                tasks={[]}
                onAdd={onAdd}
                onRemove={vi.fn()}
                onStatusChange={vi.fn()}
            />
        );

		// enter a task title into a proper field to create a task
        fireEvent.change(
            screen.getByPlaceholderText("Enter a task..."),
            { target: { value: "  Buy groceries  " } }
        );

		// click on a button to run the `onAdd` function
        fireEvent.click(
            screen.getByText("Add task")
        );

		// wait until the `onAdd` was called
        await waitFor(() => {
            expect(onAdd).toHaveBeenCalledWith("Buy groceries");
        });

    });
});
```