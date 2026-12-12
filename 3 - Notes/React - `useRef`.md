Tags: [[__Frontend_engineering]] [[_React]]
#Frontend #React 

# Introduction
`useRef` creates an object that React preserves between renders (its value doesn't change). Its main property is `.current`, which you can read or modify without triggering a re-render.

The `useRef(x)` creates conceptually something like an object like this:
```javascript
{
	current: x
}
```

where `x` is a variable that can be of different types - `int`, `Map`, `object`, etc.

