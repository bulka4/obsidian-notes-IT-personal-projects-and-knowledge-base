Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
Testing Library is a collection of tools for testing user interfaces by interacting with their DOM (HTML) elements (e.g. input fields, buttons, etc.) in a way that resembles how users interact with an application.

Its main capabilities include:
- Finding HTML elements (`screen`).    
- Simulating user interactions (`userEvent`, `fireEvent`).    
- Waiting for elements or conditions (`waitFor`).    
- Checking whether elements appear, disappear or contain specific content.
# Requirements
Before we use the Testing Library to interact with HTML (DOM) elements, we need a DOM environment with existing DOM elements.

For example, when using React, we can use the `render()` method ([[React - Code Testing - `render()`|link]]) to prepare it.

More information about it can be found here - [[JavaScript - Code Testing - Testing Library - Preparing a DOM environment|link]].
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
# Related topics
1. [[JavaScript - Code Testing - Finding HTML elements - `screen`]]
2. [[JavaScript - Code Testing - Simulating user interactions - `fireEvent`]]
3. [[JavaScript - Code Testing - Simulating user interactions - `userEvent`]]