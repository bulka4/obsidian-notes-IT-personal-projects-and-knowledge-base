Tags: [[__Frontend_engineering]] [[_React]]
#Frontend #React 

# Introduction
Lift state up technique is used to share a state between multiple React components.

It moves the state to a common parent component and pass it to child components through props.

Child components can modify the state and other child components and the parent can see the updated state.

For example:
```typeScript
function App() {
    const [count, setCount] = useState(0);

    return (
        <>
            <ComponentA
                count={count}
                setCount={setCount}
            />

            <ComponentB
                count={count}
            />
        </>
    );
}
```

Component A can modify the state:
```typeScript
function ComponentA({ count, setCount }) {
    return (
        <button onClick={() => setCount(count + 1)}>
            Increment
        </button>
    );
}
```

Component B can access the updated state:
```typeScript
function ComponentB({ count }) {
    return <p>Count: {count}</p>;
}
```

Recommended for simple applications

The parent owns the state, while child components receive the state and/or functions for modifying it.