Tags: [[_TypeScript]] [[__Programming_languages]]
#TypeScript #ProgrammingLanguages 

# Introduction
In TypeScript, `as` is called a type assertion. It tells the TypeScript compiler to treat an expression as a particular type:
```typescript
const value = someValue as string;
```
This tells TypeScript: "Treat `someValue` as a string."
# Use cases
## Unknown type
When a variable has an unknown type, we can't perform some operations on it. For example, we can't do something like this:
```typescript
let value: unknown = "Hello";

console.log(value.toUpperCase()); // gives a runtime error
```

because the type of the `value` is unknown and `toUpperCase` requires a string. This will give a runtime error.

We need to let TypeScript know that this is a string:
```typescript
let value: unknown = "Hello";

const text = value as string;

console.log(text.toUpperCase()); // works
```

This is also the case when we have a variable returned by a function that can return multiple different types, for example:
```typescript
function f(): string | null {
	...
}

const result = f() // can be either string or null
console.log(result.toUpperCase()); // gives a runtime error
```
# It doesn't convert the value
Using `as` doesn't convert the value, for example:
```typescript
const value: unknown = 123;
const text = value as string;
```
TypeScript treats `text` as a string, but the actual JavaScript value is still the number `123`.