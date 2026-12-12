Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
`localStorage` is a browser feature that allows JavaScript to store data in the user's browser so that it persists even after the page is refreshed or the browser is closed.

It can store for example a JWT token used for authentication.
# 1. Storing data
You use this code in your application:
```JavaScript
localStorage.setItem("token", response.token);
```

The `setItem()` method stores a value in the browser's local storage.

It accepts two arguments:
- First: the key (the name under which you want to store something).    
- Second: the value you want to store.
# 2. Retrieving data
To retrieve a value, you use `getItem()`:
```JavaScript
const token = localStorage.getItem("token");
```

This retrieves the value associated with the key `"token"`.

There are two possible outcomes:
- If the key exists, you get its value as a string.    
- If the key doesn't exist, you get `null`.