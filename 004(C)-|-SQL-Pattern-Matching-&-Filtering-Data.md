# SQL Pattern Matching & Filtering Data – Complete Guide

## 1. Sample Tables

### **employee_info**
| id  | name | age | location   |
|-----|------|-----|------------|
| 1   | Ram  | 22  | New York   |
| 2   | Sam  | 25  | Florida    |
| 3   | Tam  | 24  | Florida    |
| 4   | Nam  | 21  | Charlotte  |
| 5   | Amy  | 23  | New York   |
| 6   | Dan  | 28  | Charlotte  |

### **city** (from world database)
| ID   | Name          | CountryCode | District   | Population |
|------|---------------|-------------|------------|------------|
| 1    | Kabul         | AFG         | Kabul      | 1780000    |
| 2    | Sydney        | AUS         | New South Wales | 3276207  |
| 3    | Buenos Aires  | ARG         | Capital Federal | 2982146  |
| 4    | Karachi       | PAK         | Sindh      | 23500000   |
| 5    | Islamabad     | PAK         | Islamabad | 1000000    |

---

## 2. LIKE Operator – Pattern Matching

- Used for **searching patterns** in string columns.
- Wildcards:
  - `%` → matches **zero or more characters**
  - `_` → matches **exactly one character**

---

### 2.1. Using `%` – Any Number of Characters

**Example 1:** Names starting with 'A'
```sql
SELECT name
FROM employee_info
WHERE name LIKE 'A%';
```
- Output: `Amy`

**Example 2:** Names ending with 'm'
```sql
SELECT name
FROM employee_info
WHERE name LIKE '%m';
```
- Output: `Ram, Sam, Tam, Nam`

**Example 3:** Names containing 'a'
```sql
SELECT name
FROM employee_info
WHERE name LIKE '%a%';
```
- Output: `Ram, Sam, Tam, Nam, Dan`

---

### 2.2. Using `_` – Single Character Match

**Example 1:** Second letter is 'a'
```sql
SELECT name
FROM employee_info
WHERE name LIKE '_a%';
```
- Output: `Ram, Sam, Tam, Nam, Dan`

**Example 2:** Exactly 3-letter names, second letter 'a'
```sql
SELECT name
FROM employee_info
WHERE name LIKE '_a_';
```
- Output: `Ram, Sam, Tam, Nam, Dan`

**Example 3:** Names starting with 'D' and exactly 3 letters
```sql
SELECT name
FROM employee_info
WHERE name LIKE 'D__';
```
- Output: `Dan`

---

### 2.3. Combining `%` and `_`

**Example:** Names starting with 'S' and ending with 'm'
```sql
SELECT name
FROM employee_info
WHERE name LIKE 'S%m';
```
- Output: `Sam`

---

## 3. Practical Use of Regular Expressions in LIKE

### 3.1. City Table – Country Codes Starting with 'A'
```sql
SELECT Name, CountryCode
FROM city
WHERE CountryCode LIKE 'A%';
```
- Output: `Kabul (AFG), Sydney (AUS), Buenos Aires (ARG)`  
- Explanation: `%` matches any number of remaining characters after the first letter 'A'.

### 3.2. Country Code – Third Letter is 'T'
```sql
SELECT Name, CountryCode
FROM city
WHERE CountryCode LIKE '__T%';
```
- Output: Country codes where **third character is T**
- `_` → represents one character at each position.

### 3.3. Second Letter is 'A'
```sql
SELECT Name, CountryCode
FROM city
WHERE CountryCode LIKE '_A%';
```
- Output: `JFK, VAT` (depending on data)
- Matches codes where second character is 'A' and remaining characters can be anything.

---

## 4. Real-Time Use Cases

1. **Filtering employee names starting with a letter**
```sql
SELECT name FROM employee_info WHERE name LIKE 'N%';
```
- Output: `Nam`

2. **Second letter is 'a'**
```sql
SELECT name FROM employee_info WHERE name LIKE '_a%';
```
- Output: `Ram, Sam, Tam, Nam, Dan`

3. **Names containing 'm'**
```sql
SELECT name FROM employee_info WHERE name LIKE '%m%';
```
- Output: `Ram, Sam, Tam, Nam, Amy`

4. **Banking/Account Example**  
   - Account numbers starting with `010` (Florida state branch)
```sql
SELECT account_number
FROM accounts
WHERE account_number LIKE '010%';
```
- Output: All accounts from Florida branch.

---

## 5. Key Takeaways

- `%` → zero or more characters, flexible match  
- `_` → exactly one character, precise match  
- Use **LIKE** operator with `%` and `_` for:
  - Searching employee names
  - Filtering city/country codes
  - Banking/branch pattern-based searches
- Wildcards are **extremely practical** in real-time scenarios where exact matches aren’t known.
- Combine `_` and `%` for advanced filtering patterns.

---

✅ These techniques are **widely used in real-world SQL queries**, especially for searching names, codes, and account numbers based on patterns.
