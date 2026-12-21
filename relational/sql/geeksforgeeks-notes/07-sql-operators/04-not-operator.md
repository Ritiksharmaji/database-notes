# NOT Operator
> Part of **SQL Operators** (GeeksforGeeks SQL tutorial, section 7). Notes are in my own words.

**NOT** flips a condition: TRUE becomes FALSE and FALSE becomes TRUE. Use it to **exclude** rows.

## Syntax
```sql
-- no-run
SELECT column1, column2 FROM table_name WHERE NOT condition;
```

## Examples
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (id int PRIMARY KEY, name text, country text, email text);
INSERT INTO students VALUES
 (1,'Asha','India','asha@mail.com'),(2,'Ravi','UK',NULL),(3,'Neha','USA','neha@mail.com'),
 (4,'Karan','India',NULL),(5,'Meera','Canada','meera@mail.com');

-- intro / 1) NOT with "=": everyone not from India
SELECT name, country FROM students WHERE NOT country = 'India' ORDER BY id;
--  Ravi  | UK
--  Neha  | USA
--  Meera | Canada

-- 2) NOT with IN: not from USA and not from UK
SELECT name FROM students WHERE country NOT IN ('USA', 'UK') ORDER BY id;
--  Asha
--  Karan
--  Meera

-- 3) NOT with LIKE: names not starting with K
SELECT name FROM students WHERE name NOT LIKE 'K%' ORDER BY id;
--  Asha
--  Ravi
--  Neha
--  Meera

-- 4) NOT with IS NULL: only students who have an email
SELECT name FROM students WHERE NOT email IS NULL ORDER BY id;   -- same as email IS NOT NULL
--  Asha
--  Neha
--  Meera

-- 5) several NOTs with AND (same meaning as example 2)
SELECT name FROM students WHERE NOT country = 'USA' AND NOT country = 'UK' ORDER BY id;
--  Asha
--  Karan
--  Meera
```

Key notes:
- `NOT` reverses a boolean condition inside `WHERE`.
- It is used to **exclude** data.
- It combines with `LIKE`, `BETWEEN`, `IN` (and `EXISTS`, `IS NULL`).
- (my addition) `NOT` of UNKNOWN is still UNKNOWN, so `NOT` does not bring back rows whose column is NULL.

---
← [IN Operator](03-in-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [NOT EQUAL Operator (<> and !=)](05-not-equal-operator.md) →
