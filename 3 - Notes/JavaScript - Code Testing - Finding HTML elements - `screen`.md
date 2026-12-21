Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
`screen` provides methods for finding elements in the DOM currently rendered by the test.

It allows us to locate elements before interacting with them or checking their properties, using for example `fireEvent` ([[JavaScript - Code Testing - Simulating user interactions - `fireEvent`|link]]).

Some useful methods:

|Method|Purpose|
|---|---|
|`getByText()`|Finds an element containing specific text.|
|`getByPlaceholderText()`|Finds an input using its placeholder.|
|`getByRole()`|Finds an element by its accessibility role.|
|`getByLabelText()`|Finds an element using its associated label.|
|`queryByText()`|Similar to `getByText()`, but returns `null` if nothing is found.|
|`findByText()`|Asynchronously waits for an element to appear.|

Example:
```JavaScript
screen.getByText("Add task");
```

Finds an element containing the text `"Add task"`.
```JavaScript
screen.getByPlaceholderText("Enter a task...");
```

Finds an input field with the specified placeholder.

**Difference between** `getBy`**,** `queryBy` **and** `findBy`**:**
- `getBy` – searches immediately and throws an error if the element isn't found.    
- `queryBy` – searches immediately and returns `null` if the element isn't found.    
- `findBy` – returns a Promise and waits for the element to appear.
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