Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
`waitFor()` is a utility that repeatedly executes a callback (a function) until its assertions pass or a timeout is reached. 

For example, here we have `waitFor` used with the `() => {expect(onAdd)...}` callback:
```javascript
await waitFor(() => {
    expect(onAdd).toHaveBeenCalledWith("Buy groceries");
});
```

It is useful when the result of an operation isn't immediately available.

For example, a React component might execute asynchronous operations before calling a callback:
```javascript
const handleAdd = async () => {
    await someOperation();

    await onAdd(title.trim());
};
```

If we immediately check whether `onAdd` was called, the assertion might execute before the asynchronous operation `someOperation` finishes.

Instead, we can use:
```javascript
await waitFor(() => {
    expect(onAdd).toHaveBeenCalledWith("Buy groceries");
});
```

The process looks like this:
1. Execute the callback.    
2. If the assertion passes, finish successfully.    
3. If the assertion throws an error, wait briefly and execute it again.    
4. Continue until the assertion passes or the timeout is reached.    

If we don't use `waitFor`, the test might fail because what happens is:
1. `fireEvent.click()` triggers the click handler.
2. `handleAdd()` starts executing.
3. `someOperation()` starts, and `handleAdd()` pauses at `await`.
4. `fireEvent.click()` returns control to the test. It doesn't wait for `handleAdd()` to finish.
5. The test executes `expect()`.
6. `someOperation()` might not have finished yet, so `onAdd` hasn't been called.

By default, Testing Library uses a timeout of 1000 ms and an interval of 50 ms, although it can be configured.

**Important:** `waitFor()` doesn't wait for a particular Promise or operation to finish. It waits for a condition to become true.

For example, it doesn't know when `someOperation()` finishes. It simply keeps checking whether `onAdd` has been called.

Also, the callback should contain assertions or other checks, not actions that should happen only once. Otherwise, those actions might be repeated.
# Example
```javascript
import { render, screen, fireEvent, waitFor }
    from "@testing-library/react";
import { describe, it, expect, vi } from "vitest";
import TaskList from "./TaskList";

describe("TaskList", () => {
    it("should add a task with trimmed title", async () => {
		// onAdd function will save created task in the database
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
