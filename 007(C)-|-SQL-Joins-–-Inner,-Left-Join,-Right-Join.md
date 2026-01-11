# SQL Joins – Inner, Left Join, Right Join

These notes explain **INNER JOIN**, **LEFT JOIN**, and **RIGHT JOIN** using a clear real‑world example and the tables shown in the lecture screenshot. This topic is **very important for SQL interviews and real‑time projects**.

---

## Why Do We Need Joins?

- Data is usually stored in **multiple tables**
- To get meaningful information, we must **combine tables**
- Joins help us retrieve related data using a **common column** (usually a **Primary Key – Foreign Key** relationship)

---

## Tables Used in This Example

### 1️⃣ StudentDetails_RO (Rahul Organization)

This table stores student details belonging to **Rahul Organization (ORWO)**.

| Name   | Id | Age | Gender | Location |
|------|----|-----|--------|----------|
| sai   | 1  | 12  | female | spain    |
| Baba  | 2  | 15  | Male   | Newyork  |
| ram   | 3  | 15  | Male   | spain    |
| raghu | 4  | 15  | female | Newyork  |
| ajay  | 5  | 12  | Male   | Nigeria  |
| mathru| 6  | 12  | male   | spain    |

---

### 2️⃣ Grades (Exam Board Table)

This table is provided by the **exam board**. It contains **only Id and Grade**.

| Grade | Id |
|------|----|
| A    | 2  |
| B    | 3  |
| A    | 4  |
| C    | 5  |
| B    | 7  |

### 🔑 Important Observations

- `Id = 6 (mathru)` is **missing** → student **failed the exam**
- `Id = 7` exists only in **Grades table** → student belongs to **another organization**

---

## INNER JOIN

### 📌 Definition

- Returns **only matching records** from both tables
- Rows without a match are **excluded**

### 📊 Output of INNER JOIN

| Name  | Id | Gender | Age | Grade |
|------|----|--------|-----|-------|
| ram  | 3  | Male   | 15  | B     |
| raghu| 4  | female | 15  | A     |
| Baba | 2  | Male   | 15  | A     |
| ajay | 5  | Male   | 12  | C     |

### 🧠 Use Case

👉 *Get student details **who passed the exam***

### 🧾 SQL Query

```sql
SELECT s.name, s.id, s.gender, s.age, g.grade
FROM student s
INNER JOIN grades g
ON s.id = g.id;
```

---

## LEFT JOIN

### 📌 Definition

- Returns **all rows from the LEFT table**
- Matching rows from RIGHT table
- If no match → **NULL values**

### 📊 Output of LEFT JOIN

| Name   | Id | Gender | Age | Grade |
|-------|----|--------|-----|-------|
| Baba  | 2  | Male   | 15  | A     |
| ram   | 3  | Male   | 15  | B     |
| raghu | 4  | female | 15  | A     |
| ajay  | 5  | Male   | 12  | C     |
| sai   | 1  | female | 12  | NULL  |
| mathru| 6  | male   | 12  | NULL  |

### 🧠 Use Case

👉 *Get **all Rahul Organization students** who appeared in exam*  
👉 Passed students have grades, failed students show **NULL**

### 🧾 SQL Query

```sql
SELECT s.name, s.id, s.gender, s.age, g.grade
FROM student s
LEFT JOIN grades g
ON s.id = g.id;
```

---

## RIGHT JOIN

### 📌 Definition

- Returns **all rows from the RIGHT table**
- Matching rows from LEFT table
- If no match → **NULL values**

### 📊 Output of RIGHT JOIN

| Name  | Id | Gender | Age | Grade |
|------|----|--------|-----|-------|
| Baba | 2  | Male   | 15  | A     |
| ram  | 3  | Male   | 15  | B     |
| raghu| 4  | female | 15  | A     |
| ajay | 5  | Male   | 12  | C     |
| NULL | NULL | NULL | NULL | B     |

### 🧠 Use Case

👉 *Get **all students who passed the exam**, even if they are not from Rahul Organization*

### 🧾 SQL Query

```sql
SELECT s.name, s.id, s.gender, s.age, g.grade
FROM student s
RIGHT JOIN grades g
ON s.id = g.id;
```

---

## 🔄 Summary of Joins

| Join Type | What It Returns |
|---------|-----------------|
| INNER JOIN | Only matching rows |
| LEFT JOIN  | All left table rows + matched right rows |
| RIGHT JOIN | All right table rows + matched left rows |

---

## Interview Tip 💡

> "Explain joins using a real‑time example" is a **very common SQL interview question**.

Use this explanation:
- INNER JOIN → *Passed students*
- LEFT JOIN → *All students appeared*
- RIGHT JOIN → *All exam results*

---

## Practice Assignments 🧪

1️⃣ Get **female students** who passed the exam  
2️⃣ Get **male students** who passed the exam  
3️⃣ Get students whose **age > 12** and passed the exam

👉 Try solving using **INNER JOIN + WHERE clause**

---

## Advanced Practice Problems (More Hands-on)

Below are **practice problems with complete solutions**. Read the question first, try on your own, then check the solution.

---

### 🟢 Beginner Level (With Solutions)

**1. Get all students with their grades (show NULL if not passed)**
```sql
SELECT s.name, s.id, s.gender, s.age, g.grade
FROM student s
LEFT JOIN grades g
ON s.id = g.id;
```

---

**2. Get students who failed the exam**
```sql
SELECT s.name, s.id, s.gender, s.age
FROM student s
LEFT JOIN grades g
ON s.id = g.id
WHERE g.grade IS NULL;
```

---

**3. Get students whose grade is 'A'**
```sql
SELECT s.name, s.id, g.grade
FROM student s
INNER JOIN grades g
ON s.id = g.id
WHERE g.grade = 'A';
```

---

**4. Display only Name and Grade of students who passed**
```sql
SELECT s.name, g.grade
FROM student s
INNER JOIN grades g
ON s.id = g.id;
```

---

**5. Count how many students passed the exam**
```sql
SELECT COUNT(*) AS passed_students
FROM grades;
```

---

### 🟡 Intermediate Level (With Solutions)

**6. Get female students who passed the exam**
```sql
SELECT s.name, s.gender, g.grade
FROM student s
INNER JOIN grades g
ON s.id = g.id
WHERE s.gender = 'female';
```

---

**7. Get male students who failed the exam**
```sql
SELECT s.name, s.gender
FROM student s
LEFT JOIN grades g
ON s.id = g.id
WHERE s.gender = 'Male'
AND g.grade IS NULL;
```

---

**8. Display students from Spain with their grades**
```sql
SELECT s.name, s.location, g.grade
FROM student s
LEFT JOIN grades g
ON s.id = g.id
WHERE s.location = 'spain';
```

---

**9. Get students whose age > 12 and passed the exam**
```sql
SELECT s.name, s.age, g.grade
FROM student s
INNER JOIN grades g
ON s.id = g.id
WHERE s.age > 12;
```

---

**10. Find students who appeared in the exam but did not get a grade**
```sql
SELECT s.name, s.id
FROM student s
LEFT JOIN grades g
ON s.id = g.id
WHERE g.grade IS NULL;
```

---

### 🔴 Advanced Level (Interview-Focused Solutions)

**11. Get all exam results including students not from Rahul Organization**
```sql
SELECT s.name, s.id, g.grade
FROM student s
RIGHT JOIN grades g
ON s.id = g.id;
```

---

**12. Find students who belong to Rahul Organization but did not appear in exam**
```sql
SELECT s.name, s.id
FROM student s
LEFT JOIN grades g
ON s.id = g.id
WHERE g.id IS NULL;
```

---

**13. Show grade-wise student count**
```sql
SELECT grade, COUNT(*) AS count
FROM grades
GROUP BY grade;
```

---

**14. Fetch students who passed but location is NULL**
```sql
SELECT s.name, g.grade
FROM student s
INNER JOIN grades g
ON s.id = g.id
WHERE s.location IS NULL;
```

---

**15. Retrieve students whose ID exists in Grades table but not in Student table**
```sql
SELECT g.id, g.grade
FROM student s
RIGHT JOIN grades g
ON s.id = g.id
WHERE s.id IS NULL;
```

---

## Challenge Tasks (With Solutions)

**16. Display Name, Gender and Pass/Fail status**
```sql
SELECT s.name, s.gender,
CASE
  WHEN g.grade IS NULL THEN 'FAIL'
  ELSE 'PASS'
END AS result
FROM student s
LEFT JOIN grades g
ON s.id = g.id;
```

---

**17. Display students sorted by grade (A, B, C)**
```sql
SELECT s.name, g.grade
FROM student s
INNER JOIN grades g
ON s.id = g.id
ORDER BY g.grade;
```

---

**18. Replace NULL grades with 'FAILED'**
```sql
SELECT s.name,
COALESCE(g.grade, 'FAILED') AS grade
FROM student s
LEFT JOIN grades g
ON s.id = g.id;
```

---

