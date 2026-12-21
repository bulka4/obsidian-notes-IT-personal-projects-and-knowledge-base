Tags: [[_Java]] [[__Programming_languages]] [[_Java_Code_Testing]]
#Java #ProgrammingLanguages #JavaCodeTesting 

# Introduction
`TestEntityManager` is a **testing utility provided by Spring Boot** that makes it easier to interact with a real test database in JPA tests.

It's a simplified wrapper around JPA's standard `EntityManager`.

You can use it to:
- `persist(entity)` – save a new entity.
- `find(Entity.class, id)` – retrieve an entity by ID.
- `remove(entity)` – delete an entity.
- `flush()` – synchronize pending changes with the database.
- `clear()` – clear the persistence context (forget currently managed entities).
# Why use it?
To prepare test data and interact with the real database without having to go through your application services or repositories.

For example, you can use it to insert test users and tasks, then test whether your `TaskRepository` retrieves them correctly.
# `persist()`
For example:
```java
AppUser user1 = new AppUser("a@test.com", "hash");

entityManager.persist(user1);
```

The `persist()` method:
- saves an object (representing a table record (entity)) in a persistence context - a collection of entities (records) currently managed by the `EntityManager` class from Spring JPA.
- it doesn't save data in the database immediately
- objects from a persistence context can be saved in the database later using the `flush()` method
## Table corresponding to the object from a persistence context
The `entityManager.persist(user)` method knows which table the `user` argument corresponds to because `user` is an object of the class where we define which table it corresponds to:
```java
@Entity
@Table(name = "app_user")
public class AppUser {
	 @Id
    @GeneratedValue
    private Long id;

    private String email;
}
```
# `flush()`
The `flush()` method synchronizes the persistence context with the database - makes sure that records in the database table corresponding to records from the persistence context looks the same.

For example, it makes Hibernate execute the pending SQL INSERT statements.

Conceptually:
```sql
INSERT INTO app_user ...
INSERT INTO app_user ...
INSERT INTO task ...
INSERT INTO task ...
```
# `clear()`
Removes all entities from the current persistence context.

This means that JPA no longer keeps references to the entities it was managing.

Why is this useful?

Imagine that you insert a task and then immediately query it.

Without clearing the persistence context, Hibernate might return an entity that it already has in memory.

By calling `clear()`, you make sure that the subsequent repository query needs to retrieve the entities from the database rather than relying on already-managed objects.

This makes the test more realistic.
# Example
```java
@DataJpaTest
class TaskRepositoryTest {

    @Autowired
    private TaskRepository taskRepository;

    @Autowired
    private TestEntityManager entityManager;

    @Test
    void findAllByUserId_shouldReturnOnlyTasksOfThatUser() {
        // prepare test objects (entities representing table records)
        AppUser user1 = new AppUser("a@test.com", "hash");
        AppUser user2 = new AppUser("b@test.com", "hash");

        Task task1 = new Task("Task A", TaskStatus.todo, user1);
        Task task2 = new Task("Task A", TaskStatus.todo, user2);

        // Add objects to the persistence context so that Spring JPA manages them
        // (they are not inserted into the database yet)
        entityManager.persist(user1);
        entityManager.persist(user2);

        entityManager.persist(task1);
        entityManager.persist(task2);

        // Insert records into the database tables
        entityManager.flush();
        // Remove objects from the persistence context (so that when we want to 
        // retrieve those records using 
        // `taskRepository.findAllByUserIdOrderByIdAsc`, we need to 
        // retrieve them from the database, not from the persistence context 
        // (memory))
        entityManager.clear();

        // Act
        List<Task> result =
            taskRepository.findAllByUserIdOrderByIdAsc(user1.getId());

        // Assert
        assertEquals(1, result.size());
        assertEquals("Task A", result.get(0).getTitle());
    }
}
```
# Questions
- how does one entityManager work with two tables - repositories?
- 