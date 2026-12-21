Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring_Data]] [[_Java_Spring]]
#Java #ProgrammingLanguages #JavaSpringData #JavaSpring 

# Introduction
Pagination is a technique for retrieving large datasets in smaller portions (pages), instead of loading all records into application memory at once.

For example, instead of retrieving 10,000 tasks, we can retrieve 20 tasks per request.

Spring Data JPA supports pagination through the `Pageable` and `Page` interfaces.
# 1. Repository — using Pageable
Instead of retrieving all records:
```java
List<Task> findAllByUserId(Long userId);
```

Define a repository method accepting `Pageable`:
```java
public interface TaskRepository
        extends JpaRepository<Task, Long> {

    Page<Task> findAllByUserId(
        Long userId,
        Pageable pageable
    );
}
```

`Pageable` specifies:
- Which page to retrieve.    
- How many records to retrieve.    
- How to sort the results.    

Spring Data JPA generates a database query that retrieves only the requested portion, using mechanisms such as `LIMIT` and `OFFSET` (depending on the database).

It does not retrieve all records and then discard unnecessary ones in Java.
# 2. Service — requesting a page
```java
@Transactional(readOnly = true)
public PageResponse<TaskResponse> getTasks(
    AuthenticatedUser user,
    int page,
    int size
) {
    size = Math.min(size, 100);

    Pageable pageable = PageRequest.of(
        page,
        size,
        Sort.by("id").ascending()
    );

    Page<Task> taskPage =
        taskRepository.findAllByUserId(
            user.id(),
            pageable
        );

    return new PageResponse<>(
        taskPage.getContent().stream()
            .map(TaskResponse::from)
            .toList(),
        taskPage.getNumber(),
        taskPage.getSize(),
        taskPage.getTotalElements(),
        taskPage.getTotalPages(),
        taskPage.isLast()
    );
}
```

`PageRequest.of()` creates a `Pageable` object.

For example:
```java
PageRequest.of(0, 20); // First 20 records
PageRequest.of(1, 20); // Next 20 records
PageRequest.of(2, 20); // Next 20 records
```

**Important:**
- Page numbering starts at zero.    
- Always use deterministic sorting, such as sorting by ID.    
- Validate that the page number is non-negative and the page size is positive.    
- Consider limiting the maximum page size to prevent unnecessarily large requests.    
# 3. Returning pagination metadata
Instead of returning only a list of records, you can return a structure containing both the records and pagination information.

For example:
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

Example JSON response:
```json
{
  "content": [
    { "id": 1, "title": "Learn Spring" },
    { "id": 2, "title": "Practice React" }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 150,
  "totalPages": 8,
  "last": false
}
```

The metadata allows the frontend to:
- Display the current page.    
- Calculate how many pages exist.    
- Determine whether another page is available.    
- Decide whether to request additional data.    
# 4. Database indexes and pagination performance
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
## Using a composite index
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
## Important notes about indexes
- An index doesn't necessarily eliminate all sorting operations. The database optimizer decides whether it can use the index for a particular query.    
- Indexes consume additional disk space.    
- Inserts, updates and deletes can become more expensive because indexes must also be maintained.    
- The index should match your common filtering and sorting patterns.    
- Use database execution plans (`EXPLAIN` in PostgreSQL, for example) to check whether the database actually uses your index.    

You can also define an index in a JPA entity:
```java
@Table(indexes = {
    @Index(
        name = "idx_tasks_user_id_id",
        columnList = "user_id, id"
    )
})
```

For existing databases, consider managing index creation through Flyway or Liquibase migrations.
# 5. Page vs Slice vs List
Spring Data JPA provides three useful return types:

|Return type|What it provides|
|---|---|
|`Page<T>`|Records, total elements, total pages and page metadata.|
|`Slice<T>`|Records and information about whether another slice exists.|
|`List<T>`|Only the requested records.|

**Page** usually requires an additional `COUNT` query to calculate the total number of matching records.

**Slice** avoids that total-count query. It is useful when implementing infinite scrolling, where you only need to know whether more records are available.

For example:
```java
Slice<Task> findAllByUserId(
    Long userId,
    Pageable pageable
);
```
# 6. Offset pagination vs keyset pagination
There are two common ways to implement database pagination:

**Offset pagination:** Uses `LIMIT` and `OFFSET` to skip records before returning the requested page.
```sql
SELECT *
FROM tasks
ORDER BY id
LIMIT 20 OFFSET 1000;
```

Simple to implement, but large offsets can become inefficient because the database may need to traverse and discard many entries.

**Keyset pagination (cursor pagination):** Uses the last retrieved record as a reference point for the next request.
```sql
SELECT *
FROM tasks
WHERE id > 1000
ORDER BY id
LIMIT 20;
```

Instead of skipping 1,000 records, the database starts retrieving records after ID 1000.

This is often more efficient for large datasets and continuous scrolling. It also avoids some problems with records shifting between pages when new records are inserted.
# Summary

|Concept|Purpose|
|---|---|
|`Pageable`|Defines which portion of data to retrieve.|
|`PageRequest`|Creates a pagination request.|
|`Page<T>`|Provides records and pagination metadata.|
|`Slice<T>`|Provides records and whether more data exists.|
|Database index|Improves filtering and ordered retrieval performance.|
|Offset pagination|Retrieves records using a page number and offset.|
|Keyset pagination|Retrieves records after a previously seen record.|

**Practical recommendation:** Start with `Pageable` + `Page<T>` and an appropriate database index. Once you understand that implementation, explore `Slice<T>` and keyset pagination for more efficient infinite scrolling.