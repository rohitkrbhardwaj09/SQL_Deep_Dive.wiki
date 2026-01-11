# Advanced SQL: Joins with GROUP BY and HAVING

Joins combined with GROUP BY aggregate data across related rows, while HAVING filters groups—solving complex analytics like total employees by company and year. This approach breaks multi-table problems into steps: join, group, aggregate, filter.

## Table Structures

### Company Table

| company_name | branch | employees |
| :-- | :-- | :-- |
| ClickAcademy | US | 20 |
| GACademy | UK | 400 |
| ClickAcademy | India | 75 |
| Google | US | 500 |
| Yahoo | US | 200 |
| Facebook | US | 50 |

### Established Table

| name | year |
| :-- | :-- |
| ClickAcademy | 2010 |
| Google | 1990 |
| Yahoo | 1992 |
| Facebook | 1998 |

## Step-by-Step Query Building

1. **Basic Join**: Merge on `name` for combined view.

```sql
SELECT C.company_name, C.branch, C.employees, E.year
FROM Company AS C
INNER JOIN Established AS E ON C.company_name = E.name;
```

Produces rows like ClickAcademy (multiple branches), Google 1990, etc. (Cartesian for multi-branches).
2. **Add Aggregation**: Group by company, sum employees.
Groups branches per company (e.g., ClickAcademy: 20+75=95).
3. **Filter Groups**: Use HAVING on aggregated year.

## Key Examples

**Total Employees for 1990-Established Companies**

```sql
SELECT C.company_name, SUM(C.employees) AS total_employees
FROM Company AS C
INNER JOIN Established AS E ON C.company_name = E.name
GROUP BY C.company_name, E.year
HAVING E.year = 1990;
```

Output: Google, 900 (500 US + 400 other branch).

**Min Employees per Branch for Post-1990 Companies**

```sql
SELECT C.company_name, MIN(C.employees) AS min_employees
FROM Company AS C
INNER JOIN Established AS E ON C.company_name = E.name
GROUP BY C.company_name
HAVING E.year > 1990;
```

Output: ClickAcademy (10? min branch), Yahoo (150), Facebook (50).

## Practice Questions

### Beginner: Basic Aggregates Post-Join

1. **Total employees per company (all years).**

```sql
SELECT C.company_name, SUM(C.employees) AS total_employees
FROM Company AS C
INNER JOIN Established AS E ON C.company_name = E.name
GROUP BY C.company_name;
```

Expected: Google 900, ClickAcademy 95, etc.

### Intermediate: HAVING Filters

2. **Companies established after 1990, with max employees.**

```sql
SELECT C.company_name, MAX(C.employees) AS max_employees
FROM Company AS C
INNER JOIN Established AS E ON C.company_name = E.name
GROUP BY C.company_name
HAVING E.year > 1990;
```

Expected: ClickAcademy (75), Yahoo (200), Facebook (50).
3. **Average employees for US branches, pre-2000.**

```sql
SELECT AVG(C.employees) AS avg_us_employees
FROM Company AS C
INNER JOIN Established AS E ON C.company_name = E.name
WHERE C.branch = 'US'
GROUP BY C.company_name
HAVING E.year < 2000;
```

Expected: Averages like Google 500, Yahoo 200.

### Advanced: Complex Conditions

4. **Total employees where sum > 100, established 1990-2000.**

```sql
SELECT C.company_name, SUM(C.employees) AS total
FROM Company AS C
INNER JOIN Established AS E ON C.company_name = E.name
GROUP BY C.company_name, E.year
HAVING SUM(C.employees) > 100 AND E.year BETWEEN 1990 AND 2000;
```

Expected: Google 900, Yahoo 350? (if multi).
5. **Company with highest total employees post-1990 (subquery).**

```sql
SELECT C.company_name, SUM(C.employees) AS total
FROM Company AS C
INNER JOIN Established AS E ON C.company_name = E.name
GROUP BY C.company_name
HAVING E.year > 1990 AND SUM(C.employees) = (
    SELECT MAX(t.total) FROM (
        SELECT SUM(C2.employees) AS total
        FROM Company C2 JOIN Established E2 ON C2.company_name = E2.name
        GROUP BY C2.company_name HAVING E2.year > 1990
    ) t
);
```

Expected: Highest like Yahoo or ClickAcademy.
6. **Count companies with >1 branch, avg exp >100, any year.**

```sql
SELECT COUNT(DISTINCT C.company_name) AS multi_branch_cos
FROM Company AS C
INNER JOIN Established AS E ON C.company_name = E.name
GROUP BY C.company_name, E.year
HAVING COUNT(C.branch) > 1 AND AVG(C.employees) > 100;
```

Expected: Count of multi-branch cos like ClickAcademy, Google.
<span style="display:none">[^2][^3]</span>

<div align="center">⁂</div>
