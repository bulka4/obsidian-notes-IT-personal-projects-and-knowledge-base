Tags: [[_TypeScript]] [[__Programming_languages]]
#TypeScript #ProgrammingLanguages 

# Introduction
`any` tells TypeScript to disable type checking for that variable:
```TypeScript
let value: any = "Hello";

value.toUpperCase(); // OK
value = 123;         // OK
value.toUpperCase(); // no compilation error but runtime error
```

