can you change this app to use different endpoints - `/login`, `/register`, `/home`?

`main.tsx`:
```
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.tsx'

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>,
)

```

`App.tsx`:
```

import { useEffect, useState } from "react";
import type { Task, TaskStatus } from "./types";

import Login from "./components/Login";
import TaskList from "./components/TaskList";
import Register from "./components/Register";

import * as api from "./api";
import { ApiError } from "./api";

function App() {
    const [token, setToken] = useState<string | null>(
        () => localStorage.getItem("token")
    );

    const [tasks, setTasks] = useState<Task[]>([]);
    const [loading, setLoading] = useState(false);
    const [error, setError] = useState("");
    const [authMode, setAuthMode] = useState<"login" | "register">("login");

    // Centralized API error handling
    function handleApiError(error: unknown) {
        if (error instanceof ApiError) {

            // Invalid or expired JWT
            if (error.status === 401) {
                localStorage.removeItem("token");
                setToken(null);
                setTasks([]);
                setError("");
            }

            // Authenticated, but insufficient permissions
            else if (error.status === 403) {
                setError(
                    `You don't have permission to perform this action. ${error.message}`
                );
            }

            // Server-side errors
            else if (error.status && error.status >= 500) {
                setError(`Server error. Please try again later. ${error.message}`);
            }

            // Network errors and request timeouts
            else if (error.status === undefined) {
                if (error.code === "ABORT_ERR") {
                    setError("");
                } else {
                    setError(error.message);
                }
            }

            // Other HTTP errors (400, 404, 422, etc.)
            else {
                setError(error.message);
            }

        } else {
            setError(
                error instanceof Error
                    ? error.message
                    : "An unexpected error occurred."
            );
        }
    }

    // Load tasks whenever the token changes
    useEffect(() => {
        // We use here an async operation `api.getTasks` so there can be a situation where:
        //     - Effect runs, reaches an asynchronous operation and waits for its completion
        //     - In the meantime, a dependency variable changes and the next run of the effect function starts (since the first run 
        //       still waits for an async operation to finish)
        //     - The second effect run finishes
        //     - The first effect run continues when its async operation has been finished

        // To prevent this, we use the `cancelled` variable:
        //     - When we wait for `api.getTasks` to finish, before the effect runs again, TypeScript runs the cleanup function which sets up 
        //       `cancelled = true`
        //     - The second run of the effect, runs the `setTasks(result)` function because this effect run created a new its own variable 
        //         `cancelled = false`, so the condition `if (!cancelled)` is satisfied.
        //     - the first effect run is resumed, starting from the next operation after `const result = await api.getTasks(token!);`
        //     - Since the cleanup function already ran, it set `cancelled = true` for the `cancelled` variable from the first run, 
        //         so now the condition `if (!cancelled)` is not satisfied in this run, so the code will not run and not override 
        //         effects of the first run.

        if (!token) {
            setTasks([]);
            setLoading(false);
            return;
        }

        let cancelled = false;

        async function loadTasks() {
            setLoading(true);
            setError("");

            try {
                const result = await api.getTasks(token!);

                if (!cancelled) {
                    setTasks(result ?? []);
                }

            } catch (error) {
                if (!cancelled) {
                    handleApiError(error);
                }

            } finally {
                if (!cancelled) {
                    setLoading(false);
                }
            }
        }

        loadTasks();

        return () => {
            cancelled = true;
        };

    }, [token]);

    // Login
    async function handleLogin(email: string, password: string) {
        // Errors from this function will be handled in the Login component
        setError("");

        const response = await api.login(email, password);

        if (!response) {
            throw new Error("Login failed: no response received");
        }

        localStorage.setItem("token", response.token);
        setToken(response.token);
    }

    // Register
    async function handleRegister(email: string, password: string) {
        setError("");

        const response = await api.register(email, password);

        if (!response) {
            throw new Error("Registration failed: no response received");
        }

        localStorage.setItem("token", response.token);
        setToken(response.token);
    }

    // Logout
    function handleLogout() {
        localStorage.removeItem("token");
        setToken(null);
        setTasks([]);
        setError("");
    }

    // Add task
    async function addTask(title: string) {
        if (!token) return;

        setError("");

        try {
            const task = await api.createTask(title, token);

            if (!task) return;

            setTasks((previousTasks) => [...previousTasks, task]);

        } catch (error) {
            // Display an error in the App component. Additionally, throw an error because the Task
            // component that uses this function will additionally handle this error.
            handleApiError(error);
            throw error;
        }
    }

    // Remove task
    async function removeTask(id: number) {
        if (!token) return;

        setError("");

        try {
            await api.deleteTask(id, token);

            setTasks((previousTasks) =>
                previousTasks.filter((task) => task.id !== id)
            );

        } catch (error) {
            // Display an error in the App component. Don't throw an error here because the TaskItem
            // component that uses this function doesn't handle errors.
            handleApiError(error);
        }
    }

    // Change task status
    async function changeTaskStatus(
        id: number,
        status: TaskStatus
    ) {
        if (!token) return;

        setError("");

        try {
            const updatedTask = await api.updateTaskStatus(
                id,
                status,
                token
            );

            if (!updatedTask) return;

            setTasks((previousTasks) =>
                previousTasks.map((task) =>
                    task.id === id ? updatedTask : task
                )
            );

        } catch (error) {
            // Display an error in the App component. Don't throw an error here because the TaskItem
            // component that uses this function doesn't handle errors.
            handleApiError(error);
        }
    }

    // Render authentication page if user is not authenticated
    if (!token) {
        if (authMode === "register") {
            return (
                <Register
                    onRegister={handleRegister}
                    onSwitchToLogin={() => setAuthMode("login")}
                />
            );
        }

        return (
            <Login
                onLogin={handleLogin}
                onSwitchToRegister={() => setAuthMode("register")}
            />
        );
    }

    return (
        <div className="app-container">
            <header>
                <h1>To-Do App</h1>

                <button onClick={handleLogout}>
                    Logout
                </button>
            </header>

            {loading && <p>Loading tasks...</p>}

            {error && <p className="error">{error}</p>}

            {!loading && (
                <TaskList
                    tasks={tasks}
                    onAdd={addTask}
                    onRemove={removeTask}
                    onStatusChange={changeTaskStatus}
                />
            )}
        </div>
    );
}

export default App;
```

`Register.tsx`:
```
import { useState } from "react";
import { ApiError } from "../api";

interface RegisterProps {
    onRegister: (email: string, password: string) => Promise<void>;
    onSwitchToLogin: () => void;
}

function Register({ onRegister, onSwitchToLogin }: RegisterProps) {
    const [email, setEmail] = useState("");
    const [password, setPassword] = useState("");
    const [confirmPassword, setConfirmPassword] = useState("");
    const [error, setError] = useState("");
    const [loading, setLoading] = useState(false);

    function handleApiError(error: unknown) {
        if (error instanceof ApiError) {
            if (error.status === 409) {
                setError(`Email is already registered. ${error.message}`);
            } else if (error.status === 403) {
                setError(`You don't have permission to perform this action. ${error.message}`);
            } else if (error.status && error.status >= 500) {
                setError(`Server error. Please try again later. ${error.message}`);
            } else {
                setError(error.message);
            }
        } else if (error instanceof Error) {
            setError(error.message);
        } else {
            setError("An unexpected error occurred.");
        }
    }

    async function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
        event.preventDefault();

        setError("");

        if (password !== confirmPassword) {
            setError("Passwords do not match.");
            return;
        }

        setLoading(true);

        try {
            await onRegister(email, password);
        } catch (error) {
            handleApiError(error);
        } finally {
            setLoading(false);
        }
    }

    return (
        <div className="auth-container">
            <h1>Create an account</h1>

            <form onSubmit={handleSubmit}>
                <div>
                    <label htmlFor="email">Email</label>
                    <input
                        id="email"
                        type="email"
                        value={email}
                        onChange={(event) => setEmail(event.target.value)}
                        required
                    />
                </div>

                <div>
                    <label htmlFor="password">Password</label>
                    <input
                        id="password"
                        type="password"
                        value={password}
                        onChange={(event) => setPassword(event.target.value)}
                        required
                    />
                </div>

                <div>
                    <label htmlFor="confirmPassword">Confirm password</label>
                    <input
                        id="confirmPassword"
                        type="password"
                        value={confirmPassword}
                        onChange={(event) => setConfirmPassword(event.target.value)}
                        required
                    />
                </div>

                {error && <p className="error">{error}</p>}

                <button type="submit" disabled={loading}>
                    {loading ? "Registering..." : "Register"}
                </button>
            </form>

            <p>
                Already have an account?{" "}
                <button type="button" onClick={onSwitchToLogin}>
                    Login
                </button>
            </p>
        </div>
    );
}

export default Register;
```

`Login.tsx`:
```

import { useState } from "react";
import { ApiError } from "../api";

interface LoginProps {
    onLogin: (email: string, password: string) => Promise<void>; // function for logging in
    onSwitchToRegister: () => void;
}


function Login({ onLogin, onSwitchToRegister }: LoginProps) {
    const [email, setEmail] = useState("");
    const [password, setPassword] = useState("");
    const [error, setError] = useState("");
    const [loading, setLoading] = useState(false);

    
    function handleApiError(error: unknown) {
        if (error instanceof ApiError) {
            if (error.status === 401) {
                setError(`Invalid credentials. ${error.message}`);
            } else if (error.status === 403) {
                setError(`You don't have permission to perform this action. ${error.message}`);
            } else if (error.status && error.status >= 500) {
                setError(`Server error. Please try again later. ${error.message}`);
            } else {
                setError(error.message);
            }
        } else if (error instanceof Error) {
            setError(error.message);
        } else {
            setError("An unexpected error occurred.");
        }
    }

    async function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
        // Function for logging in when submitting an email and a password
        event.preventDefault();

        setError("");
        setLoading(true);

        try {
            await onLogin(email.trim(), password);
        } catch (error) {
            handleApiError(error)
        } finally {
            setLoading(false);
        }
    }

    return (
        <div className="login-container">
            <h1>To-Do App</h1>

            <form onSubmit={handleSubmit}>
                {/* Input for providing an email */}
                <input
                    type="email"
                    placeholder="Email"
                    value={email}
                    // Set up a value of the "email" state
                    onChange={(event) => setEmail(event.target.value)}
                    required
                />

                {/* Input for providing a password */}
                <input
                    type="password"
                    placeholder="Password"
                    value={password}
                    // Set up a value of the "password" state
                    onChange={(event) => setPassword(event.target.value)}
                    required
                />

                <button type="submit" disabled={loading}>
                    {loading ? "Logging in..." : "Login"}
                </button>
            </form>

            <p>
                Don't have an account?{" "}
                <button type="button" onClick={onSwitchToRegister}>
                    Register
                </button>
            </p>

            {error && <p className="error">{error}</p>}
        </div>
    );
}

export default Login;
```

`TaskItem.tsx`:
```
import type { Task } from "../types";

interface TaskItemProps {
    task: Task;
    onStatusChange: (                           // function for setting up a task's status
        id: number,
        status: Task["status"]
    ) => Promise<void>;                         
    onRemove: (id: number) => Promise<void>;    // function for removing a task 
}

function TaskItem({
    task,
    onStatusChange,
    onRemove
}: TaskItemProps) {
    return (
        <div className="task-item">
            <span>{task.title}</span>

            {/* Option for changing a status of a task */}
            <select
                value={task.status}
                // Set up as a new status, the value of the selected option
                onChange={(event) =>
                    onStatusChange(
                        task.id,
                        event.target.value as Task["status"] // value of the selected option
                    )
                }
            >
                <option value="todo">To do</option>
                <option value="in_progress">In progress</option>
                <option value="done">Done</option>
            </select>

            {/* Button for removing an item from the list */}
            <button onClick={() => onRemove(task.id)}>
                Remove
            </button>
        </div>
    );
}

export default TaskItem;
```

`TaskList.tsx`:
```
import { useState } from "react";
import type { Task, TaskStatus } from "../types";
import TaskItem from "./TaskItem";

interface TaskListProps {
    tasks: Task[];
    onAdd: (task_title: string) => Promise<void>;                       // function for adding a task to the list
    onRemove: (id: number) => Promise<void>;                            // function for removing a task
    onStatusChange: (id: number, status: TaskStatus) => Promise<void>;  // function for changing up a task's status
}

function TaskList({
    tasks,
    onAdd,
    onRemove,
    onStatusChange
}: TaskListProps) {
    // state with a name of a new created task
    const [newTask, setNewTask] = useState("");
    const [error, setError] = useState("");

    async function handleAdd() {
        // Execute the onAdd function that will add a task to the list
        if (!newTask.trim()) return;

        setError("");

        try {
            await onAdd(newTask.trim());
            setNewTask("");
        } catch (error) {
            setError(
                error instanceof Error ? error.message : "Failed to add task"
            );
        }
    }

    return (
        <div className="task-list">
            <h2>My Tasks</h2>

            {/* Adding a new task */}
            <div className="add-task">
                {/* Input for a task name */}
                <input
                    type="text"
                    placeholder="Enter a task..."
                    value={newTask}
                    // Set up the entered value as the value of the "newTask" state
                    onChange={(event) => setNewTask(event.target.value)}
                />

                {/* Button for adding a task */}
                <button onClick={handleAdd}>
                    Add task
                </button>
            </div>

            {error && <p className="error">{error}</p>}

            {/* list all the task items */}
            <div>
                {tasks.map((task) => (
                    <TaskItem
                        key={task.id}
                        task={task}
                        onRemove={onRemove}
                        onStatusChange={onStatusChange}
                    />
                ))}
            </div>

            {tasks.length === 0 && <p>No tasks yet.</p>}
        </div>
    );
}

export default TaskList;
```

`App.tsx`:
```

```

`App.tsx`:
```

```