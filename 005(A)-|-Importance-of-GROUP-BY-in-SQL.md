## Lecture Topic: Importance of GROUP BY in SQL

This lecture explains **why `GROUP BY` is important in SQL** and how it works together with **aggregate functions** to analyze data effectively.

---

## Transaction table
| Month | Day | Amount | Branch     |
|------:|----:|-------:|------------|
| Feb   | 13  | 124    | Bangalore  |
| Feb   | 17  | 20400  | Chicago    |
| Feb   | 21  | 320    | Sydney     |
| Mar   | 22  | 9600   | Bangalore  |
| Mar   | 16  | 5200   | Chicago    |
| Apr   | 12  | 23     | Sydney     |
| Jan   | 13  | 666    | Bangalore  |
| May   | 2   | 3111   | Sydney     |
| May   | 1   | 99999  | Paris      |
| Jan   | 12  | 2000   | Paris      |



## Why GROUP BY Is Important

- `GROUP BY` helps in **summarizing data**
- It is commonly used with **aggregate functions** like:
  - `SUM()`
  - `COUNT()`
  - `AVG()`
  - `MAX()`
  - `MIN()`
- It allows decision-makers (CEO, managers, analysts) to **analyze trends** instead of raw data

---

## Table Used in This Lecture

Table Name: `transactions`
Database: `business`

The table contains transaction details such as:
- Transaction date
- Month
- Branch
- Amount

Example query to view data:

```sql
SELECT * FROM transactions;
```

This table stores **multiple transactions across different months and branches**.

---

## Business Requirement Example

**Requirement:**
> Get the **total amount generated for each month**

- Transactions occur in different months
- Each month may have multiple transactions
- Management wants **month-wise total revenue**

---

## How GROUP BY Works (Concept)

When you use:

```sql
GROUP BY month
```

SQL internally:
1. Finds **unique months** in the table
2. Creates **separate groups** for each month
3. Places related records into their respective month groups

Example grouping:
- All February records → February group
- All March records → March group
- All April records → April group

---

## Problem Without Aggregate Functions

```sql
SELECT * FROM transactions GROUP BY month;
```

- SQL forms groups
- But returns **only the first row from each group**
- This output is **not useful for analysis**

👉 This is why **aggregate functions are required**

---

## Using GROUP BY with SUM()

### Requirement
Get **total amount generated per month**

### Query

```sql
SELECT month, SUM(amount)
FROM transactions
GROUP BY month;
```

---

## How This Query Works

1. `GROUP BY month`
   - Groups records month-wise
2. `SUM(amount)`
   - Calculates total amount **within each group**
3. Final output:
   - One row per month
   - Shows **monthly total revenue**

---

## Output Understanding

- February → Sum of all February transactions
- March → Sum of all March transactions
- April → Sum of all April transactions
- And so on...

This gives a **clear month-wise revenue report**

---

## SUM() Without GROUP BY

```sql
SELECT SUM(amount) FROM transactions;
```

- Calculates **total amount of all transactions**
- No grouping
- Returns **single value**

Useful when requirement is:
> Get total business revenue

---

## Key Difference

| Query Type | Result |
|---------|--------|
| `SUM(amount)` | Total of all records |
| `SUM(amount) GROUP BY month` | Month-wise totals |

---

## Key Takeaways

- `GROUP BY` is used for **data consolidation**
- It works best with **aggregate functions**
- Helps convert raw data into **meaningful insights**
- Essential for **reports, analytics, and business decisions**

---

## What’s Next

- Finding **maximum transaction per month** using `MAX()`
- More aggregate function use cases

---

## Combination of GROUP BY with Aggregate Functions (SUM, MAX, MIN, AVG, COUNT)

This section extends the **GROUP BY** concept by combining it with commonly used **aggregate functions** to answer real business questions.

Aggregate functions work **on groups**, not on individual rows. That’s why they are almost always used together with `GROUP BY`.

---

## MAX() – Finding Maximum Transaction

### Requirement
- Find the **maximum transaction amount in each month**

### Concept
- `MAX()` returns the **largest value** from a column
- Without `GROUP BY` → scans entire table
- With `GROUP BY` → finds maximum **per group**

### Example
```sql
SELECT month, MAX(amount)
FROM transactions
GROUP BY month;
```

### Explanation
- Records are grouped by `month`
- `MAX(amount)` is calculated within each month

---

## MIN() – Finding Minimum Transaction

### Requirement
- Find the **minimum transaction amount**
  - Month-wise
  - Branch-wise

### Example (Month-wise)
```sql
SELECT month, MIN(amount)
FROM transactions
GROUP BY month;
```

### Example (Branch-wise)
```sql
SELECT branch, MIN(amount)
FROM transactions
GROUP BY branch;
```

### Explanation
- Groups are created first (`month` or `branch`)
- `MIN()` finds the smallest value inside each group

---

## AVG() – Finding Average Transaction Amount

### Requirement
- Find the **average amount generated per month**

### Concept
- `AVG()` calculates the mean of values in a group

### Example
```sql
SELECT month, AVG(amount)
FROM transactions
GROUP BY month;
```

### Explanation
- For each month:
  - All transaction amounts are summed
  - Divided by number of transactions in that month

---

## COUNT() – Number of Transactions

### Requirement
- Find **number of transactions per month**

### Concept
- `COUNT(*)` returns number of rows
- With `GROUP BY`, it returns count **per group**

### Example
```sql
SELECT month, COUNT(*)
FROM transactions
GROUP BY month;
```

### Explanation
- February → 3 transactions
- April → 1 transaction
- Other months → based on data

---

## Important Interview Tip

If a question includes words like:
- **for each month**
- **for each branch**
- **month-wise / branch-wise**

👉 First think **GROUP BY**
👉 Then apply the required aggregate function

---

## HAVING – Filtering Grouped Results

### Problem Statement
- Get months where **number of transactions is less than 2**

### Key Rule
| Clause | Used On |
|------|--------|
| `WHERE` | Table data (before grouping) |
| `HAVING` | Grouped result (after GROUP BY) |

---

### Example: Transactions Less Than 2 per Month
```sql
SELECT month, COUNT(*)
FROM transactions
GROUP BY month
HAVING COUNT(*) < 2;
```

### Explanation
- Groups data by `month`
- Counts transactions in each month
- Filters only those groups where count < 2

---

## WHERE vs HAVING (Very Important)

| Feature | WHERE | HAVING |
|------|------|-------|
| Applied on | Rows | Groups |
| Used with GROUP BY | Before | After |
| Example | Filter branches | Filter aggregated results |

---

## Key Takeaways

- `GROUP BY` creates logical groups
- Aggregate functions work **only on groups**
- Common aggregate functions:
  - `SUM()` – total
  - `MAX()` – highest
  - `MIN()` – lowest
  - `AVG()` – average
  - `COUNT()` – number of records
- Use `HAVING` to filter grouped results
- Always read the question carefully and identify:
  - **Grouping column**
  - **Aggregate requirement**

---


# GROUP BY & Aggregate Functions – MySQL Practice

## Table: transactions
Columns: month, day, amount, branch

---

## 1. Total Sum of Amount Generated for Each Month
```sql
SELECT 
    month,
    SUM(amount) AS total_amount
FROM transactions
GROUP BY month;
```

---

## 2. Maximum Transaction Generated for Each Month
```sql
SELECT 
    month,
    MAX(amount) AS max_transaction
FROM transactions
GROUP BY month;
```

---

## 3. Minimum Amount Generated for Each Month
```sql
SELECT 
    month,
    MIN(amount) AS min_transaction
FROM transactions
GROUP BY month;
```

---

## 4. Average Amount Generated for Each Month
```sql
SELECT 
    month,
    AVG(amount) AS avg_transaction
FROM transactions
GROUP BY month;
```

---

## 5. Number of Transactions Occurred for Each Month
```sql
SELECT 
    month,
    COUNT(*) AS transaction_count
FROM transactions
GROUP BY month;
```

---

## 6. Transactions Which Occurred Less Than 2 Times for Any Month
```sql
SELECT 
    month,
    COUNT(*) AS transaction_count
FROM transactions
GROUP BY month
HAVING COUNT(*) < 2;
```

---

## 7. Total Sum of Amount for Each Month Only in Bangalore or Chicago Branches
```sql
SELECT 
    month,
    SUM(amount) AS total_amount
FROM transactions
WHERE branch IN ('Bangalore', 'Chicago')
GROUP BY month;
```

---

## 8. Month Which Has Total Sale Amount Less Than 1000
### (Combining Sydney and Paris Branches)
```sql
SELECT 
    month,
    SUM(amount) AS total_amount
FROM transactions
WHERE branch IN ('Sydney', 'Paris')
GROUP BY month
HAVING SUM(amount) < 1000;
```

---

## 9. Branches Having Total Sales More Than 4000 in February
```sql
SELECT 
    branch,
    SUM(amount) AS total_amount
FROM transactions
WHERE month = 'Feb'
GROUP BY branch
HAVING SUM(amount) > 4000;
```

---

## Key Notes
- WHERE filters rows before grouping
- GROUP BY creates groups
- HAVING filters grouped results
- Aggregate functions:
  SUM(), MAX(), MIN(), AVG(), COUNT()

---
## What’s Next
- Combining `WHERE`, `GROUP BY`, and `HAVING`
- Advanced filtering scenarios