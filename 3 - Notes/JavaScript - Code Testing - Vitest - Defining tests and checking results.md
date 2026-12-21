Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
In Vitest, to organize and defining tests, we use:
- `describe()` groups related tests together. It is useful for organizing tests around a particular component, function, class or feature.    
- `it()` defines an individual test case. It describes a particular behavior that should be tested.

Example:
```JavaScript
describe("TaskList", () => {
    it("should add a task", () => {
        // Test implementation
    });

    it("should remove a task", () => {
        // Test implementation
    });

    it("should change task status", () => {
        // Test implementation
    });
});
```

In this example:
- `describe("TaskList", ...)` groups tests related to the `TaskList` component.
- Each `it()` defines a separate test.

`it()` is an alias of `test()`, so you can use either.
# Checking results
Run:
```shell
npx vitest
```

Vitest executes your tests and reports the results:
```
✓ TaskList > should not add an empty task
✓ TaskList > should add a task with trimmed title

Test Files  1 passed (1)
Tests       2 passed (2)
```

If an assertion fails, for example:
```javascript
expect(onAdd).toHaveBeenCalled();
```

but `onAdd` wasn't called, Vitest reports a failure and explains the expected and actual behavior.

You can also use:
```shell
npx vitest run
```

to run tests once and exit, rather than staying in watch mode.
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