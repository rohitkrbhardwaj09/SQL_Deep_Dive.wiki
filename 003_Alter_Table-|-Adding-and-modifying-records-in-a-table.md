## Lecture Topic: Adding and Modifying Records (Table Structure)

This lecture explains **how to change an existing table structure** by:

* Adding a new column
* Modifying an existing column

These operations are important from both **SQL learning** and **database testing** perspectives.

---

## SQL and Database Testing – Relationship

* SQL is used to **query and modify data** in a database
* Database testing uses SQL to:

  * Verify data correctness
  * Validate structure changes
* Both are **closely interlinked**

---

## Scenario: Adding a New Column

Requirement:

* Add a new column **`gender`** to the existing `employee_info` table

This is a common task for a **database tester** or **DB admin**.

---

## Step 1: Use `ALTER TABLE` to Add a Column

### Syntax

```sql
ALTER TABLE table_name
ADD column_name datatype;
```

---

### Example: Add Gender Column

```sql
ALTER TABLE employee_info
ADD gender VARCHAR(10);
```

### Explanation

* `ALTER TABLE` → Used to change table structure
* `ADD` → Adds a new column
* `gender` → New column name
* `VARCHAR(10)` → Data type

---

## Execution Result

* Output shows: **0 rows affected**
* This is expected because:

  * Adding a column does **not change row count**

---

## Step 2: Verify Column Addition

Use `DESCRIBE` to check updated table structure:

```sql
DESCRIBE employee_info;
```

* New column `gender` will appear in the schema

---

## Scenario: Modifying an Existing Column

New requirement:

* `VARCHAR(10)` is not sufficient
* Standard requires `VARCHAR(20)`

So we need to **modify** the column.

---

## Step 3: Modify Column Using `ALTER TABLE`

### Syntax

```sql
ALTER TABLE table_name
MODIFY column_name new_datatype;
```

---

### Example: Modify Gender Column Length

```sql
ALTER TABLE employee_info
MODIFY gender VARCHAR(20);
```

### Explanation

* `MODIFY` → Changes column definition
* Column name remains the same
* Only data type/size is changed

---

## Verification

```sql
DESCRIBE employee_info;
```

* `gender` column now shows `VARCHAR(20)`

---

## Key Takeaways

* Use `ALTER TABLE` to change table structure
* `ADD` → Add new column
* `MODIFY` → Change existing column definition
* `DESCRIBE` → Always verify schema changes
* Structural changes do not affect row count

---

## What’s Next?

* Dropping a column from a table
* Deleting table data vs deleting structure
* More database testing scenarios
