Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
`expect()` is provided by Vitest and is used to check whether actual results match expected results.

An assertion is a statement that verifies a particular condition. If the condition isn't satisfied, the test fails.

Example:
```JavaScript
expect(onAdd).not.toHaveBeenCalled();
```

Checks that the `onAdd` function hasn't been called.

Some other useful assertions:
```JavaScript
// Function was called
expect(onAdd).toHaveBeenCalled();

// Function was called exactly twice
expect(onAdd).toHaveBeenCalledTimes(2);

// Function was called with a specific argument
expect(onAdd).toHaveBeenCalledWith("Buy groceries");

// Value equals another value
expect(result).toBe(10);

// Objects or arrays have the same structure and values
expect(result).toEqual({ id: 1, title: "Task" });
```

We can also use `.not` to reverse an expectation:
```JavaScript
expect(onAdd).not.toHaveBeenCalled();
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