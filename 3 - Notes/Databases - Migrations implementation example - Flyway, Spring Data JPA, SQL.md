Tags: [[_Databases]]
#Databases 

# 2. Flyway
Flyway is a database migration tool. It is independent of Spring and can work with different application frameworks and databases.

It supports PostgreSQL, MySQL, MariaDB, H2, SQL Server, Oracle, and other databases. Some database integrations require additional Flyway modules or specific editions.

Flyway can be used with:
- Spring Boot / Spring Framework.    
- Java applications without Spring.    
- Quarkus and Micronaut.    
- Other application environments through its CLI, APIs or integrations.    
- CI/CD pipelines independently of application startup.    
## 2.1 How Flyway tracks migrations
Flyway maintains a special database table: `flyway_schema_history`

It contains information about executed migrations, including:
- Migration version.    
- Description.    
- Execution timestamp.    
- Success or failure status.    
- Checksum of the migration file.    

Example:

|Version|Description|Status|
|---|---|---|
|1|Initial schema|Success|
|2|Add user email|Success|
|3|Add order status|Success|

Flyway uses this table to determine which migrations have already been applied.

If V1 and V2 have been executed, but V3 is new, Flyway executes only V3.
## 2.2 Migration file naming
Flyway uses a naming convention for versioned SQL migrations: `V<version>__<description>.sql`

Examples:
```
V1__initial_schema.sql
V2__add_user_email.sql
V3__add_order_status.sql
V4__create_order_items_table.sql
```

Important rules:
- `V` indicates a versioned migration.    
- Versions determine execution order.    
- Two underscores separate the version from the description.    
- Migrations are executed in version order.    
- Already-applied versioned migrations should not be modified.    

Flyway calculates checksums of migration files. Modifying an already-executed migration can cause a checksum validation error.

Instead, create a new migration to introduce additional changes.
# 3. Workflow: creating and executing migrations
The typical development workflow when using Spring Boot, Spring Data JPA and Flyway:
1. Create a new migration file containing SQL statements that modify the database schema or data.    
2. Update the corresponding JPA entity definitions to reflect the new database structure.    
3. Start the Java application.    
4. Spring Boot initializes the database connection and automatically starts Flyway.    
5. Flyway checks `flyway_schema_history` and identifies migrations that haven't been executed.  
6. Flyway executes the missing migrations in version order.    
7. Flyway records successful executions in `flyway_schema_history`.    
8. Hibernate initializes and validates the entity mappings against the database schema (when configured with `ddl-auto: validate`).    
9. The application finishes starting and can handle requests.    

**Important:** Creating a migration file does not itself modify the database. The migration is executed when Flyway is triggered.

The usual trigger in a Spring Boot application is application startup. Flyway does not continuously monitor migration files.
## Example: adding a column
Initially, the database contains:
```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    username VARCHAR(100) NOT NULL
);
```

We want to add an email column.

**Step 1: Create a migration**

`V2__add_user_email.sql`

```sql
ALTER TABLE users
ADD COLUMN email VARCHAR(255);
```

**Step 2: Update the JPA entity**

```java
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String username;

    private String email;
}
```

**Step 3: Start the application**

Spring Boot triggers Flyway, which executes V2 if it hasn't been applied before.

The database now contains the new column.

Hibernate validates that the entity mapping is compatible with the database.
## Responsibilities of each component

|Component|Responsibility|
|---|---|
|Flyway|Changes database schema and data through migrations|
|SQL migration files|Define exactly what changes should be made|
|JPA entities|Define how Java objects map to database tables|
|Hibernate|Implements ORM and can validate entity mappings against the database|
|Spring Boot|Automatically configures and triggers Flyway during application startup|

Flyway is responsible for schema changes. Hibernate should not independently modify the schema when using this approach.
# 4. Configuring Flyway with Spring Boot and Maven

## 4.1 Maven dependencies
Add the following dependencies to `pom.xml`:
```xml
<dependencies>

    <!-- Spring Data JPA -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- Flyway -->
    <dependency>
        <groupId>org.flywaydb</groupId>
        <artifactId>flyway-core</artifactId>
    </dependency>

    <!-- PostgreSQL support for Flyway -->
    <dependency>
        <groupId>org.flywaydb</groupId>
        <artifactId>flyway-database-postgresql</artifactId>
    </dependency>

    <!-- PostgreSQL JDBC driver -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <scope>runtime</scope>
    </dependency>

</dependencies>
```

Spring Boot's dependency management should manage compatible versions when using its parent POM or dependency BOM.

The PostgreSQL-specific Flyway module is required in modern Flyway versions.
## 4.2 application.yml
Configure the database connection and Flyway:
```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/application_db
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}

  flyway:
    enabled: true
    locations: classpath:db/migration

  jpa:
    hibernate:
      ddl-auto: validate
```

Important configuration properties:

|Property|Purpose|
|---|---|
|`spring.datasource.url`|Database connection URL|
|`spring.datasource.username`|Database username|
|`spring.datasource.password`|Database password|
|`spring.flyway.enabled`|Enables/disables Flyway|
|`spring.flyway.locations`|Locations containing migration files|
|`spring.jpa.hibernate.ddl-auto`|Controls Hibernate schema management|

`spring.flyway.enabled` defaults to `true` when Flyway is available and auto-configuration is active.

`ddl-auto: validate` means Hibernate checks whether the database schema is compatible with the JPA entities without modifying the schema.

Other Hibernate options:
- `none`: Hibernate does not manage or validate the schema.    
- `validate`: Checks compatibility.    
- `update`: Attempts to update the schema automatically.    
- `create`: Creates the schema.    
- `create-drop`: Creates the schema and drops it when the application stops.    

For an application using Flyway, `validate` is generally a good choice.
## 4.3 Project folder structure
Migration files should normally be placed in:

`src/main/resources/db/migration/`

Example:
```
src/
  main/
    java/
      com/example/application/
        entity/
          User.java
          Order.java
        repository/
          UserRepository.java
          OrderRepository.java
        service/
        controller/

    resources/
      application.yml
      db/
        migration/
          V1__initial_schema.sql
          V2__add_user_email.sql
          V3__create_orders_table.sql
          V4__add_order_status.sql
```

The default Flyway migration location is:

`classpath:db/migration`

The location can be changed through `spring.flyway.locations`.
## 4.4 When exactly does Flyway execute?
Spring Boot automatically configures Flyway when:
- Flyway dependencies are available.    
- Flyway is enabled.    
- A compatible DataSource is available.    

During application startup, Spring Boot initializes Flyway and executes pending migrations before the JPA EntityManagerFactory is initialized.

Conceptually:
```text
SpringApplication.run()
        |
        v
Initialize DataSource
        |
        v
Spring Boot Flyway auto-configuration
        |
        v
Flyway checks migration history
        |
        v
Execute pending migrations
        |
        v
Hibernate initializes and validates entities
        |
        v
Application starts
```

You generally do not need to call Flyway manually.

Under the hood, Flyway can be invoked programmatically:
```java
flyway.migrate();
```

It can also be executed independently using its Maven/Gradle plugins or CLI.

For example, the Maven plugin provides a migration goal:
```bash
mvn flyway:migrate
```

This can be useful when migrations are executed separately from application startup in a deployment pipeline.
# 5. Deployment challenges and database schema evolution
Database migrations become more complicated when an application is already deployed and running.

The database is shared between application instances, and changing its schema can affect application versions that are still running.
## 5.1 Multiple application instances and rolling deployments
Imagine an application running three instances:
```text
             Load Balancer
                   |
          -------------------
          |        |        |
        App 1    App 2    App 3
          |        |        |
          -------------------
                   |
                Database
```

All instances use the same database.

Suppose all three instances run version 1 of the application, which expects a database column called `users.username`.

You want to deploy version 2, which uses a new column called `users.login_name`.

During a rolling deployment, instances are updated gradually:
```text
Initial state:

App 1: V1
App 2: V1
App 3: V1
Database: Old schema
```

After updating the first instance:
```text
App 1: V2
App 2: V1
App 3: V1
Database: New schema
```

Now two application versions coexist.

If V2 renames `username` to `login_name` immediately, the old instances still expect `username` and will fail.

The database must therefore remain compatible with both application versions during the transition.

This is the motivation behind backward-compatible database changes and expand-and-contract migrations.
## 5.2 How Flyway behaves with multiple instances
If every application instance starts with Flyway enabled, multiple instances might attempt to run migrations during deployment.

Flyway uses database-level locking to coordinate migration execution and prevent concurrent migration operations from being applied simultaneously.

However, this does not solve application compatibility problems.

Even if Flyway successfully applies a migration, old application instances can still fail if the migration removes or changes something they depend on.

In larger deployments, a common approach is:
1. Run migrations as a separate deployment job.    
2. Wait for successful completion.    
3. Deploy or update application instances.    

This separates database migration execution from application instance startup.
# 6. Expand-and-contract migrations
Expand-and-contract is a strategy for making database schema changes without breaking application versions that are still running.

The principle:

**First introduce a backward-compatible schema change, then update application code, and only afterwards remove the old schema elements.**

It is especially useful for:
- Multiple application instances.    
- Rolling deployments.    
- Blue-green deployments.    
- Microservices sharing a database.    
- Zero-downtime deployments.    
## Example: renaming a database column
Suppose we want to rename:

`users.username` → `users.login_name`

We have application V1 using `username` and want to deploy V2 using `login_name`.
### Phase 1: Expand the database schema
Add the new column without removing the old one.

Migration:

`V2__add_login_name.sql`
```sql
ALTER TABLE users
ADD COLUMN login_name VARCHAR(100);
```

The database now contains both columns:
```text
users
  id
  username
  login_name
```

Both old and new application versions can still operate, provided the old column remains available and the new application handles the transition.
### Phase 2: Migrate existing data
Copy the existing values:
```sql
UPDATE users
SET login_name = username;
```

For large tables, this should generally be performed in batches to avoid long-running transactions and excessive database load.
### Phase 3: Deploy backward-compatible application code
Deploy code that uses the new column.

During the transition, old application instances might still write to `username`, while new instances write to `login_name`.

Possible approaches:
- Temporarily write to both columns from application code.    
- Use a database trigger to synchronize the columns.    
- Use a compatibility layer that reads and writes both columns.    

The chosen approach must ensure that data stays synchronized while old and new application versions coexist.

After all old instances have been replaced, the application can stop using the old column.
### Phase 4: Contract the database schema
Once no application code depends on `username`, remove it:

`V3__remove_username.sql`
```sql
ALTER TABLE users
DROP COLUMN username;
```

The database now contains only `login_name`.
## Expand-and-contract summary
```text
1. EXPAND
   Add the new column.
   Keep the old column.

2. MIGRATE DATA
   Copy existing data to the new column.

3. DEPLOY
   Deploy compatible application versions.
   Synchronize writes during the transition.

4. CONTRACT
   Wait until old application versions are gone.
   Remove the old column.
```

**Important:** Expand-and-contract is not limited to renaming columns. It also applies to removing columns, changing data types, restructuring tables and other potentially incompatible schema changes.
# 7. Rolling back deployments and database migrations
Rolling back an application deployment is not necessarily the same as rolling back a database migration.

For example:
1. Application V1 uses `users.username`.    
2. Migration V2 adds `users.login_name`.    
3. Application V2 starts using `login_name`.    
4. Application V2 has a bug, so you roll back to application V1.    

The database might still contain both columns.

This is fine if V1 can still operate with the new schema.

However, problems arise when migrations are destructive.
## 7.1 Why database rollback can be difficult
Consider this migration:
```sql
ALTER TABLE users
DROP COLUMN username;
```

The column and its data are deleted.

Even if you execute a reverse migration:
```sql
ALTER TABLE users
ADD COLUMN username VARCHAR(100);
```

The old data cannot be recovered automatically.

The new column would be empty unless its contents can be reconstructed from another source.

Other potentially destructive operations:
- Dropping a table.    
- Deleting records.    
- Truncating a table.    
- Changing a column type and losing precision.    
- Merging records.    
- Removing unique or identifying information.    

Some database operations are reversible at the schema level but not at the data level.
## 7.2 Practical rollback strategies
**Strategy A: Keep database changes backward-compatible**

Prefer migrations that add new structures without immediately removing old ones.

This allows application code to be rolled back while keeping the database schema unchanged.

**Strategy B: Use forward fixes**

Instead of reversing a migration, create another migration that fixes the problem.

For example, if V3 introduced an incorrect column:
```sql
-- V4__fix_priority_column.sql

ALTER TABLE tasks
ALTER COLUMN priority SET DEFAULT 0;
```

This preserves migration history and avoids rewriting already-applied migrations.

**Strategy C: Database backups**

Create backups before risky migrations.

If data is lost or corrupted, restore the database or recover the required data from a backup.

**Strategy D: Point-in-time recovery**

PostgreSQL supports point-in-time recovery (PITR) using base backups and archived write-ahead logs (WAL).

This allows recovery to a particular point in time, subject to the backup and WAL retention configuration.
## 7.3 Flyway rollback behavior
Flyway's standard versioned SQL migrations are forward-only.

Its Undo migrations are available in certain Flyway editions, but they are not a substitute for backups and careful migration design.

In general:
- Do not modify migrations that have already been applied.    
- Do not assume migrations can always be reversed.    
- Prefer forward fixes.    
- Keep application rollbacks possible through backward-compatible schema changes.    
# 8. Additional database migration practices
## 8.1 Database backups
Before performing risky schema changes or data migrations, ensure that a recoverable backup exists.

Backups protect against:
- Accidental data deletion.    
- Failed data transformations.    
- Incorrect migrations.    
- Application bugs that corrupt data.    
- Database failures.    

For PostgreSQL, common backup approaches include:
- `pg_dump`: logical backup of database contents and schema.    
- `pg_basebackup`: physical base backup.    
- WAL archiving: supports point-in-time recovery.    

A backup is useful only if it can actually be restored. Regularly test the restoration process.

For production systems, backup strategy should consider recovery time objectives (RTO) and recovery point objectives (RPO).
## 8.2 Data migrations
A schema migration changes database structure.

A data migration transforms existing records.

Examples:
- Moving data from one column to another.    
- Changing a status representation.    
- Splitting one table into two.    
- Converting old values to a new format.    
- Populating a newly introduced column based on existing data.    

Example:

Initially, users have a `full_name` column:
```text
full_name
----------
John Smith
Jane Brown
```

You want to introduce `first_name` and `last_name`.

Migration:
```sql
ALTER TABLE users
ADD COLUMN first_name VARCHAR(100),
ADD COLUMN last_name VARCHAR(100);
```

Then transform existing data:
```sql
UPDATE users
SET
    first_name = split_part(full_name, ' ', 1),
    last_name = substring(full_name FROM position(' ' IN full_name) + 1);
```

This example assumes a simple name format. Real-world transformations might require more sophisticated handling.

**Important considerations:**
- Data transformations can be expensive on large tables.    
- Large updates can lock rows and generate substantial WAL.    
- Some transformations are not easily reversible.    
- Consider batching large updates.    
- Consider whether the transformation should be performed by SQL or application code.    
- Validate transformed data before removing the old columns.    

For very large migrations, it can be better to separate the schema change from the data backfill and execute the backfill as a controlled, resumable job.
## 8.3 Indexes
Indexes improve database query performance by reducing the amount of data PostgreSQL needs to scan.

For example, an application frequently retrieves orders belonging to a particular user:
```sql
SELECT *
FROM orders
WHERE user_id = 123;
```

An index can help:
```sql
CREATE INDEX idx_orders_user_id
ON orders(user_id);
```

Indexes are often introduced through migrations.

Important considerations:
- Indexes consume additional storage.    
- Indexes slow down some write operations because they must be maintained.    
- Not every column needs an index.    
- Indexes should be designed around actual query patterns.    
- Composite indexes can help queries filtering on multiple columns.    
### Creating indexes without blocking normal writes
For large PostgreSQL tables, creating an index can interfere with normal database operations.

PostgreSQL supports:
```sql
CREATE INDEX CONCURRENTLY idx_orders_user_id
ON orders(user_id);
```

This allows normal INSERT, UPDATE and DELETE operations to continue during index creation, although it takes longer and has additional operational considerations.

**Flyway consideration:** `CREATE INDEX CONCURRENTLY` cannot run inside a transaction block. For PostgreSQL, configure the corresponding migration as non-transactional using Flyway's supported migration configuration.
## 8.4 Constraints
Constraints enforce data integrity at the database level.

Common examples:

**NOT NULL**
```sql
ALTER TABLE users
ALTER COLUMN email SET NOT NULL;
```

Ensures that the column cannot contain NULL.

**UNIQUE**
```sql
ALTER TABLE users
ADD CONSTRAINT uq_users_email UNIQUE(email);
```

Ensures that email values are unique.

**FOREIGN KEY**
```sql
ALTER TABLE orders
ADD CONSTRAINT fk_orders_users
FOREIGN KEY (user_id)
REFERENCES users(id);
```

Ensures that every referenced user exists.

**CHECK**
```sql
ALTER TABLE orders
ADD CONSTRAINT chk_order_amount
CHECK (amount >= 0);
```

Ensures that order amounts are non-negative.

Constraints protect data integrity even if application code contains bugs or data is modified outside the application.
### Adding constraints to existing tables
Before introducing a constraint, check whether existing data satisfies it.

For example, adding `NOT NULL` will fail if the column already contains NULL values.

A safer workflow might be:
1. Add the column as nullable.    
2. Populate existing records.    
3. Ensure new application code always supplies a value.    
4. Validate that no NULL values remain.    
5. Add the NOT NULL constraint.    

For large PostgreSQL tables, `NOT VALID` can be useful for adding certain CHECK and FOREIGN KEY constraints without immediately validating all existing rows. They can then be validated separately using `VALIDATE CONSTRAINT`.
## 8.5 Migration testing
Migrations should be tested just like application code.

Useful scenarios:
- Starting with an empty database and applying all migrations.    
- Upgrading an existing database containing real-looking data.    
- Checking whether existing records remain correct.    
- Verifying constraints and indexes.    
- Testing application compatibility after migrations.    
- Testing migrations against the same database engine used in production.    

For PostgreSQL applications, Testcontainers can be used to start temporary PostgreSQL instances during automated tests.

This is generally more reliable than using H2 as a substitute because PostgreSQL and H2 differ in SQL behavior, data types, constraints and database-specific features.
## 8.6 Migration execution in CI/CD
For larger applications, migrations are often executed independently of application startup.

Example deployment pipeline:
```text
Build application
       |
       v
Run automated tests
       |
       v
Build application artifact
       |
       v
Run database migration job
       |
       v
Verify migration success
       |
       v
Deploy new application instances
       |
       v
Health checks
       |
       v
Deployment complete
```

Benefits:
- Database migrations have a dedicated deployment step.    
- Migration failures can stop deployment before new application instances are started.    
- Only one controlled migration job is responsible for applying changes.    
- Application instances don't all need to execute migrations at startup.    

This is especially useful for applications with multiple instances or more complex deployment strategies.
# 9. Important concepts to remember

|Concept|Meaning|
|---|---|
|Database migration|A versioned change to database schema or data|
|Schema evolution|The process of changing database structure over time|
|Flyway|Tool that executes and tracks database migrations|
|Migration history|Record of previously executed migrations|
|Versioned migration|An ordered migration executed once|
|Schema migration|Changes tables, columns, indexes, constraints, etc.|
|Data migration|Transforms existing database records|
|Backward compatibility|New database schema remains compatible with older application versions|
|Expand-and-contract|Introduce new schema, migrate application usage, then remove old schema|
|Rolling deployment|Gradually replace application instances with a new version|
|Forward fix|Correct a previous change using a new migration|
|Point-in-time recovery|Restore a database to a particular point in time|
|Migration job|Separate deployment step that executes migrations|
# 10. Practical recommendations
For ordinary backend applications using Spring Boot, Spring Data JPA and PostgreSQL:
1. Use Flyway for all database schema changes.    
2. Keep migration files in version control.    
3. Never modify migrations that have already been applied.    
4. Use `spring.jpa.hibernate.ddl-auto: validate` instead of Hibernate automatic schema updates.    
5. Test migrations against PostgreSQL.    
6. Keep application and database changes backward-compatible when possible.    
7. Use expand-and-contract for potentially breaking schema changes.    
8. Maintain database backups and test recovery procedures.    
9. Treat large data migrations as separate operational tasks when necessary.    
10. Use a dedicated migration job in CI/CD when deployment complexity justifies it.    

**The most important principle:** The database schema is part of your application's interface. Changing it can affect every running application instance that depends on it. Therefore, database changes should be versioned, tested and deployed with the same care as application code.