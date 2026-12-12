Tags: [[_TypeScript]] [[__Programming_languages]]
#TypeScript #ProgrammingLanguages 

# Introduction
`RequestInit` **is a TypeScript interface** (a type definition) that describes the configuration object accepted by the browser's native `fetch()` method.

In other words:
1. `RequestInit` defines which properties you can provide.
2. `fetch()` accepts an object following that definition as its second argument.
3. All properties are optional.

For example:
```typescript
const options: RequestInit = {
    method: "POST",
    headers: {
        "Content-Type": "application/json"
    },
    body: JSON.stringify({ title: "My task" })
};

const response = await fetch(
    "http://localhost:8080/api/tasks",
    options
);
```
# Where does `RequestInit` come from?
It's defined in TypeScript's DOM type definitions (`lib.dom.d.ts`), which describe browser APIs.

It's important to understand that `RequestInit` is only a TypeScript type. It doesn't create an object, execute anything, or exist at runtime. It helps TypeScript check that you're providing valid configuration properties to `fetch()`.

Also, other HTTP libraries, such as Axios, have their own configuration types. `RequestInit` is specifically associated with the Fetch API.
# Duplicated arguments for the `fetch` method
In JavaScript, when an object contains the same property more than once, the last value wins ([[JavaScript - Objects - Duplicated properties (overwriting)|link]]).

When calling the `fetch` method, we can provide:
- The `options` object which may or may not contain the `headers` property
- The `headers` property that will overwrite the existing `options.headers` property
```typescript
const response = await fetch(`${API_URL}${endpoint}`, {
	...options,
	headers
});
```

So, for example, when we create an object with a duplicated `headers` property like this:
```typescript
const options = new RequestInit({
    method: "POST",
    headers: {
        "X-Custom": "value"
    },
    body: "some data"
});

const headers = {
    "Content-Type": "application/json"
};

const config = {
    ...options,
    headers
};
```

The resulting `config` is:
```json
{
    method: "POST",
    headers: {
        "Content-Type": "application/json"
    },
    body: "some data"
}
```


