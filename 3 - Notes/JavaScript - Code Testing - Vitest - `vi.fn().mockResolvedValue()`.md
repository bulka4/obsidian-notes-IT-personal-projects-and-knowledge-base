Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
`mockResolvedValue()` is a method of `vi.fn()` ([[JavaScript - Code Testing - Vitest - Mock functions - `vi.fn()`|link]]) that configures a mock function to return a Promise that resolves to a specified value.

Example:
```JavaScript
const onAdd = vi.fn().mockResolvedValue(undefined);
```

This is equivalent to:
```JavaScript
const onAdd = vi.fn(() => Promise.resolve(undefined));
```
# Why is this useful?
When testing asynchronous functions, we often want to simulate their behavior without actually performing asynchronous operations.

For example, our real `onAdd` function might send an HTTP request to the backend and return a Promise.

Instead of making an actual HTTP request, we configure the mock to return a resolved Promise.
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