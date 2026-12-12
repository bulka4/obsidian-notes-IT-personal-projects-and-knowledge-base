Tags: [[__Frontend_engineering]] [[_React]]
#Frontend #React 

# Introduction
Both `Link` and `navigate()` allow users to move between different URLs (endpoints) in your React application.
# **1.** `Link` – navigation through clicking
```javascript
import { Link } from 'react-router';

function Navigation() {
    return (
        <div>
            <Link to="/login">Login</Link>
            <Link to="/register">Register</Link>
            <Link to="/tasks">Tasks</Link>
        </div>
    );
}
```

React Router renders these as links that users can click.

For example, when a user clicks `Register`:
1. React Router changes the browser URL to `/register`.    
2. React Router detects that the URL has changed.    
3. It matches `/register` against your route definitions.    
4. It renders the component assigned to that route.    

Importantly, it doesn't reload the entire page. It updates the displayed React components.
# **2.** `navigate()` – programmatic navigation
Sometimes you want to change the URL as a consequence of something happening in your application, rather than because the user clicked a link.

For example:
```javascript
import { useNavigate } from 'react-router';

function Login() {
    const navigate = useNavigate();

    async function handleLogin() {
        // Perform login request
        // ...

        // Login successful
        navigate('/tasks');
    }

    return (
        <button onClick={handleLogin}>
            Login
        </button>
    );
}
```

Here:
1. User clicks the Login button.    
2. Your application sends a login request.    
3. If login succeeds, `navigate('/tasks')` executes.    
4. The URL changes to `/tasks`.    
5. React Router renders the component associated with `/tasks`.    

You can call `navigate()` from other event handlers or application logic too.