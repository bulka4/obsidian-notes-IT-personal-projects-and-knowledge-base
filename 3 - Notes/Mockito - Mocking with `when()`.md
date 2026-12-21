Tags: [[_Java]] [[__Programming_languages]] [[_Java_Code_Testing]]
#Java #ProgrammingLanguages #JavaCodeTesting 

# Introduction
The `when(f).thenReturn()` and `.thenAnswer()` methods are used to define what to return when calling some method `f`. 

When we use later in code the `f` method, it is not executed but instead it only returns the value defined using `when()`.

This is called stubbing: configuring how a mock responds to method calls.
# `thenReturn()`
For example:
```java
AppUser user = new AppUser("test@example.com", "hashedPassword");

when(userRepository.findById(1L))
    .thenReturn(Optional.of(user));
```

this means - next time we use the `userRepository.findById()` function, then instead of executing the real `findById()` method, just return the `Optional.of(user)` value. Here 1L is the `long` variable type, indicating what type of variable is used as the argument.

The `userRepository.findById()` function looks for a user in a database.

So for example in this code:
```java
when(userRepository.findById(1L))
    .thenReturn(Optional.of(user));
    
userRepository.findById(some_id);
```

the `userRepository.findById(some_id)` will not run the real `findById()` method but it will only return the `Optional.of(user)` value for any argument `some_id` of type 1L (i.e. `long`).
# `thenAnswer()`
How two methods differ:
- `thenReturn()` - returns a static, predefined value
- `thenAnswer()` - runs a function (different then in `when()`) to calculate a value to return

`thenAnswer()` example:
```java
when(taskRepository.save(any(Task.class)))
    .thenAnswer(invocation -> invocation.getArgument(0));
```
# `any(Task.class)`
This is a Mockito matcher. It means that the stub applies when `save()` receives any object of type `Task`.
# `Optional.of(user)`
- `Optional.of()` creates an `Optional` object ([[Java - Optional class|link]]) representing a value that exists.
- `Optional.empty()` creates an `Optional` object representing a value that doesn't exists.

For example, if `user` is an object of the `AppUser` class, then `Optional.of(user)` returns `Optional<AppUser>` variable:
```java
Optional<AppUser> user1 = Optional.of(user);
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
