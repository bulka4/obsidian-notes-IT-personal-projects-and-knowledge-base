Tags: [[_TypeScript]] [[__Programming_languages]]
#TypeScript #ProgrammingLanguages 

# Introduction
When a variable has a `null` or `undefined` as possible values, we can use the non-null assertion operator `!` to tell TypeScript that this variable is non-null.

For example, when we have a variable like this:
```TypeScript
let token: string | undefined;

const authToken = token!;
```

This tells TypeScript that `authToken` is non-null.

So for example, when we use it as an argument for a function like that:
```TypeScript
function sendRequest(token: string) {
    // ...
}

sendRequest(authToken);
```

normally, if `authToken` is of type `string | undefined`, that would give a compilation error because this type is different than the type declared in the function - `token: string`. This function doesn't allow null values.

But since `authToken = token!`, we tell TypeScript this way that this value can't be null, it can be only a string, so it can be passed to this function and there will be no compilation error.