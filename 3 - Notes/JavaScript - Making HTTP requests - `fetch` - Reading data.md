Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
To get data from the `response`, we also need to use `await`:
```javascript
const response = await fetch(url);

const message = await response.text();
const data = await response.json();
```

`response.json()` returns a stream ([[Programming languages - Streams|link]]), so we can read it only once or we need to use `clone()` to read it twice:
```javascript
const response = await fetch(url);

const data1 = await response.clone().json();
const data2 = await response.json();
```