# SQL Subqueries: Linking Multiple Tables

Subqueries enable retrieving data from related tables without joins by nesting queries. This lecture uses two tables—Citizen Location and Citizens—to demonstrate combining location data with personal details like age and experience.[^1]

## Table Structures

### Citizen Location Table

| citizen_name | location |
| :-- | :-- |
| Rahul | California |
| Steve | Texas |
| Hussain | Chicago |

### Citizens Table

| citizens_name | age | exp |
| :-- | --: | --: |
| Rahul | 34 | 6 |
| Flex | 23 | 15 |
| George | 41 | 0 |
| Steve | 24 | 7 |
| Hussain | 10 | 0 |

## Core Concepts

Subqueries nest inside the main query's WHERE clause, using common columns like `name` to link tables. The outer query pulls details from Citizens, while the inner subquery filters from Citizen Location.[^1]

Key rules:

- Use a shared column (e.g., `name`) in the WHERE condition.
- Apply `=` for single-row subquery results (e.g., Texas or Chicago yields one name).
- Switch to `IN` for multiple rows (e.g., California returns Rahul, Steve, George).[^1]


## Examples from Lecture

**Name and Age for Texas Residents**

```sql
SELECT citizens_name, age 
FROM Citizens 
WHERE citizens_name = (SELECT citizen_name FROM citizen_location WHERE location = 'Texas');
```

Output: Flex, 23 (subquery returns "Flex").[^1]

**Name and Age for Chicago Residents**

```sql
SELECT citizens_name, age 
FROM Citizens 
WHERE citizens_name = (SELECT citizen_name FROM citizen_location WHERE location = 'Chicago');
```

Output: Hussain, 10.[^1]

**Name and Experience for California Residents**

```sql
SELECT citizens_name, exp 
FROM Citizens 
WHERE citizens_name IN (SELECT citizen_name FROM citizen_location WHERE location = 'California');
```

Output: Rahul (6), Steve (7), George (0). Uses `IN` to avoid "more than one row" error.[^1]

**Name and Location for Age 41**

```sql
SELECT citizen_name, location 
FROM citizen_location 
WHERE citizen_name = (SELECT citizens_name FROM Citizens WHERE age = 41);
```

Output: George, California (subquery returns "George").[^1]

## Practice Questions

Test subquery skills with these scenarios using the tables above.

1. **Retrieve name, age, and experience for Chicago residents.**

```sql
SELECT citizens_name, age, exp 
FROM Citizens 
WHERE citizens_name IN (SELECT citizen_name FROM citizen_location WHERE location = 'Chicago');
```

Expected: Hussain, 10, 0.[^1]
2. **Find locations of citizens with over 10 years experience.**

```sql
SELECT location 
FROM citizen_location 
WHERE citizen_name IN (SELECT citizens_name FROM Citizens WHERE exp > 10);
```

Expected: Texas (Flex has 15).[^1]
3. **Get names and ages of non-California residents.**

```sql
SELECT citizens_name, age 
FROM Citizens 
WHERE citizens_name IN (SELECT citizen_name FROM citizen_location WHERE location != 'California');
```

Expected: Steve (24), Hussain (10).[^1]
4. **List citizens from Chicago or Texas with age > 20.**

```sql
SELECT citizens_name, age 
FROM Citizens 
WHERE citizens_name IN (SELECT citizen_name FROM citizen_location WHERE location IN ('Chicago', 'Texas'))
AND age > 20;
```

Expected: Steve, 24.[^1]
5. **Experience of oldest California resident.**

```sql
SELECT exp 
FROM Citizens 
WHERE citizens_name = (
    SELECT citizens_name 
    FROM Citizens 
    WHERE age = (SELECT MAX(age) FROM Citizens WHERE citizens_name IN (SELECT citizen_name FROM citizen_location WHERE location = 'California'))
);
```

Expected: 0 (George, age 41).[^1]

<div align="center">⁂</div>

[^1]: image.jpg
