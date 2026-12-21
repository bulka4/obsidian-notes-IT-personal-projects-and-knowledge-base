Tags: [[__My_projects]]
#MyProjects 

# Introduction
Idea to implement in the to-do app ([[To-do app|link]]) : create a transaction consisting of operations:
- Edit task
- optimistic UI update.

For example, when changing a task's title, we would perform operations:
1. Save current task state.    
2. Immediately show the new title in React.    
3. Send update to Spring.    
4. If backend rejects it, restore old state.    

Example code:
```typescript
async function updateTaskTitle(id: number, title: string) {
    const previousTasks = tasks;

    setTasks(current =>
        current.map(task =>
            task.id === id ? { ...task, title } : task
        )
    );

    try {
        await api.updateTaskTitle(id, title, token);
    } catch (error) {
        setTasks(previousTasks);
        throw error;
    }
}
```

One complication: if the user performs another update while the first is pending, restoring the entire previous list might undo the second update too. A more robust implementation would snapshot and restore only the affected task, or reconcile state with the server.