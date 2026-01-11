# SQL ORDER BY Clause – Sorting Data

## Lecture Focus
**Using ORDER BY to sort query results**

---

## 1. Why ORDER BY Is Needed
- Retrieves rows from a table in a **sorted order**
- Default sorting is **ascending (A → Z or smallest → largest)**
- Useful when you want data displayed **alphabetically, numerically, or by date**

---

## 2. Basic ORDER BY Example

### Table: `employee_info`

| ID  | Name  | Age | Location    |
|-----|-------|-----|------------|
| 1   | Sam   | 22  | Florida    |
| 2   | Ram   | 22  | New York   |
| 3   | Tam   | 24  | Charlotte  |
| 4   | Nam   | 25  | Florida    |

### Query: Sort by Name (Ascending)

```sql
SELECT *
FROM employee_info
ORDER BY Name;
```

**Result:**

| ID  | Name  | Age | Location    |
|-----|-------|-----|------------|
| 4   | Nam   | 25  | Florida    |
| 2   | Ram   | 22  | New York   |
| 1   | Sam   | 22  | Florida    |
| 3   | Tam   | 24  | Charlotte  |

> By default, `ORDER BY` sorts **ascending (A → Z)**.

---

## 3. ORDER BY with Another Column

### Query: Sort by ID (Ascending)

```sql
SELECT *
FROM employee_info
ORDER BY ID;
```

**Result:**

| ID  | Name  | Age | Location    |
|-----|-------|-----|------------|
| 1   | Sam   | 22  | Florida    |
| 2   | Ram   | 22  | New York   |
| 3   | Tam   | 24  | Charlotte  |
| 4   | Nam   | 25  | Florida    |

> Sorting by **ID** restores the default order of entry.

---

## 4. ORDER BY Descending

### Query: Sort Names in Descending Order

```sql
SELECT *
FROM employee_info
ORDER BY Name DESC;
```

**Result:**

| ID  | Name  | Age | Location    |
|-----|-------|-----|------------|
| 3   | Tam   | 24  | Charlotte  |
| 1   | Sam   | 22  | Florida    |
| 2   | Ram   | 22  | New York   |
| 4   | Nam   | 25  | Florida    |

> `DESC` keyword sorts in **descending order (Z → A)**.

---

## 5. Key Notes
- **Default order:** Ascending (`ASC`)
- **Descending order:** Use `DESC`
- Can sort by **any column** in the table
- Can combine **multiple columns** in `ORDER BY` for multi-level sorting:
  
```sql
SELECT *
FROM employee_info
ORDER BY Location ASC, Age DESC;
```
> First sorts by Location (A → Z), then by Age (largest → smallest) within each Location.

---

## 6. Summary of SQL Concepts Practiced So Far
- **Table operations:** `CREATE`, `DESCRIBE`, `INSERT`, `SELECT`, `ALTER`, `DROP`
- **Data selection & filtering:** `DISTINCT`, `WHERE`, `AND`, `OR`, `IN`, `BETWEEN`, `NOT BETWEEN`
- **Pattern matching:** `LIKE`, `_`, `%`
- **Sorting results:** `ORDER BY` (ASC/DESC)
  
> With this foundation, you are ready to explore advanced topics like **GROUP BY, subqueries, joins, constraints, and SQL functions**.

---

## 7. Practice Tip
- Always try sorting **different columns** with `ASC` and `DESC`
- Combine `ORDER BY` with `WHERE` conditions to **filter and sort together**
- Use real data tables or create mock data for hands-on practice

---

➡️ Next Topic: **GROUP BY and Aggregate Functions in SQL**
