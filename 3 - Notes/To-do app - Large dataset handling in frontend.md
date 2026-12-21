Tags: [[__My_projects]] 
#MyProjects 

# Introduction
Once a user have a huge number of tasks, loading all of them and displaying in UI might be problematic.

To solve this, we can use:
# Pagination
Pagination ([[To-do app - Pagination|link]]) - Fetch a limited number of tasks (e.g. 20), display them, and replace them with another batch when the user navigates to the next page. Only the current page needs to remain in frontend memory and the DOM.
# Infinite scrolling with virtualization and cache management
This is more complex and requires additional tools, e.g. `TanStack`.

How it works:
- Fetch additional tasks automatically as the user scrolls.
- Use virtualization to render only the currently visible tasks in the DOM.
- Remove older, unnecessary tasks from frontend memory to keep memory usage bounded.
- Fetch removed tasks again if the user scrolls back to them.

More information about how to implement this - [[Frontend - Infinite scrolling with virtualization and cache management]].