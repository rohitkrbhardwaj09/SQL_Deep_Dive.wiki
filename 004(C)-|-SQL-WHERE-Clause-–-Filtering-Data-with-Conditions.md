# SQL WHERE Clause – Filtering Data with Conditions

## Lecture Title
**Using WHERE with AND & OR Operators**

---

## 1. Why WHERE Clause Is Needed

- `SELECT` fetches data
- `WHERE` filters data based on conditions
- Used when you need **specific records**, not all rows

---

## 2. Table Structure and Sample Data (For Better Understanding)

### employee_info Table Structure

| Column Name | Data Type | Description |
|-----------|-----------|-------------|
| id | INT | Employee ID |
| name | VARCHAR | Employee Name |
| age | INT | Employee Age |
| location | VARCHAR | Employee Location |

---

### Sample Data Used in Examples

| id | name | age | location |
|----|------|-----|----------|
| 1 | Ram | 22 | New York |
| 2 | Sam | 25 | Florida |
| 3 | Tam | 24 | Florida |
| 4 | Nam | 21 | Charlotte |

> ⚠️ This sample data is used in all the queries below to explain `WHERE`, `AND`, and `OR` clearly.

---

## 3. Basic WHERE Clause

### Question
Get employee names who are from **New York**.

### Query
```sql
SELECT name
FROM employee_info
WHERE location = 'New York';
```

✔ Filters rows where location is New York and displays names only

---

## 3. WHERE with AND Operator

### Scenario
Get employee names:
- Location should be **New York**
- Age should be **greater than 23**

### Query
```sql
SELECT name
FROM employee_info
WHERE location = 'New York'
AND age > 23;
```

### Explanation
- `AND` means **both conditions must be true**
- If even one condition fails, row is not selected

---

### Why No Output?
- Only employee in New York has age = 22
- Condition `age > 23` fails
- Result → **No rows returned**

---

### Modified Condition
```sql
SELECT name
FROM employee_info
WHERE location = 'New York'
AND age > 13;
```

✔ Now record matches and output is returned

---

## 4. WHERE with OR Operator

### Scenario
Get employee names:
- From **Florida** and age **less than 23**
- **OR** from **Charlotte** (location only)

---

### Query
```sql
SELECT name
FROM employee_info
WHERE (location = 'Florida' AND age < 23)
OR location = 'Charlotte';
```

---

### Explanation
- `AND` → both conditions must match
- `OR` → either condition can match
- Brackets control **priority of execution**

---

## 5. Understanding the Result

- Florida employees:
  - Age must be less than 23
- If no Florida employee matches
- SQL checks second condition:
  - Location = Charlotte

✔ Employee from Charlotte is selected

---

## 6. AND vs OR (Important Interview Topic)

| Operator | Meaning |
|--------|--------|
| AND | All conditions must be true |
| OR | Any one condition can be true |

---

## 7. Best Practice for Writing Queries

- Read the question carefully
- Break it into **small conditions**
- Convert each condition into SQL
- Use brackets `()` for clarity

---

## 8. Key Takeaways

- `WHERE` filters rows
- `AND` applies **multiple mandatory conditions**
- `OR` applies **optional conditions**
- Brackets improve readability and accuracy

---

➡️ Next Topic: **Comparison Operators (=, >, <, >=, <=, !=)**
