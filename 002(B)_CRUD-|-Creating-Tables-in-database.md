## Lecture Topic: Selecting Database & Creating a Table (Practical)

This lecture explains **how to select a database** and **create a table inside it** using SQL.

---

## Step 1: Point to a Database Using `USE`

Before creating tables, you must tell MySQL **which database to use**.

### Why is this Required?

* Multiple databases can exist
* MySQL needs to know **where to create the table**
* Without this, table creation may fail or go to the wrong database

### SQL Command

```sql
USE database_name;
```

### Example

```sql
USE database_test;
```

* After running this command:

  * All next SQL operations will apply to this database
* Output message confirms database is selected

---

## Important Note (Common Mistake)

* Many beginners try to create tables **without using `USE` command**
* Always select the database first

---

## Step 2: Plan the Table Structure

Example use case: **Employee information table**

Required details:

* Employee ID
* Employee Name
* Employee Age
* Employee Location

This is similar to designing column headers in Excel first.

---

## Step 3: Create Table – Basic Syntax

```sql
CREATE TABLE table_name (
  column_name datatype,
  column_name datatype
);
```

---

## Step 4: Create Employee Table (Example)

```sql
CREATE TABLE employee_info (
  name VARCHAR(20),
  id INT,
  location VARCHAR(20),
  age INT
);
```

---

## Explanation of Columns & Data Types

### VARCHAR

* Used for **string/text data**
* Stands for **Variable Characters**
* Length must be specified (e.g., VARCHAR(20))

### INT

* Used for **numeric values**
* Suitable for ID and Age

---

## Step 5: Execute the Query

* Select the query or keep cursor inside it
* Click **Execute / Run**
* Green tick mark indicates:

  * Table structure is created successfully

---

## What is Created at This Stage?

* Only the **table structure (outer structure)** is created
* Columns are defined
* No data is inserted yet

---

## What’s Next?

* View table structure
* Verify column names and data types
* Insert data into the table

These topics will be covered in the next lecture.
