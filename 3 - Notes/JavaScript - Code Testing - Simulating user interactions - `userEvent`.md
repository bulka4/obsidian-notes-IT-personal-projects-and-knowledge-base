Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
`userEvent` is another Testing Library utility for simulating user interactions with HTML elements. We need to find a HTML element first, using for example `screen` ([[JavaScript - Code Testing - Finding HTML elements - `screen`|link]]).

Unlike `fireEvent`, which directly dispatches an event, `userEvent` simulates more realistic user behavior.

For example:
```JavaScript
const user = userEvent.setup();

await user.type(
    screen.getByPlaceholderText("Enter a task..."),
    "Buy groceries"
);

await user.click(
    screen.getByText("Add task")
);
```

Typing with `userEvent.type()` simulates individual keyboard interactions rather than simply changing the input value.

**General recommendation:** Prefer `userEvent` for testing interactions that represent actual user behavior. Use `fireEvent` when you specifically need to dispatch an individual event.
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