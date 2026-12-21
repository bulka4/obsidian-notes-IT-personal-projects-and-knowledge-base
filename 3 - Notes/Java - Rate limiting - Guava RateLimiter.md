Tags: [[_Java]] [[__Programming_languages]]
#Java #ProgrammingLanguages 

# Introduction
How to use Guava RateLimiter for rate limiting ([[Backend Engineering - Rate limiting|link]]):

Add the dependency (Maven):
```xml
<dependency>
    <groupId>com.google.guava</groupId>
    <artifactId>guava</artifactId>
    <version>33.4.8-jre</version>
</dependency>
```

Then:
```java
import com.google.common.util.concurrent.RateLimiter;

@Service
public class ExternalApiService {

    private final RateLimiter rateLimiter = RateLimiter.create(5.0);

    public void callApi() {
        rateLimiter.acquire();

        // Call external API
        System.out.println("Calling API");
    }
}
```

`RateLimiter.create(5.0)` configures a rate of 5 permits per second.

`acquire()` waits if necessary until a permit is available.

So if 10 threads simultaneously call `callApi()`, the rate limiter ensures that permits are issued at the configured rate.
# **2. Using** `tryAcquire()` **instead of waiting**
Sometimes you don't want a thread to wait for permission. You want to reject the operation if the rate limit has been reached.

Guava provides `tryAcquire()`:
```java
public void callApi() {
    if (!rateLimiter.tryAcquire()) {
        throw new RuntimeException("Rate limit exceeded");
    }

    // Call API
    System.out.println("Calling API");
}
```

You can also specify a maximum waiting time:

```java
if (!rateLimiter.tryAcquire(200, TimeUnit.MILLISECONDS)) {
    throw new RuntimeException("Rate limit exceeded");
}
```

This waits up to 200 ms for a permit.