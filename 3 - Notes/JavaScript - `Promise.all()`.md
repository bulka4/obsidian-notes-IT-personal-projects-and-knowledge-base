Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
`Promise.all()` Waits for all promises to fulfill, or rejects as soon as one rejects.
```javascript
const p1 = new Promise(resolve => setTimeout(() => resolve("A"), 1000));
const p2 = new Promise(resolve => setTimeout(() => resolve("B"), 2000));
const p3 = new Promise(resolve => setTimeout(() => resolve("C"), 500));

const result = await Promise.all([p1, p2, p3]);

console.log(result); // ["A", "B", "C"]
```

Behavior
- All promises are started independently (assuming they were created by already-started async operations).    
- The returned promise fulfills when all promises fulfill.    
- The result is an array containing their values.    
- The result order matches the input order, not the completion order.    
- If any promise rejects, `Promise.all()` rejects immediately with that error.