Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
`Promise.race()` Returns the result of the first promise that settles, whether it fulfills or rejects.
```javascript
const p1 = new Promise(resolve => setTimeout(() => resolve("A"), 1000));
const p2 = new Promise(resolve => setTimeout(() => resolve("B"), 2000));
const p3 = new Promise((resolve, reject) =>
    setTimeout(() => reject("Error!"), 500)
);

const result = await Promise.race([p1, p2, p3]);

console.log(result); // Throws/rejects with "Error!"
```

Here, `p3` finishes first, but it rejects. Therefore, the combined promise rejects.

If `p3` instead fulfilled with `"C"`, the result would be `"C"`.

Behavior
- Returns as soon as the first promise settles.    
- If the first one fulfills, the returned promise fulfills with its value.    
- If the first one rejects, the returned promise rejects with its error.    
- The remaining operations continue running; they are not automatically canceled.
# When is it useful?
For example, implementing a timeout for an asynchronous operation:
```javascript
const operation = fetch("/api/data");

const timeout = new Promise((resolve, reject) => {
    setTimeout(() => reject(new Error("Timeout")), 5000);
});

const result = await Promise.race([operation, timeout]);
```

If the API request takes longer than 5 seconds, the combined promise rejects with a timeout error.

Note that this doesn't actually cancel the `fetch` request. It only stops waiting for its result through `Promise.race()`.