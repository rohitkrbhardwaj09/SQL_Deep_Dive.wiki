# SQL Joins: Combining Tables Efficiently

SQL Joins merge data from multiple tables into one result set using a common key, outperforming subqueries in performance by avoiding nested executions. Joins simplify queries for related data across tables, like location and personal details here, into a single statement.[^1]

## Table Structures

### Citizen Location Table

| citizen_name | location |
| :-- | :-- |
| Rahul | California |
| Flex | Texas |
| Steve | California |
| Hussain | Chicago |

### Citizens Table

| citizens_name | age | exp |
| :-- | :-- | :-- |
| Rahul | 34 | 6 |
| Subash | 16 | 10 |
| George | 41 | 0 |
| Flex | 23 | 15 |
| Steve | 24 | 7 |
| Hussain | 10 | 0 |

## Join Mechanics

Joins create a virtual combined table by matching rows on a common column (e.g., `name`). SQL matches rows where `Citizens.citizens_name = citizen_location.citizen_name`, placing related data in the same row for easy filtering.[^1]

Advantages:

- Single query vs. multiple subqueries.
- Better performance for large datasets.
- Handles complex relationships clearly with table aliases (e.g., `C` for Citizens, `CL` for Citizen Location).[^1]

Use aliases to disambiguate common columns: `C.citizens_name` specifies Citizens table.

## Basic INNER JOIN Syntax and Example

**Full Join Query**

```sql
SELECT C.citizens_name AS name, CL.location, C.age
FROM Citizens AS C
INNER JOIN citizen_location AS CL
ON C.citizens_name = CL.citizen_name;
```

This produces a joined result with name, location, age for matching rows only.[^1]

**Filter California Ages**

```sql
SELECT C.citizens_name AS name, C.age
FROM Citizens AS C
INNER JOIN citizen_location AS CL
ON C.citizens_name = CL.citizen_name
WHERE CL.location = 'California';
```

Output:

- Rahul, 34
- Steve, 24
- George, 41 (assuming George links via name)[^1]


## Practice Questions

### Beginner Level

1. **Name, location, and exp for Texas residents.**

```sql
SELECT C.citizens_name AS name, CL.location, C.exp
FROM Citizens AS C
INNER JOIN citizen_location AS CL ON C.citizens_name = CL.citizen_name
WHERE CL.location = 'Texas';
```

Expected: Flex, Texas, 15.[^1]
2. **All Chicago resident details (name, age, exp).**

```sql
SELECT C.citizens_name, C.age, C.exp
FROM Citizens AS C
INNER JOIN citizen_location AS CL ON C.citizens_name = CL.citizen_name
WHERE CL.location = 'Chicago';
```

Expected: Hussain, 10, 0.[^1]

### Intermediate Level

3. **Citizens over 30 years old with location.**

```sql
SELECT C.citizens_name, C.age, CL.location
FROM Citizens AS C
INNER JOIN citizen_location AS CL ON C.citizens_name = CL.citizen_name
WHERE C.age > 30;
```

Expected: Rahul (34, California), George (41, California).[^1]
4. **High-experience residents (exp >= 10), exclude California.**

```sql
SELECT C.citizens_name, C.exp, CL.location
FROM Citizens AS C
INNER JOIN citizen_location AS CL ON C.citizens_name = CL.citizen_name
WHERE C.exp >= 10 AND CL.location != 'California';
```

Expected: Flex (15, Texas), Subash (10, ?).[^1]

### Advanced Level

5. **Average age per location (only matched citizens).**

```sql
SELECT CL.location, AVG(C.age) AS avg_age
FROM Citizens AS C
INNER JOIN citizen_location AS CL ON C.citizens_name = CL.citizen_name
GROUP BY CL.location;
```

Expected: California (~33), Texas (23), Chicago (10).[^1]
6. **Youngest resident's full details (name, age, exp, location).**

```sql
SELECT C.citizens_name, C.age, C.exp, CL.location
FROM Citizens AS C
INNER JOIN citizen_location AS CL ON C.citizens_name = CL.citizen_name
WHERE C.age = (SELECT MIN(age) FROM Citizens);
```

Expected: Hussain, 10, 0, Chicago.[^1]
<span style="display:none">[^2]</span>

<div align="center">⁂</div>

[^1]: image.jpg

[^2]: image.jpg
