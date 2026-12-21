Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
Vitest is a tool for code testing.
# Related topics
1. [[JavaScript - Code Testing - Vitest - Defining tests and checking results]]
2. [[JavaScript - Code Testing - Vitest - Mock functions - `vi.fn()`]]
3. [[JavaScript - Code Testing - Vitest - `vi.fn().mockResolvedValue()`]]
# Example
```javascript
import { render, screen, fireEvent, waitFor }
    from "@testing-library/react";

import { describe, it, expect, vi } from "vitest";

import TaskList from "./TaskList";

describe("TaskList", () => {

    it("should add a task with trimmed title", async () => {

        const onAdd = vi.fn().mockResolvedValue(undefined);

        render(
            <TaskList
                tasks={[]}
                onAdd={onAdd}
                onRemove={vi.fn()}
                onStatusChange={vi.fn()}
            />
        );

        fireEvent.change(
            screen.getByPlaceholderText("Enter a task..."),
            { target: { value: "  Buy groceries  " } }
        );

        fireEvent.click(
            screen.getByText("Add task")
        );

        await waitFor(() => {
            expect(onAdd).toHaveBeenCalledWith("Buy groceries");
        });

    });
});
```