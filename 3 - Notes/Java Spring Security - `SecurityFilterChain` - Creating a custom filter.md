Tags: [[_Java]] [[__Programming_languages]] [[_Java_Spring]] [[_Java_Spring_Security]]
#Java #ProgrammingLanguages #JavaSpring #JavaSpeingSecurity 

# Introduction
We can add our own filter `jwtFilter` like this:
```java
.addFilterBefore(
    jwtFilter,
    UsernamePasswordAuthenticationFilter.class
)
```

here:
- The first argument is the filter that we want to use
- The second argument is a reference filter - used to define when to execute the first filter. The filter from the first argument will be executed before this one.

This inserts our JWT filter ([[Java Spring Security - Authentication with JWT and a custom filter - JWT filter|link]]) before the standard username/password authentication filter.

Filter ordering matters because authentication must be established before authorization rules are evaluated.

As a reference filter, we can use any filter from a defined filter ordering registry, i.e. from the `FilterOrderRegistration` class defined here - [link](https://github.com/spring-projects/spring-security/blob/main/config/src/main/java/org/springframework/security/config/annotation/web/builders/FilterOrderRegistration.java?utm_source=chatgpt.com). This registry defines orders of filters. The filter that we use as a reference, doesn't have to be used in our app, it just needs to be defined in this ordering registry.
## Creating a filter
We can create a filter (like `jwtFilter` mentioned earlier) for example using the `OncePerRequestFilter` class like described here - [[Java Spring Web - `OncePerRequestFilter`|link]].