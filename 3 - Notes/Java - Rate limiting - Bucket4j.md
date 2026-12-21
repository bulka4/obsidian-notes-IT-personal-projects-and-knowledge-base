Tags: [[_Java]] [[__Programming_languages]]
#Java #ProgrammingLanguages 

# Introduction
Bucket4j can be used for rate limiting ([[Backend Engineering - Rate limiting|link]]) for Spring REST endpoints. The basic idea is that each user gets a bucket containing tokens.

For example:
- Bucket capacity: 10 tokens.    
- Refill rate: 10 tokens per second.    
- Each request consumes one token.    
- If there are no tokens left, the request is rejected or delayed.    

This allows some bursts: a user can send several requests quickly if tokens have accumulated.

You could implement this using a Spring filter or interceptor, checking the user's bucket before allowing the request to reach the controller.
# How to use it
## 1. Add Bucket4j dependency
For a Maven project, add Bucket4j's core library. For example, using version `8.10.1`:
```xml
<dependency>
    <groupId>com.bucket4j</groupId>
    <artifactId>bucket4j-core</artifactId>
    <version>8.10.1</version>
</dependency>
```
## 2. Create a rate limiter service
We'll create a separate Spring service that maintains a bucket for each user.
```java
import io.github.bucket4j.Bandwidth;
import io.github.bucket4j.Bucket;
import org.springframework.stereotype.Service;

import java.time.Duration;
import java.util.concurrent.ConcurrentHashMap;

@Service
public class TaskRateLimiter {
    private final ConcurrentHashMap<Long, Bucket> buckets =
            new ConcurrentHashMap<>();

    private Bucket createBucket() {
        Bandwidth limit = Bandwidth.builder()
                .capacity(5)
                .refillIntervally(5, Duration.ofMinutes(1))
                .build();

        return Bucket.builder()
                .addLimit(limit)
                .build();
    }

    public boolean allowRequest(Long userId) {
        Bucket bucket = buckets.computeIfAbsent(
                userId,
                id -> createBucket()
        );

        return bucket.tryConsume(1);
    }
}
```

How it works:
- Each user gets their own bucket.    
- A bucket starts with 5 tokens.    
- Every minute, 5 tokens are replenished.    
- Each request consumes one token.    
- `tryConsume(1)` returns `true` if a token was available, otherwise `false`.    
## 3. Use it in your controller
```java
@RestController
@RequestMapping("/api/tasks")
public class TaskController {
    private final TaskService taskService;
    private final TaskRateLimiter rateLimiter;

    public TaskController(
            TaskService taskService,
            TaskRateLimiter rateLimiter) {
        this.taskService = taskService;
        this.rateLimiter = rateLimiter;
    }

    @PostMapping
    public ResponseEntity<?> createTask(
            @RequestBody CreateTaskRequest request,
            @AuthenticationPrincipal UserDetails userDetails) {

        Long userId = getUserId(userDetails);

        if (!rateLimiter.allowRequest(userId)) {
            return ResponseEntity
                    .status(HttpStatus.TOO_MANY_REQUESTS)
                    .body("Task creation rate limit exceeded");
        }

        Task task = taskService.createTask(userId, request);

        return ResponseEntity.ok(task);
    }
}
```

`getUserId()` represents your existing logic for obtaining the authenticated user's ID.
## Example behavior
When a client makes 6 requests within a minute, 5 of them succeeds and 1 returns a failed HTTP response with a status 429.
## Important limitations
This simple implementation:
- Stores buckets in application memory.    
- Has separate limits per user.    
- Works within a single Spring application instance.    
- Does not automatically remove inactive users' buckets from the map, so a real application should address bucket cleanup.    
- If you run multiple backend instances, each instance has its own buckets and limits.    

For production distributed rate limiting, Bucket4j can also use shared storage such as Redis.