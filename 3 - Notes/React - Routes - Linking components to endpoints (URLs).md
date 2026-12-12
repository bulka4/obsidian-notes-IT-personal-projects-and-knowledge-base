Tags: [[__Frontend_engineering]] [[_React]]
#Frontend #React 

# Introduction
In React, we can link different components to URLs, so a given component will be displayed when accessing a given endpoint (URL).
# How to set this up
To do this, we need to:
## 1. Install React Router
```bash
npm install react-router
```
## 2. Configure the router in `main.tsx`
Wrap your `App` component in `BrowserRouter`:
```javascript
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { BrowserRouter } from 'react-router'
import './index.css'
import App from './App.tsx'

createRoot(document.getElementById('root')!).render(
    <StrictMode>
        <BrowserRouter>
            <App />
        </BrowserRouter>
    </StrictMode>,
)
```
## 3. Define routes in `App.tsx`
Import `Routes` and `Route`:
```javascript
import { Routes, Route } from 'react-router';
```

Then define which component should be displayed for each URL:
```javascript
function App() {

    return (
        <Routes>
            <Route path="/login" element={<Login />} />
            <Route path="/register" element={<Register />} />
            <Route path="/tasks" element={<TaskList />} />
        </Routes>
    );
}
```

Now:

|URL|Component|
|---|---|
|`localhost:5173/login`|Login|
|`localhost:5173/register`|Register|
|`localhost:5173/tasks`|TaskList|
|`localhost:5173/anything-else`|Nothing (unless you define a fallback)|
# Navigating between endpoints
To allow users to go to a different endpoint, we can use links and navigate - [[React - Routes - Navigating between endpoints]]