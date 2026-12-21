# GROUP BY Clause
> Part of **SQL Clauses** (GeeksforGeeks SQL tutorial, section 6). Notes are in my own words.

**GROUP BY** puts rows with the **same value(s)** into one group. It is used with aggregate functions: `COUNT`, `SUM`, `AVG`, `MAX`, `MIN`. You get **one output row per group**.

## Syntax
```sql
-- no-run
SELECT column1, AGGREGATE(column2)
FROM table_name
WHERE condition          -- optional, filters rows BEFORE grouping
GROUP BY column1, column3;
```

## Intro example: total salary per department
```
 rows                     groups                 result
 Asha  IT    52000  \
 Neha  IT    68000  /  -> IT    [52000, 68000] -> IT    120000
 Ravi  HR    41000  \
 Meera HR    45000  /  -> HR    [41000, 45000] -> HR     86000
 Karan Sales 35000  \
 Arjun Sales 60000  /  -> Sales [35000, 60000] -> Sales  95000
```
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT dept, SUM(salary) AS total_salary
FROM employees
GROUP BY dept
ORDER BY dept;
--  HR    |  86000
--  IT    | 120000
--  Sales |  95000
```

## Example 1 and 2: group by one column, then by two columns
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (name text, subject text, year int);
INSERT INTO students VALUES
 ('Asha','Maths',1),('Ravi','Maths',1),('Neha','Maths',2),
 ('Karan','Physics',1),('Meera','Physics',2),('Arjun','Physics',2),('Zoya','Chemistry',1);

-- 1) one column: how many students per subject
SELECT subject, COUNT(*) AS students
FROM students
GROUP BY subject
ORDER BY subject;
--  Chemistry |        1
--  Maths     |        3
--  Physics   |        3

-- 2) two columns: one group per (subject, year) pair
SELECT subject, year, COUNT(*) AS students
FROM students
GROUP BY subject, year
ORDER BY subject, year;
--  Chemistry |    1 |        1
--  Maths     |    1 |        2
--  Maths     |    2 |        1
--  Physics   |    1 |        1
--  Physics   |    2 |        2
```

## HAVING with GROUP BY
`WHERE` filters rows **before** grouping. `HAVING` filters groups **after** grouping.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

-- 1) cities whose total salary is more than 100000
SELECT city, SUM(salary) AS total
FROM employees
GROUP BY city
HAVING SUM(salary) > 100000
ORDER BY city;
--  Delhi | 101000
--  Pune  | 132000

-- 2) cities whose average salary is more than 50000
SELECT city, ROUND(AVG(salary), 2) AS avg_salary
FROM employees
GROUP BY city
HAVING AVG(salary) > 50000
ORDER BY city;
--  Delhi  | 50500.00
--  Mumbai | 68000.00
```

## The GROUP BY rule (my addition)
Every column in `SELECT` must be **either inside an aggregate** or **listed in `GROUP BY`**. Otherwise the database does not know which value of the group to show.
```sql
-- no-run
SELECT dept, name, SUM(salary) FROM employees GROUP BY dept;
-- ERROR:  column "employees.name" must appear in the GROUP BY clause or be used in an aggregate function
```

**In short:** `GROUP BY` turns many rows into one row per group.

---
← [ORDER BY Clause](05-order-by-clause.md) | [Section overview](README.md) · [Quick view](notes.md) | [LIMIT Clause](07-limit-clause.md) →
