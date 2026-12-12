Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
To make a HTTP request, we can use `fetch`:
```javascript
const response = await fetch(`${API_URL}${endpoint}`, {
	...options,
	headers
});
```

It is asynchronous, so we need to use `await`.

This syntax:
```javascript
{
	...options,
	headers
}
```

is convenient to include all the properties of the `options` object and add the `headers` property which will overwrite the `options.headers` property if it exists ([[JavaScript - Objects - Duplicated properties (overwriting)|link]]).

To get data from the `response`, we also need to use `await`:
```javascript
const message = await response.text();
const data = await response.json();
```

We can check its status, to check whether the request was successful:
```javascript
// Check whether the HTTP request was successful
if (!response.ok) {
	const message = await response.text();
	throw new Error(message || `HTTP error: ${response.status}`);
}
```
