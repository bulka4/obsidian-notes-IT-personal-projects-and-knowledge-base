Tags: [[__My_projects]]
#MyProjects 

# Introduction
This document describes ideas for code testing to implement. This was not tested yet.
# Tools to use
| Tool                  | Purpose                        |
| --------------------- | ------------------------------ |
| JUnit 5               | Writing Java tests             |
| Mockito               | Mocking dependencies           |
| AssertJ               | Writing readable assertions    |
| Spring Boot Test      | Spring application testing     |
| MockMvc               | Testing HTTP endpoints         |
| H2                    | Lightweight test database      |
| Vitest                | React/TypeScript tests         |
| React Testing Library | Testing React components       |
| Playwright            | Browser-based end-to-end tests |
# Backend testing
## file structure
Tests are stored in files like this:
```
src/test/java/
    service/
        TaskServiceTest.java
    repository/
        TaskRepositoryTest.java
    controller/
        TaskControllerTest.java
    security/
        SecurityIntegrationTest.java
    integration/
        TaskWorkflowTest.java
```

You don't need all these classes immediately. We'll build them incrementally.
## Test 1: Unit testing TaskService with Mockito
We test task creation in the `service/TaskServiceTest.java` script using Mockito ([[_Java_Code_Testing|link]]).

We test:
- what happens if the user doesn't exist (error handling)
- whether the result is correct - the title and status of the created task, from the output of the `createTask()` method (whitespaces from the requested title should be removed)
- whether we call different methods proper number of times when executing the `createTask()` method:
	- call `userRepository.findById` and `taskRepository.save` exactly once

We can also add a test for updating a nonexistent task.

We replace dependencies with mocks:
- `TaskRepository`    
- `UserRepository`    
- `ObjectMapper`    

This means we test the service's logic without starting Spring, accessing a database, or making HTTP requests.

There are three important concepts here:
- **Arrange:** prepare input data and mock behavior.    
- **Act:** execute the method being tested.    
- **Assert:** check the result and verify interactions.    

This is commonly called the AAA pattern.
## Test 2: Repository integration testing
The `TaskRepositoryTest.java` script uses `TestEntityManager` ([[Spring Data JPA Code Testing - Database interaction testing with `TestEntityManager`|link]]) to test querying the database using repositories methods:
```java
List<Task> findAllByUserIdOrderByIdAsc(Long userId);

Optional<Task> findByIdAndUserId(Long id, Long userId);
```

Tests to perform:
- save records in the database, then retrieve them and check:
	- number of found records is correct
	- retrieved task title is correct

This verifies:
- that Spring correctly interprets our method name and entity relationships
	- Spring Data needs to correctly interpret `UserId` as a reference to the ID of the associated user
- that the actual database query behaves as expected.
	- There might be problems involving entity mappings, foreign keys, column names, or relationships.
- that it returns only tasks belonging to the requested user
## Test 3: API testing with `MockMvc`
The `TaskControllerTest.java` script uses `MockMvc` ([[Spring MVC Code Testing - `MockMvc`|link]]) to test:
- a controller assigned to the endpoint `/api/tasks`
- Spring Security (e.g. filters ([[Java Spring Security - `SecurityFilterChain`|link]]))

What we test here:
- **Endpoint mapping:** Does `POST /api/tasks` invoke the intended controller?    
- **Authentication:** Does the endpoint reject unauthenticated requests?    
- **Business logic integration:** Does creating a task result in the expected initial state?    
- **Persistence:** Is the task actually saved in the database?    
- **API contract:** Does the endpoint return the expected HTTP status and JSON structure?    
- **Integration:** Do your controller, service, security, and repository work together correctly?

This starts the Spring application context, including your controllers, services, repositories and security configuration, but `MockMvc` sends requests without starting a real HTTP server.
## Test 4: Security testing
In the `TaskControllerTest.java` script we also test security:
- Try to get tasks without a JWT token - should return 401 Unauthorized
- User A tries to update/delete User B's task - should return 404 Not Found

We use for this tests:
- `getTasks_withoutToken_shouldReturn401`
- `deleteOtherUserTask_shouldReturn404NotFound`
# Frontend testing
In the `frontend/tests/TaskListTest.tsx` script we have have a test for the `TaskList` component.

It tests adding a task - related to the `onAdd` function which saves tasks in the database:
- when a task title is not provided, don't call the `onAdd` function
- When adding a task, remove white spaces and check that the `onAdd` function is called

We don't actually execute the real `onAdd` function and we don't save anything in the database, we use a mock function.
# End-to-end testing (optional)
For end-to-end testing we can use Playwright ([[JavaScript - Code Testing - Playwright|link]]).

Unlike the previous tests, this one interacts with our application through a browser.

A simple scenario:
1. Open the registration page.    
2. Register a new user.    
3. Verify that the application navigates to the task list.    
4. Create a task.    
5. Verify that it appears.    
6. Change its status to `done`.    
7. Delete it.    
8. Verify that it disappears.    

This tests the entire application, including React, HTTP communication, Spring Boot, authentication and the database.

For the above scenario, we could use such code:
```javascript
import { test, expect } from '@playwright/test';

test('user can register and manage tasks', async ({ page }) => {
    // 1. Open registration page
    await page.goto('http://localhost:3000/register');

    // 2. Register a new user
    await page.getByPlaceholder('Username').fill('testuser123');
    await page.getByPlaceholder('Email').fill('test123@example.com');
    await page.getByPlaceholder('Password').fill('Password123!');

    await page.getByRole('button', { name: 'Register' }).click();

    // 3. Verify navigation to task list
    await expect(page).toHaveURL(/tasks/);

    // 4. Create a task
    await page.getByPlaceholder('Enter a task...').fill('Buy groceries');
    await page.getByRole('button', { name: 'Add task' }).click();

    // 5. Verify that the task appears
    const task = page.getByText('Buy groceries');
    await expect(task).toBeVisible();

    // 6. Change its status to done
    // Assuming each task has a button to change its status
    await page.getByRole('button', { name: 'Mark as done' }).click();

    await expect(task).toHaveText(/done/i);

    // 7. Delete the task
    // Assuming each task has a Delete button
    await page.getByRole('button', { name: 'Delete' }).click();

    // 8. Verify that the task disappears
    await expect(task).not.toBeVisible();
});
```
# Dependencies and configuration needed for testing
To perform this testing, for Maven, your backend will need approximately these dependencies (assuming Spring Boot 3):
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>test</scope>
</dependency>
```

`spring-boot-starter-test` already includes JUnit 5, Mockito, AssertJ and Spring testing support.

For H2, create `src/test/resources/application-test.properties`:
```properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

spring.jpa.hibernate.ddl-auto=create-drop
```

Then activate it for integration tests:
```java
@ActiveProfiles("test")
```

For frontend tests, install:
```bash
npm install -D vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event
```

You will also need to configure Vitest in your Vite configuration.
