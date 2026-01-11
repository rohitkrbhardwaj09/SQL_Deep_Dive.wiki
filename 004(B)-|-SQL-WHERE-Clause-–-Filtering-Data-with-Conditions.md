# SQL WHERE Clause – Complete Guide with Examples

## Table of Contents
1. Introduction to WHERE Clause
2. Employee Table Structure and Sample Data
3. Basic WHERE Clause
4. WHERE with AND Operator
5. WHERE with OR Operator
6. Mixing AND & OR with Brackets
7. IN Operator
8. BETWEEN and NOT BETWEEN Operators
9. Key Takeaways

---

## 1. Introduction to WHERE Clause

- `SELECT` fetches data from tables
- `WHERE` filters data based on conditions
- Used when only **specific rows** are needed

---

## 2. Employee Table Structure and Sample Data

### Table: employee_info

| Column Name | Data Type | Description |
|-----------|-----------|-------------|
| id | INT | Employee ID |
| name | VARCHAR | Employee Name |
| age | INT | Employee Age |
| location | VARCHAR | Employee Location |

### Sample Data

| id | name | age | location |
|----|------|-----|----------|
| 1 | Ram | 22 | New York |
| 2 | Sam | 25 | Florida |
| 3 | Tam | 24 | Florida |
| 4 | Nam | 21 | Charlotte |

> This table is used for all queries below.

---

## 3. Basic WHERE Clause

### Query
```sql
SELECT name
FROM employee_info
WHERE location = 'New York';
```
✔ Returns names of employees from New York

---

## 4. WHERE with AND Operator

### Scenario
- Location must be New York
- Age must be greater than 23

### Query
```sql
SELECT name
FROM employee_info
WHERE location = 'New York' AND age > 23;
```
✔ Both conditions must be true

### Example Result
- Returns nothing because Ram is 22

---

## 5. WHERE with OR Operator

### Scenario
- Employees from Florida **and** age < 23
- **OR** employees from Charlotte

### Query
```sql
SELECT name
FROM employee_info
WHERE (location = 'Florida' AND age < 23) OR location = 'Charlotte';
```
✔ Returns employees matching any one condition

---

## 6. Mixing AND & OR with Brackets

### Key Notes
- Always use brackets `()` when mixing AND and OR
- Ensures correct execution order

### Example
```sql
SELECT name
FROM employee_info
WHERE (id = 1 AND location = 'Florida') OR location = 'Charlotte';
```
✔ Returns employees satisfying any grouped condition

---

## 7. IN Operator (Simplify Multiple OR Conditions)

### Numeric Example
```sql
SELECT name
FROM employee_info
WHERE age IN (23, 24, 25);
```
✔ Matches ages 23, 24, or 25

### String Example
```sql
SELECT name
FROM employee_info
WHERE location IN ('Florida', 'New York');
```
✔ Matches either location

---

## 8. BETWEEN and NOT BETWEEN Operators

### BETWEEN Example (Range)
```sql
SELECT name
FROM employee_info
WHERE age BETWEEN 21 AND 25;
```
✔ Returns employees with age 21, 22, 23, 24, or 25

### BETWEEN for ID Range
```sql
SELECT name
FROM employee_info
WHERE id BETWEEN 1 AND 1000;
```

### Less Than Using BETWEEN Alternative
```sql
SELECT name
FROM employee_info
WHERE age BETWEEN 0 AND 25;
```

### NOT BETWEEN Example (Excluding Range)
```sql
SELECT name
FROM employee_info
WHERE age NOT BETWEEN 25 AND 100;
```
✔ Returns employees whose age is outside 25–100

---

## 9. Key Takeaways

- `WHERE` filters rows based on conditions
- `AND` requires **all conditions** to be true
- `OR` requires **any one condition** to be true
- Use **brackets** for clarity when combining AND & OR
- `IN` simplifies multiple value checks (numbers/strings)
- `BETWEEN` is efficient for ranges
- `NOT BETWEEN` excludes a range and cannot easily be replaced with other queries

---

This complet