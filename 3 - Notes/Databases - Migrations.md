Tags: [[_Databases]]
#Databases 

# Introduction
Database migrations are a way to manage and track changes to a database schema over time.

Instead of manually changing the database, you create migration files that describe changes and use special tools that apply those changes using those files.
# Why migration history is useful
This is useful when we change our app and change the database. When we develop a new version of the app, we need to change the database on our local machine where we develop the code, and then we need to apply the same changes in other environments (dev and prod) where we will deploy the new code.

Other benefits:
- Decide which migrations to run - When user wants to perform migrations, a migration tool checks in the history which migrations have not been performed yet and performs only those 
	- If it tries to perform a migration that was already performed, e.g. create a table which already exists, it would through an error
- Roll back changes - undo certain migrations
- Collaboration between developers - make sure everyone applies changes in the correct order
# SQL databases
[[SQL databases - Migrations]]
# Implementation examples
1. [[Databases - Migrations implementation example - Flyway, Spring Data JPA, SQL]]