# DISTINCT Clause
> Part of **SQL Clauses** (GeeksforGeeks SQL tutorial, section 6). Notes are in my own words.

**DISTINCT** removes **duplicate rows** from the result, so each value (or combination) shows once.

## Syntax
```sql
-- no-run
SELECT DISTINCT column1, column2 FROM table_name;
```
With **several columns**, DISTINCT looks at the **whole combination**, not each column alone. `('Asha', 20)` and `('Asha', 21)` are two different rows.

## Intro example: unique departments
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT DISTINCT dept FROM employees ORDER BY dept;
--  HR
--  IT
--  Sales
```

## Examples 1 to 5 (a table with duplicates on purpose)
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (roll int, name text, age int);
INSERT INTO students VALUES
 (1,'Asha',20),(2,'Ravi',21),(3,'Asha',20),(4,'Neha',21),(5,'Asha',22),(6,'Ravi',21);

-- 1) unique names
SELECT DISTINCT name FROM students ORDER BY name;
--  Asha
--  Neha
--  Ravi

-- 2) unique (name, age) combinations
SELECT DISTINCT name, age FROM students ORDER BY name, age;
--  Asha | 20
--  Asha | 22
--  Neha | 21
--  Ravi | 21

-- 3) unique ages, sorted high to low
SELECT DISTINCT age FROM students ORDER BY age DESC;
--  22
--  21
--  20

-- 4) count unique names (DISTINCT inside an aggregate)
SELECT COUNT(DISTINCT name) AS unique_names, COUNT(name) AS all_names FROM students;
--  unique_names | all_names
--             3 |         6

-- 5) NULLs: DISTINCT treats all NULLs as ONE value
INSERT INTO students VALUES (7,'Karan',NULL),(8,'Meera',NULL);
SELECT DISTINCT age FROM students ORDER BY age;
--  20
--  21
--  22
--  (NULL)   <- only one NULL row, not two
```

## DISTINCT ON (my addition, PostgreSQL only)
`DISTINCT ON (col)` keeps the **first row of each group**, using `ORDER BY` to choose which one is first. Handy for "top earner per department".
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT DISTINCT ON (dept) dept, name, salary
FROM employees
ORDER BY dept, salary DESC;
--  HR    | Meera | 45000
--  IT    | Neha  | 68000
--  Sales | Arjun | 60000
```

**In short:** `DISTINCT` = remove duplicate output rows; multiple NULLs count as one.

---
← [LIMIT Clause](07-limit-clause.md) | [Section overview](README.md) · [Quick view](notes.md) | [TOP, LIMIT and FETCH FIRST](09-top-limit-and-fetch-first.md) →
