Tags: [[__My_projects]] 
#MyProjects 

# Introduction
This is an idea, not implemented yet.

We can implement pagination - instead of retrieving all tasks from the database, retrieve only a limited number (e.g. 20) when the application requests them:
- create different pages in UI
- each page with a limited number of tasks
- users use buttons to choose which page to display

React can store in memory more tasks than for one page.

The important distinction is that React state and the browser DOM are not the same thing.
- Removing a task from the DOM doesn't necessarily remove it from React state.    
- Removing a task from React state makes it eligible for garbage collection, provided nothing else references it.    
# **2. Backend: implement pagination with Spring Data JPA**
We can use the pagination mechanism from Spring Data JPA ([[Java Spring Data JPA - Pagination|link]]).

Your current implementation retrieves every task:
```java
List<Task> findAllByUserIdOrderByIdAsc(Long userId);
```

And in your service:
```java
taskRepository
    .findAllByUserIdOrderByIdAsc(currentUser.id())
    .stream()
    .map(TaskDtos.TaskResponse::from)
    .toList();
```

This is the part we want to change.

Spring Data JPA already supports pagination through `Pageable` and `Page`.
## **Step 1: Modify the repository**
You can replace your existing method with:
```java
public interface TaskRepository extends JpaRepository<Task, Long> {

    Page<Task> findAllByUserId(
        Long userId,
        Pageable pageable
    );

    Optional<Task> findByIdAndUserId(Long id, Long userId);
}
```

The important thing is `Pageable`. It tells Spring Data how many records to retrieve and which part of the results you want. 

`findAllByUserId` will use database operations `OFFSET` / `LIMIT` to get results we need, corresponding to a given page (e.g. rows 0 - 20 or 40 - 60).
## **Step 2: Create a pagination response DTO**
Instead of returning just a list of tasks, return a structure containing both the tasks and pagination information.
```java
public record PageResponse<T>(
    List<T> content,
    int page,
    int size,
    long totalElements,
    int totalPages,
    boolean last
) {}
```

For example, the response might look like this:
```java
{
    "content": [
        {
            "id": 1,
            "title": "Learn Spring",
            "status": "todo"
        },
        {
            "id": 2,
            "title": "Practice React",
            "status": "done"
        }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 150,
    "totalPages": 8,
    "last": false
}
```

Why return this additional information?
- `page`: which page was returned.    
- `size`: how many tasks were requested per page.    
- `totalElements`: total number of tasks matching the query.    
- `totalPages`: number of available pages.    
- `last`: whether this is the last page.    

The frontend can use `last` to determine whether another request is necessary.
## **Step 3: Modify TaskService**
Replace your existing `getTasks()` method with:
```java
@Transactional(readOnly = true)
public PageResponse<TaskDtos.TaskResponse> getTasks(
    AuthenticatedUser currentUser,
    int page,
    int size
) {
    // Limit the maximum page size
    size = Math.min(size, 100);

    Pageable pageable = PageRequest.of(
        page,
        size,
        Sort.by("id").ascending()
    );

    Page<Task> taskPage = taskRepository
        .findAllByUserId(currentUser.id(), pageable);

    return new PageResponse<>(
        taskPage.getContent()
            .stream()
            .map(TaskDtos.TaskResponse::from)
            .toList(),
        taskPage.getNumber(),
        taskPage.getSize(),
        taskPage.getTotalElements(),
        taskPage.getTotalPages(),
        taskPage.isLast()
    );
}
```

A few important details:

**Page numbering starts at zero.**
- Page 0: first 20 tasks.    
- Page 1: next 20 tasks.    
- Page 2: next 20 tasks.    

**Sorting is important.**

I explicitly added:
```java
Sort.by("id").ascending()
```

Without deterministic sorting, records might move between pages, potentially causing duplicates or missing records when the database changes.

**The database does the pagination.**

This is the important part. Spring Data generates a query that retrieves only the requested portion of the results, using database pagination (`LIMIT` and `OFFSET` in databases such as PostgreSQL).

It does not retrieve all tasks and then discard the unnecessary ones in Java.
## **Step 4: Modify TaskController**
Your current endpoint:
```java
@GetMapping
public List<TaskDtos.TaskResponse> getTasks(...)
```

Becomes:
```java
@GetMapping
public PageResponse<TaskDtos.TaskResponse> getTasks(
    @AuthenticationPrincipal AuthenticatedUser currentUser,
    @RequestParam(defaultValue = "0") int page,
    @RequestParam(defaultValue = "20") int size
) {
    if (page < 0 || size < 1) {
        throw new IllegalArgumentException(
            "Invalid pagination parameters"
        );
    }

    return taskService.getTasks(currentUser, page, size);
}
```

Now you can make requests like:
```
GET /api/tasks?page=0&size=20
GET /api/tasks?page=1&size=20
GET /api/tasks?page=2&size=20
```

Your existing JWT authentication still works. The user ID comes from `currentUser`, not from a parameter supplied by the frontend.
## Database indexes and pagination performance
Pagination limits how many records are returned, but it doesn't automatically guarantee efficient database queries.

Consider this query:
```sql
SELECT *
FROM tasks
WHERE user_id = 10
ORDER BY id ASC
LIMIT 20 OFFSET 100;
```

Without a suitable index, the database might need to scan many records, filter them and sort the matching results before returning the requested page.
### Using a composite index
You can create an index on the columns used for filtering and sorting:
```sql
CREATE INDEX idx_tasks_user_id_id
ON tasks (user_id, id);
```

This index organizes entries by `user_id`, and then by `id` within each user.

The database can use it to:
1. Find entries belonging to the requested user.    
2. Traverse those entries in ID order.    
3. Retrieve the requested page without sorting the entire matching dataset.    

This can significantly improve pagination performance on large tables.
# **3. Frontend: request additional pages**
Now we need to modify your React application.

First, define a TypeScript interface corresponding to the backend response:
```typescript
export interface PageResponse<T> {
    content: T[];
    page: number;
    size: number;
    totalElements: number;
    totalPages: number;
    last: boolean;
}
```
## **Step 1: Modify your API function**
Currently, you have:
```typescript
export function getTasks(token: string): Promise<Task[] | undefined> {
    return request<Task[]>("/api/tasks", {}, token);
}
```

Change it to:
```typescript
export function getTasks(
    page: number,
    size: number,
    token: string
): Promise<PageResponse<Task> | undefined> {

    return request<PageResponse<Task>>(
        `/api/tasks?page=${page}&size=${size}`,
        {},
        token
    );
}
```
## **Step 2: Modify App component state**
Currently, you have:
```typescript
const [tasks, setTasks] = useState<Task[]>([]);
const [loading, setLoading] = useState(false);
const [error, setError] = useState("");
```

Add:
```typescript
const [currentPage, setCurrentPage] = useState(0);
const [totalPages, setTotalPages] = useState(0);
const [loadingPage, setLoadingPage] = useState(false);

const PAGE_SIZE = 20;
```

Here, `currentPage` represents the page currently displayed.
## **Step 3: Create a function for loading a page**
```typescript
async function loadPage(page: number) {
    if (!token || loadingPage) return;

    setLoadingPage(true);
    setError("");

    try {
        const result = await api.getTasks(
            page,
            PAGE_SIZE,
            token
        );

        if (!result) {
            throw new Error("Failed to load tasks");
        }

        // Replace the previously loaded tasks
        setTasks(result.content);

        setCurrentPage(result.page);
        setTotalPages(result.totalPages);

    } catch (error) {
        handleApiError(error);
    } finally {
        setLoadingPage(false);
    }
}
```

The most important line is:
```typescript
setTasks(result.content);
```

Notice that we replace the previous tasks rather than append to them.

This means:
1. User loads page 0.    
2. React stores 20 tasks.    
3. User requests page 1.    
4. React replaces those 20 tasks with the next 20.
## **Step 4: Load the first page when the user logs in**
You currently have a `useEffect` that loads all tasks whenever the token changes.

Replace its loading logic with:
```typescript
useEffect(() => {
    if (!token) {
        setTasks([]);
        setCurrentPage(0);
        setTotalPages(0);
        setLoading(false);
        return;
    }

    let cancelled = false;

    async function loadInitialPage() {
        setLoading(true);
        setError("");

        try {
            const result = await api.getTasks(
                0,
                PAGE_SIZE,
                token!
            );

            if (!result) {
                throw new Error("Failed to load tasks");
            }

            if (!cancelled) {
                setTasks(result.content);
                setCurrentPage(result.page);
                setTotalPages(result.totalPages);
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

    loadInitialPage();

    return () => {
        cancelled = true;
    };
}, [token]);
```

I've retained your existing cancellation pattern, which is useful when the token changes while a request is still running.
## Step 5: Add navigation controls
In your `TaskList` component, add two buttons below the task list:
```typescript
<div className="pagination">
    <button
        disabled={currentPage === 0 || loadingPage}
        onClick={() => loadPage(currentPage - 1)}
    >
        Previous
    </button>

    <span>
        Page {currentPage + 1} of {totalPages}
    </span>

    <button
        disabled={currentPage >= totalPages - 1 || loadingPage}
        onClick={() => loadPage(currentPage + 1)}
    >
        Next
    </button>
</div>
```

You'll need to pass `currentPage`, `totalPages`, `loadingPage`, and `loadPage` as props to `TaskList`.

For an empty result, you should handle the display separately so that the page indicator doesn't show an invalid page number.

At this point, you have working server-side pagination, and React keeps only one page of tasks in its state.
# 6. What should happen when creating, updating or deleting tasks?
There is one additional thing to consider: your existing CRUD operations need to work correctly with pagination.

For example:

**Creating a task**

Currently, you append the newly created task:
```typescript
setTasks(previousTasks => [...previousTasks, task]);
```

With pagination, this might be incorrect because:
- The user might currently be viewing page 3.    
- The new task might belong to page 0 because of sorting.    
- Appending it to page 3 would break the pagination order.    

For your application, I'd refresh page 0 after creating a task, or refresh the currently displayed page if you choose a different sorting strategy.

**Updating a task**
This can remain almost exactly as it is. Update the matching task in the currently loaded state:
```typescript
setTasks(previous =>
    previous.map(task =>
        task.id === updatedTask.id
            ? updatedTask
            : task
    )
);
```

**Deleting a task**
Remove it from the currently loaded state:
```typescript
setTasks(previous =>
    previous.filter(task => task.id !== id)
);
```

You might also want to fetch another page's last task to fill the gap, depending on your pagination design.
# 7. A few additional things worth knowing
As you develop this further, there are three interesting topics:
1. **Offset vs cursor pagination.** Your current implementation uses offset pagination (`page=0`, `page=1`). Cursor pagination uses the last retrieved record as a reference for fetching the next batch. It can be more efficient for very large datasets and more robust when records are frequently inserted or deleted.    
2. **Request cancellation.** If the user requests page 2 and then quickly navigates to page 3, you should prevent the slower page-2 response from overwriting page 3. Your existing `cancelled` pattern is a good starting point.    
3. **Caching and refetching.** Libraries such as TanStack Query can manage server-side data, caching, pagination, and invalidation after mutations
# **My recommendation for your to-do app**
I'd implement these in this order:
1. **Server-side pagination**
	Spring Data `Pageable`, returning 20 tasks per request.
2. **Page navigation**
    Previous/Next buttons, replacing the tasks in React state rather than accumulating them.
3. **Virtualization**    
    Practice TanStack Virtual, even though 20 tasks per page don't really require it.    
4. **Infinite scrolling**    
    Replace page navigation with automatic loading when approaching the bottom of the list.    
5. **Bounded cache**    
    Keep only a limited number of pages in memory and fetch discarded pages again when necessary.    

One distinction I'd emphasize: pagination, virtualization and memory management are three separate engineering concepts. Understanding how they work together is much more valuable than simply implementing a pagination component.

For your backend/frontend practice project, this would be a very worthwhile feature to implement.

One small implementation note: your current `getTasks()` retrieves every task and your `TaskList` renders every task using `tasks.map()`. These are precisely the two places where the changes above address the problem.
