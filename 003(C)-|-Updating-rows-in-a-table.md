## Lecture Topic: Updating Data in a Table (UPDATE Command)

This lecture focuses on **updating data inside a table**, not changing the table structure.

---

## Important Distinction (Concept Clarity)

* **ALTER** → Used to update **table structure (schema)**
* **UPDATE** → Used to update **data inside table rows**

This is a very common and confusing area, so remember this difference clearly.

---

## Purpose of UPDATE Command

* Modify existing values in a table
* Used when column already exists
* Commonly used by:

  * Database Testers
  * DB Administrators

---

## Basic Syntax of UPDATE

```sql
UPDATE table_name
SET column_name = value
WHERE condition;
```

---

## Example Scenario

* Table: `employee_info`
* Column to update: `gender`
* Requirement: Update gender for specific employees

---

## Example 1: Updating Without WHERE (⚠️ Dangerous)

```sql
UPDATE employee_info
SET gender = 'male';
```

### What Happens?

* Updates **ALL rows** in the table
* Every employee’s gender becomes `male`
* ❌ Not recommended unless intentional

---

## Example 2: Updating With WHERE Condition (Correct Way)

### Requirement

* Set gender as **female** only for employee named **Sam**

```sql
UPDATE employee_info
SET gender = 'female'
WHERE name = 'Sam';
```

### Explanation

* `WHERE` filters the row
* Only matching record is updated
* Other rows remain unchanged

---

## Why WHERE Clause Is Important

* Without `WHERE` → All records get updated
* With `WHERE` → Only specific rows are updated
* Always **verify condition before executing UPDATE**

---

## Safe Update Mode Issue (MySQL Workbench)

You may face this error:

> You are using safe update mode...

### Solution Steps

1. Go to **Edit → Preferences**
2. Select **SQL Editor**
3. Uncheck **Safe Updates**
4. Click **OK**
5. Reconnect to server:

   ```sql
   Query → Reconnect to Server
   ```

---

## Example 3: Updating Multiple Rows

### Requirement

* Set `male` for all employees except Sam

```sql
UPDATE employee_info
SET gender = 'male'
WHERE name <> 'Sam';
```

---

## Verification

```sql
SELECT name, gender FROM employee_info;
```

* Confirms updated values
* Always verify after UPDATE

---

## Key Takeaways

* `UPDATE` modifies **data**, not structure
* `WHERE` clause is critical
* Missing `WHERE` can cause data corruption
* Safe update mode may block updates
* Always use `SELECT` to verify results

---

## End of Lecture

You are now clear about:

* Updating single row
* Updating multiple rows
* Difference between schema-level and data-level changes
