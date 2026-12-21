# Functional Dependency
> Part of **Relational Model and Functional Dependencies** (GeeksforGeeks DBMS tutorial, section 3). Notes are in my own words.

A **functional dependency (FD)** `X → Y` means: **the value of X fixes the value of Y**. For each value of X there is **exactly one** value of Y.
- **X** = **determinant** (left-hand side, LHS)
- **Y** = **dependent** (right-hand side, RHS)

## Example
```
STUDENTS
+-----------+-------+-----+
| student_id| name  | age |
+-----------+-------+-----+
| 1         | Asha  | 20  |
| 2         | Ravi  | 21  |
| 3         | Neha  | 20  |
| 4         | Asha  | 22  |
| 5         | Karan | 21  |
+-----------+-------+-----+
```
Holds:
- `student_id → name` and `student_id → age` (each id appears once, so it fixes both).

Does **not** hold:
- `name → age` – "Asha" has age 20 and 22.
- `age → name` – age 20 belongs to Asha and Neha.

```
   determinant           dependent
   student_id  ------->  name, age
```

```sql
-- Test an FD on data: X -> Y fails if one X value has more than one Y value
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id INT PRIMARY KEY, name VARCHAR(20), age INT);
INSERT INTO students VALUES (1,'Asha',20),(2,'Ravi',21),(3,'Neha',20),(4,'Asha',22),(5,'Karan',21);

-- does name -> age hold?  rows returned = violations
SELECT name, COUNT(DISTINCT age) AS ages FROM students
GROUP BY name HAVING COUNT(DISTINCT age) > 1;
-- name | ages
-- Asha |    2

-- does student_id -> name hold?  no rows = holds
SELECT student_id FROM students
GROUP BY student_id HAVING COUNT(DISTINCT name) > 1;
-- (0 rows)
```
(my addition) Data can only **disprove** an FD. An FD is really a rule about **all possible** data, decided from the meaning of the attributes.

## How FDs are written
- `emp_id → first_name, last_name` – the employee id fixes both name parts.
- `X → Y, Z` – knowing X gives Y and Z.

## Why FDs matter
- **Normalization is built on FDs.**
- Splitting a table along its FDs removes **duplicate data**.
- Result: better data quality, fewer errors, stronger design.

(The types of FDs – trivial, non-trivial, etc. – and Armstrong's axioms are separate topics, linked from this page.)

**In short:** X → Y = "same X, always same Y".

---
← [Types of Keys in the Relational Model](02-types-of-keys-in-the-relational-model.md) | [Section overview](README.md) · [Quick view](notes.md) | [Attribute Closure](04-attribute-closure.md) →
