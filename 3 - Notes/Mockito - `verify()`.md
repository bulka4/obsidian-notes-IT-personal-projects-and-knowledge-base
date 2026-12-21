Tags: [[_Java]] [[__Programming_languages]] [[_Java_Code_Testing]]
#Java #ProgrammingLanguages #JavaCodeTesting 

# Introduction
The `verify()` method checks how many times a particular method was called on a mock when we were executing some code previously.

For example:
```java
TaskDtos.TaskResponse result = taskService.createTask(request, currentUser);

verify(userRepository).findById(1L);
```

Means:
>Verify that `findById(1L)` was called on `userRepository` exactly once when executing `taskService.createTask` method.

And:
```java
verify(taskRepository).save(any(Task.class));
```

Means:
>Verify that `save()` was called (at least once) with an object of type `Task`.

We can also verify that a method was never called:
```java
verify(taskRepository, never()).save(any(Task.class));
```

Or that it was called exactly twice:
```java
verify(taskRepository, times(2)).save(any(Task.class));
```
# Example
For example, we might create a test like this:
```java
@ExtendWith(MockitoExtension.class)
class TaskServiceTest {

    @Mock
    private TaskRepository taskRepository;

    @Mock
    private UserRepository userRepository;

    @Mock
    private ObjectMapper objectMapper;

    @InjectMocks
    private TaskService taskService;

    @Test
    void createTask_shouldSaveTaskAndReturnResponse() {
        // Arrange: prepare test data
        AppUser user = new AppUser("test@example.com", "hashedPassword");

        AuthenticatedUser currentUser =
            new AuthenticatedUser(1L, "test@example.com");

        TaskDtos.CreateTaskRequest request =
            new TaskDtos.CreateTaskRequest("  Buy groceries  ");

		// define what value to return when calling `userRepository.findById()`
		// and `taskRepository.save()`
        when(userRepository.findById(1L))
            .thenReturn(Optional.of(user));

        when(taskRepository.save(any(Task.class)))
            .thenAnswer(invocation -> invocation.getArgument(0));

        // Act: execute the method
        TaskDtos.TaskResponse result =
            taskService.createTask(request, currentUser);

        // Assert: verify the result
        assertEquals("Buy groceries", result.title());
        assertEquals(TaskStatus.todo, result.status());

        // Verify that userRepository.findById and taskRepository.save were used
        // exactly once
        verify(userRepository).findById(1L);
        verify(taskRepository, times(1)).save(any(Task.class));
    }
}
```
