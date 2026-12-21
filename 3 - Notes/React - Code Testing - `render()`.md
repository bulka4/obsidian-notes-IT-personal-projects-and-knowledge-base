Tags: [[__Frontend_engineering]] [[_React]]
#Frontend #React 

# Introduction
`render()` renders a React component into a simulated DOM environment, allowing us to test how the component behaves.

We can then find HTML elements, simulate user interactions and check the results.

Example:
```typescript
render(
    <TaskList
        tasks={[]}
        onAdd={vi.fn()}
        onRemove={vi.fn()}
        onStatusChange={vi.fn()}
    />
);
```

This renders the `TaskList` component with the specified props.

The component is mounted in a test DOM environment, typically provided by `jsdom` or `happy-dom`, rather than in a real browser.

This means we can test React components without starting the entire application or opening a browser.

**Important:** Rendering a component also executes its React logic, including its initial rendering, hooks and effects (subject to the test environment).