Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
`Promise.allSettled()` Waits until every promise finishes, regardless of whether it fulfills or rejects.
```javascript
const p1 = Promise.resolve("A");
const p2 = Promise.reject("Error!");
const p3 = Promise.resolve("C");

const result = await Promise.allSettled([p1, p2, p3]);

console.log(result);
```

Result:
```json
[
    { status: "fulfilled", value: "A" },
    { status: "rejected", reason: "Error!" },
    { status: "fulfilled", value: "C" }
]
```

Behavior
- Waits for every promise to settle.    
- Never rejects because an input promise rejected.    
- Returns an array of result objects.    
- Preserves input order.    

A promise is said to be settled when it either fulfills or rejects.
# When is it useful?
Imagine sending 100 independent API requests and wanting to know which succeeded and which failed.
```javascript
const results = await Promise.allSettled(
    urls.map(url => fetch(url))
);

const successful = results.filter(r => r.status === "fulfilled");
const failed = results.filter(r => r.status === "rejected");

console.log("Success:", successful.length);
console.log("Failed:", failed.length);
```

This allows you to process successful and failed operations separately.