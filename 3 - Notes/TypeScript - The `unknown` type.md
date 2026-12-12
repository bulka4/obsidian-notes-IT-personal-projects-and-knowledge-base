Tags: [[_TypeScript]] [[__Programming_languages]]
#TypeScript #ProgrammingLanguages 

# Introduction
`unknown` is a TypeScript type meaning the variable can contain a value of any type, but TypeScript doesn't know which type it is.

For example:
```TypeScript
let value: unknown;

value = "Hello"; // OK
value = 123;     // OK
value = true;    // OK
```

We can't use this value without establishing its type:
```TypeScript
let value: unknown = "Hello";

value.toUpperCase(); // Error
```

We need to check its type first:
```TypeScript
if (typeof value === "string") {
    value.toUpperCase(); // OK
}
```

or use type assertation ([[TypeScript - Type assertation (`as`)|link]]):
```TypeScript
let value: unknown = "Hello";
const text = value as string;
text.toUpperCase(); // OK
```
