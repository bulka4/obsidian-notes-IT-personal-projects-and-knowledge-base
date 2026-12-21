Tags: [[__Frontend_engineering]]
#Frontend 

# Introduction
This technique is useful when an application displays a potentially large collection of records, but you don't want to load everything at once or keep everything in the browser indefinitely.

For example, in a to-do app where users create a list of tasks, imagine a user has 10,000 tasks. We want them to be able to scroll through all their tasks naturally, without:
- Fetching all 10,000 tasks immediately.    
- Rendering thousands of HTML elements.    
- Keeping all previously fetched tasks in frontend memory forever.    

The solution combines three techniques.
# 1. How the three parts work together
**A. Infinite scrolling — fetch data when needed**
- **First request** - **20** - tasks
- **Next request** - **20** - more tasks
- **Next request** - **20** - more tasks

The frontend requests another batch when the user approaches the bottom of the list.

**B. Virtualization — render only visible tasks**
Only visible tasks are rendered. All the tasks are in memory.

**C. Cache management — limit retained data**
- Old pages - Evicted from cache
- Recent pages - Kept in memory

For example, retain only the last five fetched pages. Older pages can be fetched again if needed.

These are independent mechanisms:
- Infinite scrolling controls **when to fetch**.    
- Virtualization controls **what to render**.    
- Cache management controls **what to retain in memory**.   
# 2. Backend implementation — Spring Boot
The backend needs to support fetching a limited batch of tasks.

You can reuse the pagination implementation discussed earlier. The difference is that the frontend now requests subsequent pages automatically rather than waiting for the user to click Next.

For example:
```shell
GET /api/tasks?page=0&size=20
GET /api/tasks?page=1&size=20
GET /api/tasks?page=2&size=20
```

A response could look like:
```json
{
  "content": [
    { "id": 1, "title": "Learn Spring Boot" },
    { "id": 2, "title": "Practice React" }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 10000,
  "totalPages": 500,
  "last": false
}
```

The actual response would contain up to 20 tasks.

Your repository can use Spring Data pagination:
```java
Page<Task> findAllByUserId(
    Long userId,
    Pageable pageable
);
```

And your service:
```java
Pageable pageable = PageRequest.of(
    page,
    size,
    Sort.by("id").ascending()
);

Page<Task> tasks =
    taskRepository.findAllByUserId(
        currentUser.id(),
        pageable
    );
```

The database retrieves only the requested portion. Keep the sort order deterministic, and continue deriving the user ID from the authenticated user rather than trusting a user ID supplied by the frontend.
# 3. Frontend implementation — React
There are two useful libraries for this implementation:
- **TanStack Query** (`@tanstack/react-query`): fetching, caching, and managing pages of data.    
- **TanStack Virtual** (`@tanstack/react-virtual`): rendering only visible items.    

Install them:
```shell
npm install @tanstack/react-query @tanstack/react-virtual
```
## Step A: Define the API response
```typescript
interface Task {
  id: number;
  title: string;
  completed: boolean;
}

interface PageResponse<T> {
  content: T[];
  page: number;
  size: number;
  totalElements: number;
  totalPages: number;
  last: boolean;
}
```

Your API function:
```typescript
async function getTasks(
  page: number,
  size: number
): Promise<PageResponse<Task>> {
  const response = await fetch(
    `/api/tasks?page=${page}&size=${size}`
  );

  if (!response.ok) {
    throw new Error("Failed to fetch tasks");
  }

  return response.json();
}
```

In a real implementation, pass your JWT token as an authorization header, as you already do in your app.
## Step B: Implement infinite scrolling and cache management
TanStack Query provides `useInfiniteQuery`, which handles fetching and caching multiple pages.
```typescript
import { useInfiniteQuery } from "@tanstack/react-query";

const PAGE_SIZE = 20;
const MAX_CACHED_PAGES = 5;

function useTasks() {
  return useInfiniteQuery({
    queryKey: ["tasks"],

    initialPageParam: 0,

    queryFn: ({ pageParam }) =>
      getTasks(pageParam, PAGE_SIZE),

    getNextPageParam: (lastPage) =>
      lastPage.last
        ? undefined
        : lastPage.page + 1,

    // Retain at most five pages in the query cache.
    maxPages: MAX_CACHED_PAGES
  });
}
```

What's happening here?
1. Initially, the query fetches page 0.    
2. The frontend can request another page using `fetchNextPage()`.    
3. TanStack Query stores the fetched pages in its cache.    
4. `maxPages` limits the number of retained pages to five.    
5. When a sixth page is fetched, the oldest page is evicted from the cache.    

With a page size of 20, this retains at most 100 tasks in this query's page data.

**Important:** This example is forward-only. Once an old page is evicted, you cannot simply scroll back to it. To support scrolling in both directions, you need previous-page fetching (`getPreviousPageParam` and `fetchPreviousPage`) and a suitable scroll-position strategy.
## Step C: Implement virtualization
Now we need to render only the tasks visible on the screen.
```typescript
import { useEffect, useMemo, useRef } from "react";
import { useVirtualizer } from "@tanstack/react-virtual";

function TaskList() {
  const parentRef = useRef<HTMLDivElement>(null);

  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
    isLoading,
    error
  } = useTasks();

  // Combine the pages into one list.
  const tasks = useMemo(
    () => data?.pages.flatMap(page => page.content) ?? [],
    [data]
  );

  const virtualizer = useVirtualizer({
    count: tasks.length + (hasNextPage ? 1 : 0),
    getScrollElement: () => parentRef.current,
    estimateSize: () => 60,
    overscan: 5
  });

  const virtualItems = virtualizer.getVirtualItems();

  // Fetch another page when the user approaches the end.
  useEffect(() => {
    const lastItem =
      virtualItems[virtualItems.length - 1];

    if (
      lastItem &&
      lastItem.index >= tasks.length - 5 &&
      hasNextPage &&
      !isFetchingNextPage
    ) {
      fetchNextPage();
    }
  }, [
    virtualItems,
    tasks.length,
    hasNextPage,
    isFetchingNextPage,
    fetchNextPage
  ]);

  if (isLoading) return <p>Loading tasks...</p>;
  if (error) return <p>Failed to load tasks</p>;

  return (
    <div
      ref={parentRef}
      style={{
        height: 500,
        overflow: "auto"
      }}
    >
      <div
        style={{
          height: virtualizer.getTotalSize(),
          position: "relative"
        }}
      >
        {virtualItems.map(item => {
          const task = tasks[item.index];

          return (
            <div
              key={task?.id ?? "loading"}
              style={{
                position: "absolute",
                top: 0,
                left: 0,
                width: "100%",
                height: item.size,
                transform: `translateY(${item.start}px)`
              }}
            >
              {task ? (
                <div>{task.title}</div>
              ) : (
                <div>Loading more tasks...</div>
              )}
            </div>
          );
        })}
      </div>
    </div>
  );
}
```

A few important details:
- `virtualizer.getVirtualItems()` returns only the items that need to be rendered, plus the overscan items.    
- `virtualizer.getTotalSize()` creates enough scrollable space to represent the entire loaded list.    
- `overscan: 5` renders a few extra items outside the visible area to make scrolling smoother.    
- The effect checks whether the user is approaching the end of the currently loaded tasks. If so, it fetches another page.    

This example assumes task rows have approximately fixed heights. For variable-height rows, you should measure them using the virtualizer's measurement functionality.
# 4. An important complication: removing old pages while scrolling
Cache management sounds simple, but there is a subtle problem.

Imagine the user has scrolled down to task 500. The frontend removes the first 20 tasks from memory to make room for newer ones.

What happens?
- The list becomes shorter.    
- The virtualizer's item indexes change.    
- The scroll position may jump because the content above the viewport has changed.    
- The user might suddenly see different tasks.    

This is called a **scroll-position or scroll-anchor preservation problem**.

There are several ways to handle it:
1. **Simpler approach:** Keep the most recent pages and accept that the user cannot scroll back indefinitely.    
2. **More advanced approach:** Preserve the visible task as an anchor and adjust the scroll offset when removing items above it.    
3. **Bidirectional loading:** Fetch previous pages again when the user scrolls upwards, while preserving the visible position.    

For a more polished application, options 2 and 3 are worth learning.
# 5. Other things to consider

|Topic|What to handle|
|---|---|
|Duplicate requests|Prevent fetching the same next page multiple times.|
|Request cancellation|Cancel requests when the component unmounts or the query becomes obsolete.|
|Sorting|Use stable sorting, such as task ID or creation date plus ID.|
|Updates|Update the cached task rather than unnecessarily reloading everything.|
|Deletion|Remove the task from the cache and potentially fetch another task to fill the gap.|
|Authentication|Keep cached data separated between users and clear or invalidate it when the authenticated user changes.|
|Errors|Allow retrying a failed page request without losing previously loaded pages.|
# 6. What you should understand from this implementation
These are three separate frontend engineering concepts worth studying:

|Concept|Main problem it solves|
|---|---|
|Infinite scrolling|Avoids requiring users to navigate between pages.|
|Virtualization|Avoids rendering thousands of DOM elements.|
|Cache management|Avoids retaining unlimited amounts of data in frontend memory.|

For your Todo app, I'd implement them incrementally:
1. Implement backend pagination.    
2. Implement infinite scrolling using `useInfiniteQuery`.    
3. Add virtualization using `useVirtualizer`.    
4. Add a cache limit using `maxPages`.    
5. Handle scroll-position preservation and fetching previously evicted pages.    
6. Add proper error handling, cancellation and CRUD cache updates.    

**One important distinction:** Virtualization and cache management are not interchangeable. Even if you render only 20 tasks in the DOM, you could still have 10,000 tasks in React state. Conversely, you could retain only 100 tasks in memory but render all 100. Combining both gives you control over both rendering performance and memory usage.