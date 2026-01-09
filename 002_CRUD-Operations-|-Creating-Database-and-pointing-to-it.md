## Lecture Topic: Creating a Database Using SQL (Practical)

In this lecture, we start **practical SQL commands** by creating a database.

---

## Why Do We Create a Database First?

* A database is like **land**
* Tables are like **buildings** built on that land
* So, **database must be created before tables**

---

## Step 1: Open SQL Editor

* Use an SQL tool (like MySQL Workbench)
* The editor allows you to:

  * Type SQL commands
  * Get auto-suggestions while typing

---

## Step 2: SQL Command to Create a Database

### Basic Syntax

```sql
CREATE DATABASE database_name;
```

---

## Example: Creating a Database

```sql
CREATE DATABASE database_test;
```

### Important Points

* `CREATE DATABASE` → SQL keyword to create a database
* `database_test` → Name of the database
* `;` (semicolon) → Ends the SQL command

---

## Step 3: Execute the Query

* Click on **Execute / Run** button in SQL editor
* If no query is selected:

  * Entire script will be executed
* If a specific query is selected:

  * Only selected query will run

---

## Step 4: Verify Database Creation

* Check the **output/log section**
* Green tick or message like:

  * *1 row affected*
  * *Query OK*
* Refresh database list
* Newly created database should appear

---

## Adding Comments for Reference

* Comments help understand the code later

```sql
-- Creating database
CREATE DATABASE database_test;
```

---

## What We Are NOT Covering Here

* Dropping / deleting a database
* Destructive commands

These topics will be covered later in the course.

---

## What’s Next?

* Creating tables inside the database
* Inserting data into tables
* Writing SQL queries to retrieve data

This lecture completes **database creation** using SQL.
