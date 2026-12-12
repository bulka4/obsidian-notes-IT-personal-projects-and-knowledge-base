Tags: [[_TypeScript]] [[__Programming_languages]]
#TypeScript #ProgrammingLanguages 

# Introduction
In TypeScript, `<T>` in:
```TypeScript
async function request<T>(...) {
    // ...
}
```

defines a generic type parameter.

It allows you to write a function that works with different data types while preserving type safety.
# Why use `<T>`**?**
This is useful when a function might return different types of variables. For example, in a function we might make a HTTP request which returns different data:
- Login returns `AuthResponse`.    
- Fetching tasks returns `Task[]`.    
- Fetching a user returns `User`.    

Instead of writing a separate request function for each return type, you can use one generic function:
```TypeScript
async function request<T>(endpoint: string): Promise<T> {
    const response = await fetch(endpoint);
    return response.json();
}
```

Here, `T` represents the type of data the function will return.
# How do you provide the type?
You provide it when calling the function:
```TypeScript
const auth = await request<AuthResponse>("/api/auth/login");

const tasks = await request<Task[]>("/api/tasks");
```

TypeScript substitutes `T` with the supplied type.

Conceptually, the first call becomes:
```TypeScript
async function request<AuthResponse>(...) {
    // Returns Promise<AuthResponse>
}
```

And the second:
```TypeScript
async function request<Task[]>(...) {
    // Returns Promise<Task[]>
}
```
# Multiple possible returned types
We can also provide multiple possible returned types:
```TypeScript
async function request<T>(...): Promise<T | undefined> {
	if (response.status === 204) {
        return undefined;
    }

    return response.json() as Promise<T>;
}
```

This function returns either `Promise<T>` or `Promise<undefined>`.
# Multiple type parameters
We can also have multiple type parameters:
```TypeScript
async function request<T, S>(
    endpoint: string,
    fallback: S
): Promise<T | S> {
    // ...
    return fallback;
}

const result = await request<Task, string>("/api/tasks", "No tasks");
```
