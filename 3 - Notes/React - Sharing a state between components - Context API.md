Tags: [[__Frontend_engineering]] [[_React]]
#Frontend #React 

# Introduction
If many components need access to the same state, you can use React Context.

This allows components to access and modify shared state without passing props through every intermediate component (called _prop drilling_).

For example:
```typescript
const CountContext = createContext(null);

function App() {
    const [count, setCount] = useState(0);

    return (
        <CountContext.Provider value={{ count, setCount }}>
            <ComponentA />
            <ComponentB />
        </CountContext.Provider>
    );
}
```

Any descendant component can access the state:
```typescript
function ComponentA() {
    const { count, setCount } = useContext(CountContext);

    return (
        <button onClick={() => setCount(count + 1)}>
            Increment
        </button>
    );
}
```