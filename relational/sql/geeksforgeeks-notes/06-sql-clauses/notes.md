# SQL Clauses
> Source topics: GeeksforGeeks SQL tutorial, section 6. Notes are in my own words.

A **clause** is one part of a SQL statement that starts with a keyword: `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT` and so on. Each clause does one job. Most examples below use this small `employees` table:

```
employees
+----+-------+-------+--------+-----+--------+
| id | name  | dept  | city   | age | salary |
+----+-------+-------+--------+-----+--------+
|  1 | Asha  | IT    | Pune   |  24 |  52000 |
|  2 | Ravi  | HR    | Delhi  |  29 |  41000 |
|  3 | Neha  | IT    | Mumbai |  31 |  68000 |
|  4 | Karan | Sales | Pune   |  22 |  35000 |
|  5 | Meera | HR    | Pune   |  27 |  45000 |
|  6 | Arjun | Sales | Delhi  |  35 |  60000 |
+----+-------+-------+--------+-----+--------+
```

All runnable examples are written for **PostgreSQL 17**. Every block creates its own table, so you can paste any block alone into `psql`.

## ===== Logical order of execution (my addition) =====
You **write** a query in one order, but the database **runs** the clauses in a different order. Knowing this order explains many "why does this not work?" errors.

```
 Written order                      Logical (run) order
 -------------                      -------------------
 SELECT ...           (5)           1. FROM      pick the table(s), do joins
 DISTINCT             (6)           2. WHERE     keep only matching ROWS
 FROM ...             (1)           3. GROUP BY  make groups of rows
 WHERE ...            (2)           4. HAVING    keep only matching GROUPS
 GROUP BY ...         (3)           5. SELECT    compute output columns + aliases
 HAVING ...           (4)           6. DISTINCT  remove duplicate output rows
 ORDER BY ...         (7)           7. ORDER BY  sort the rows
 LIMIT / OFFSET       (8)           8. LIMIT     cut the result to N rows

   FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> LIMIT

   all rows        fewer rows     groups      fewer groups   columns    unique     sorted    first N
  [##########] -> [#######]  -> [## ## ##] -> [## ##]   ->  [a b c] -> [a b] ->  [b a] -> [b]
```

What this order explains:
1. A column **alias** made in `SELECT` (step 5) **cannot be used in `WHERE`** (step 2), because `WHERE` runs first. The alias does not exist yet.
2. The same alias **can be used in `ORDER BY`** (step 7), because `SELECT` has already run.
3. `WHERE` cannot use aggregates like `SUM()` because groups are made later (step 3). Use `HAVING` for that.
4. `LIMIT` is applied last, so it cuts the **sorted** result.

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

-- The alias yearly works in ORDER BY (runs after SELECT)
SELECT name, salary * 12 AS yearly
FROM employees
ORDER BY yearly DESC
LIMIT 2;
--  name  | yearly
-- -------+--------
--  Neha  | 816000
--  Arjun | 720000
```

```sql
-- no-run
-- The same alias in WHERE fails, because WHERE runs before SELECT:
SELECT name, salary * 12 AS yearly
FROM employees
WHERE yearly > 600000;
-- ERROR:  column "yearly" does not exist
-- Fix: repeat the expression (WHERE salary * 12 > 600000) or use a CTE / subquery.
```

**One line to remember:** FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT.

## ===== WHERE Clause =====
The **WHERE** clause **filters rows**. Only rows for which the condition is **true** are kept. It works with `SELECT`, `UPDATE` and `DELETE`, and it supports comparison operators and logical operators (`AND`, `OR`, `NOT`).

### Syntax
```sql
-- no-run
SELECT column1, column2
FROM table_name
WHERE column operator value;
```
- **column list** – the columns you want to see.
- **table_name** – where the rows come from.
- **operator** – a comparison (`=`, `>`, ...) or a special one (`BETWEEN`, `LIKE`, `IN`).
- **value** – the value or pattern to compare with.

### Examples
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

-- 1) Numeric comparison: salary above 50000
SELECT name, dept, salary FROM employees WHERE salary > 50000 ORDER BY id;
--  name  | dept  | salary
--  Asha  | IT    |  52000
--  Neha  | IT    |  68000
--  Arjun | Sales |  60000

-- 2) Equality: exactly 24 years old
SELECT * FROM employees WHERE age = 24;
--  1 | Asha | IT | Pune | 24 | 52000

-- 3) Greater than, with only some columns
SELECT id, name, city FROM employees WHERE age > 30 ORDER BY id;
--  3 | Neha  | Mumbai
--  6 | Arjun | Delhi

-- 4) BETWEEN: inclusive range 22..27
SELECT * FROM employees WHERE age BETWEEN 22 AND 27 ORDER BY id;
--  1 | Asha  | IT    | Pune | 24 | 52000
--  4 | Karan | Sales | Pune | 22 | 35000
--  5 | Meera | HR    | Pune | 27 | 45000

-- 5) LIKE: names starting with A  (% = any number of characters, _ = exactly one)
SELECT name FROM employees WHERE name LIKE 'A%' ORDER BY id;
--  Asha
--  Arjun

-- 6) IN: age is 22 or 29
SELECT name FROM employees WHERE age IN (22, 29) ORDER BY id;
--  Ravi
--  Karan
```

### WHERE with UPDATE and DELETE
Without `WHERE`, `UPDATE` and `DELETE` touch **every row**. With `WHERE`, only matching rows change.

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

UPDATE employees SET salary = salary + 1000 WHERE dept = 'HR';
SELECT name, salary FROM employees WHERE dept = 'HR' ORDER BY id;
--  Ravi  | 42000
--  Meera | 46000

DELETE FROM employees WHERE city = 'Mumbai';
SELECT count(*) FROM employees;
--  5
```

### Operators you can use in WHERE
| Operator | Meaning |
|---|---|
| `>` | greater than |
| `>=` | greater than or equal |
| `<` | less than |
| `<=` | less than or equal |
| `=` | equal |
| `<>` | not equal (some databases also allow `!=`) |
| `BETWEEN` | inside an inclusive range |
| `LIKE` | matches a text pattern |
| `IN` | equal to any value in a list |

**In short:** `WHERE` decides **which rows** take part in the query.

## ===== WITH Clause (CTE) =====
The **WITH** clause creates a **Common Table Expression (CTE)**: a **named, temporary result** that lives only while one query runs. It makes long queries easier to read, maintain and reuse.

### Parts of a WITH clause
1. **WITH** – starts the CTE.
2. **Name** – your own name for the temporary result.
3. **AS** – links the name to its query.
4. **( ... )** – brackets around the inner query.
5. **Inner query** – usually a `SELECT` that produces the rows.

Then the **main query** uses the CTE name just like a table.

### Syntax
```sql
-- no-run
WITH cte_name (col1, col2) AS (
    SELECT ... FROM ... WHERE ...
)
SELECT * FROM cte_name;
```

How it runs: the inner query produces a temporary result first, then the main query reads from it.

```
   WITH avg_pay AS ( SELECT AVG(salary) ... )      <- step 1: temporary result
        |
        v
   SELECT ... FROM employees, avg_pay WHERE ...    <- step 2: main query uses it
```

### Example 1: employees earning more than the average
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

WITH avg_pay (avg_salary) AS (
    SELECT AVG(salary) FROM employees
)
SELECT name, salary
FROM employees
WHERE salary > (SELECT avg_salary FROM avg_pay)
ORDER BY id;
-- average is 50166.67
--  name  | salary
--  Asha  |  52000
--  Neha  |  68000
--  Arjun |  60000
```

### Example 2: employees with the lowest salary
If two people share the lowest salary, both are returned (ties are kept).
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

WITH lowest AS (
    SELECT MIN(salary) AS min_salary FROM employees
)
SELECT name, salary
FROM employees
WHERE salary = (SELECT min_salary FROM lowest);
--  Karan | 35000
```

### Nested (chained) WITH clauses
One `WITH` can define **several CTEs**, separated by commas. A later CTE can read an earlier one.
- CTE 1 `dept_avg`: average salary per department (`AVG` + `GROUP BY`).
- CTE 2 `ranked`: joins employees to `dept_avg` and ranks people inside each department with `RANK() OVER (PARTITION BY ... ORDER BY ... DESC)`.
- Main query: keeps rank 1 = top earner per department (ties would all get rank 1).

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

WITH dept_avg AS (
    SELECT dept, ROUND(AVG(salary)) AS avg_salary
    FROM employees
    GROUP BY dept
),
ranked AS (
    SELECT e.name, e.dept, e.salary, d.avg_salary,
           RANK() OVER (PARTITION BY e.dept ORDER BY e.salary DESC) AS salary_rank
    FROM employees AS e
    JOIN dept_avg AS d ON e.dept = d.dept
)
SELECT * FROM ranked WHERE salary_rank = 1 ORDER BY dept;
--  name  | dept  | salary | avg_salary | salary_rank
--  Meera | HR    |  45000 |      43000 |           1
--  Neha  | IT    |  68000 |      60000 |           1
--  Arjun | Sales |  60000 |      47500 |           1
```

**In short:** a CTE is a named temporary result that the main query reads like a table.

## ===== HAVING Clause =====
**HAVING** filters **groups** after `GROUP BY` has made them. It usually checks an aggregate like `SUM`, `COUNT` or `AVG`.

- If there is **no `GROUP BY`**, the whole table is treated as **one group**. Then the `SELECT` list and `HAVING` can only use aggregates.

### Syntax
```sql
-- no-run
SELECT column, AGGREGATE(column2)
FROM table_name
GROUP BY column
HAVING condition_on_aggregate;
```

### WHERE vs HAVING
| | WHERE | HAVING |
|---|---|---|
| Filters | single **rows** | **groups** |
| Runs | before `GROUP BY` | after `GROUP BY` |
| Can use aggregates? | No | Yes |

### Demo: cities with at least 2 employees
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT city, COUNT(*) AS staff
FROM employees
GROUP BY city
HAVING COUNT(*) >= 2
ORDER BY city;
--  city  | staff
--  Delhi |     2
--  Pune  |     3
```

### Example 1: filter on the total salary of the whole table
Some tutorials write `GROUP BY (SELECT 1)` to make "one group". This trick is **not portable** and can fail in some databases (PostgreSQL 17 happens to accept it). The clean way is to **leave out `GROUP BY`**: the whole table is then one group.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT SUM(salary) AS total_salary
FROM employees
HAVING SUM(salary) >= 300000;
--  total_salary
--        301000
```

### Example 2: departments with average salary above 45000
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT dept, ROUND(AVG(salary), 2) AS avg_salary
FROM employees
GROUP BY dept
HAVING AVG(salary) > 45000
ORDER BY dept;
--  dept  | avg_salary
--  IT    |   60000.00
--  Sales |   47500.00
```

### Examples 3, 4, 5: HAVING without GROUP BY (one group)
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

-- 3) maximum salary, shown only if it is above 65000
SELECT MAX(salary) AS max_salary FROM employees HAVING MAX(salary) > 65000;
--  68000

-- 4) minimum age, shown only if it is below 25
SELECT MIN(age) AS youngest FROM employees HAVING MIN(age) < 25;
--  22

-- 5) two conditions joined with AND
SELECT SUM(salary) AS total, ROUND(AVG(salary), 2) AS average
FROM employees
HAVING SUM(salary) > 250000 AND AVG(salary) > 50000;
--  total  | average
--  301000 | 50166.67

-- if the condition is false, you get 0 rows (not a row with NULL)
SELECT MAX(salary) FROM employees HAVING MAX(salary) > 100000;
-- (0 rows)
```

**In short:** `WHERE` filters rows, `HAVING` filters groups.

## ===== ORDER BY Clause =====
**ORDER BY** sorts the result. `ASC` = ascending (small → big, A → Z). `DESC` = descending. **ASC is the default.** You can sort on one column or several.

### Syntax
```sql
-- no-run
SELECT columns FROM table_name
ORDER BY column1 [ASC | DESC], column2 [ASC | DESC];
```

### Example 1: one column
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT name, salary FROM employees ORDER BY salary DESC;
--  Neha  | 68000
--  Arjun | 60000
--  Asha  | 52000
--  Meera | 45000
--  Ravi  | 41000
--  Karan | 35000

SELECT name, salary FROM employees ORDER BY salary ASC LIMIT 2;   -- ASC (default)
--  Karan | 35000
--  Ravi  | 41000
```

### Example 2: several columns
The second column is used only to **break ties** in the first column.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT dept, name, salary
FROM employees
ORDER BY dept ASC, salary DESC;
--  dept  | name  | salary
--  HR    | Meera |  45000
--  HR    | Ravi  |  41000
--  IT    | Neha  |  68000
--  IT    | Asha  |  52000
--  Sales | Arjun |  60000
--  Sales | Karan |  35000
```

### Sorting by column number
You can write the **position** of a column in the `SELECT` list instead of its name. `ORDER BY 1` = sort by the first selected column. It is short, but it breaks easily if someone changes the `SELECT` list.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT name, age FROM employees ORDER BY 2 DESC LIMIT 3;   -- 2 = age
--  Arjun | 35
--  Neha  | 31
--  Ravi  | 29
```

### NULLs in ORDER BY (my addition)
In PostgreSQL, `NULL` counts as **larger** than every value: it comes **last** in `ASC` and **first** in `DESC`. Change it with `NULLS FIRST` / `NULLS LAST`.
```sql
DROP TABLE IF EXISTS scores CASCADE;
CREATE TABLE scores (name text, marks int);
INSERT INTO scores VALUES ('Asha', 80), ('Ravi', NULL), ('Neha', 95);

SELECT name, marks FROM scores ORDER BY marks DESC;
--  Ravi |
--  Neha | 95
--  Asha | 80

SELECT name, marks FROM scores ORDER BY marks DESC NULLS LAST;
--  Neha | 95
--  Asha | 80
--  Ravi |
```

**In short:** without `ORDER BY`, the row order is **not guaranteed**.

## ===== GROUP BY Clause =====
**GROUP BY** puts rows with the **same value(s)** into one group. It is used with aggregate functions: `COUNT`, `SUM`, `AVG`, `MAX`, `MIN`. You get **one output row per group**.

### Syntax
```sql
-- no-run
SELECT column1, AGGREGATE(column2)
FROM table_name
WHERE condition          -- optional, filters rows BEFORE grouping
GROUP BY column1, column3;
```

### Intro example: total salary per department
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

### Example 1 and 2: group by one column, then by two columns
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

### HAVING with GROUP BY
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

### The GROUP BY rule (my addition)
Every column in `SELECT` must be **either inside an aggregate** or **listed in `GROUP BY`**. Otherwise the database does not know which value of the group to show.
```sql
-- no-run
SELECT dept, name, SUM(salary) FROM employees GROUP BY dept;
-- ERROR:  column "employees.name" must appear in the GROUP BY clause or be used in an aggregate function
```

**In short:** `GROUP BY` turns many rows into one row per group.

## ===== LIMIT Clause =====
**LIMIT** returns only **some** of the rows. It is useful for big tables, "top N" lists and paging.

### Syntax
```sql
-- no-run
SELECT columns
FROM table_name
WHERE condition
ORDER BY column
LIMIT row_count OFFSET skip_count;
```
- **row_count** – how many rows to return.
- **offset** – how many rows to skip first (default 0).

### Example 1: basic LIMIT (no ORDER BY)
Without `ORDER BY`, **which** rows you get is not guaranteed. On a fresh small table it is often insertion order, but never rely on it.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT id, name FROM employees LIMIT 3;
--  1 | Asha
--  2 | Ravi
--  3 | Neha     (any 3 rows are allowed here)
```

### Example 2: LIMIT with ORDER BY (top N)
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

-- the 3 oldest employees
SELECT name, age FROM employees ORDER BY age DESC LIMIT 3;
--  Arjun | 35
--  Neha  | 31
--  Ravi  | 29
```

### LIMIT with OFFSET
Skip some rows, then return a fixed number. This is simple **paging**.
```
 sorted by age:  Karan 22 | Asha 24 | Meera 27 | Ravi 29 | Neha 31 | Arjun 35
                 \___ OFFSET 2 ___/   \__ LIMIT 2 __/
                     (skipped)          (returned)
```
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT name, age FROM employees ORDER BY age LIMIT 2 OFFSET 2;
--  Meera | 27
--  Ravi  | 29
```
MySQL also has a short comma form. Watch the order: **offset first, then count**.
```sql
-- no-run
-- MySQL only: LIMIT offset, count
SELECT name, age FROM employees ORDER BY age LIMIT 2, 2;   -- skip 2, return 2
```

### Nth highest or lowest value
To get the **Nth** value: sort, skip **N-1** rows, take **1** row. The correct order of words is `ORDER BY age DESC` (column first, then direction).
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

-- 3rd highest age: skip 2, take 1
SELECT name, age FROM employees ORDER BY age DESC LIMIT 1 OFFSET 2;
--  Ravi | 29

-- (my addition) if values can repeat, take DISTINCT values first
SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 2;
--  52000
```

### LIMIT with WHERE
Order of work: **filter → sort → limit**. Example: the youngest employee among ids below 4.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT id, name, age FROM employees WHERE id < 4 ORDER BY age LIMIT 1;
--  1 | Asha | 24
-- (LIMIT 1 OFFSET 1 would give the SECOND youngest, Ravi - be careful with offsets)
```

### Restrictions on LIMIT
Some database systems put limits on where `LIMIT` may appear:
- not inside a **view definition**;
- not inside **nested `SELECT`s**, except a subquery used as a table in `FROM`;
- not inside a `SELECT` used as an expression in a single-row `SELECT` inside stored procedure code (this rule comes from Informix's SPL language).

PostgreSQL does **not** have these limits (my addition): `LIMIT` works in views and in subqueries.
```sql
DROP VIEW IF EXISTS top_two CASCADE;
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

CREATE VIEW top_two AS SELECT name, salary FROM employees ORDER BY salary DESC LIMIT 2;
SELECT * FROM top_two;
--  Neha  | 68000
--  Arjun | 60000

SELECT name FROM employees
WHERE id IN (SELECT id FROM employees ORDER BY age LIMIT 2)
ORDER BY name;
--  Asha
--  Karan
```

**In short:** always pair `LIMIT` with `ORDER BY` if you care which rows you get.

## ===== DISTINCT Clause =====
**DISTINCT** removes **duplicate rows** from the result, so each value (or combination) shows once.

### Syntax
```sql
-- no-run
SELECT DISTINCT column1, column2 FROM table_name;
```
With **several columns**, DISTINCT looks at the **whole combination**, not each column alone. `('Asha', 20)` and `('Asha', 21)` are two different rows.

### Intro example: unique departments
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

### Examples 1 to 5 (a table with duplicates on purpose)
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

### DISTINCT ON (my addition, PostgreSQL only)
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

## ===== TOP, LIMIT and FETCH FIRST =====
All three **limit the number of rows** returned. Each database uses a different keyword.

| Keyword | Databases |
|---|---|
| `TOP` | SQL Server, Sybase, MS Access |
| `LIMIT` | MySQL, PostgreSQL, SQLite |
| `FETCH FIRST` | Oracle, DB2, PostgreSQL (it is the SQL standard form) |

### SELECT TOP (SQL Server / MS Access)
```sql
-- no-run
-- SQL Server syntax
SELECT TOP number | percent column_list
FROM table_name
WHERE condition
ORDER BY column ASC | DESC;
```
- **column_list** – columns to return.
- **number** – how many rows. With `PERCENT`, a share of all rows.
- `WHERE` and `ORDER BY` are optional.

```sql
-- no-run
-- SQL Server examples
SELECT TOP 4 * FROM employees;                                -- 1) any 4 rows (no order)
SELECT TOP 3 * FROM employees ORDER BY salary DESC;           -- 2) 3 highest salaries
SELECT TOP 2 * FROM employees WHERE city = 'Pune' ORDER BY age;  -- 3) filter, then limit
SELECT TOP 50 PERCENT * FROM employees;                       -- 4) half of the rows
```

### LIMIT (MySQL, PostgreSQL, SQLite)
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

-- 1) basic: 3 highest salaries
SELECT name, salary FROM employees ORDER BY salary DESC LIMIT 3;
--  Neha  | 68000
--  Arjun | 60000
--  Asha  | 52000

-- 2) with WHERE: 2 youngest people in Pune
SELECT name, age FROM employees WHERE city = 'Pune' ORDER BY age LIMIT 2;
--  Karan | 22
--  Asha  | 24

-- 3) with OFFSET: page 2 when each page has 2 rows
SELECT id, name FROM employees ORDER BY id LIMIT 2 OFFSET 2;
--  3 | Neha
--  4 | Karan
```

### FETCH FIRST (Oracle, DB2, PostgreSQL)
It comes after `ORDER BY` (and after `WHERE`): `FETCH FIRST n ROWS ONLY`. `ROW` and `ROWS` mean the same thing.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

-- 1) first 3 rows
SELECT id, name FROM employees ORDER BY id FETCH FIRST 3 ROWS ONLY;
--  1 | Asha
--  2 | Ravi
--  3 | Neha

-- 3) with WHERE, a single row: highest-paid person in Delhi
SELECT name, salary FROM employees WHERE city = 'Delhi'
ORDER BY salary DESC FETCH FIRST 1 ROW ONLY;
--  Arjun | 60000

-- (my addition) paging in standard form
SELECT id, name FROM employees ORDER BY id OFFSET 2 ROWS FETCH NEXT 2 ROWS ONLY;
--  3 | Neha
--  4 | Karan
```

**2) FETCH FIRST ... PERCENT** – Oracle can return a percentage of rows. PostgreSQL has no `PERCENT` option, so compute the count yourself:
```sql
-- no-run
-- Oracle syntax
SELECT * FROM employees ORDER BY salary DESC FETCH FIRST 50 PERCENT ROWS ONLY;
```
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

-- PostgreSQL: top 50% by salary (6 rows -> 3 rows)
SELECT name, salary FROM employees
ORDER BY salary DESC
LIMIT (SELECT CEIL(COUNT(*) * 0.5) FROM employees);
--  Neha  | 68000
--  Arjun | 60000
--  Asha  | 52000
```
MySQL does **not** support `FETCH FIRST`; use `LIMIT` there.

### WITH TIES (my addition)
`FETCH FIRST n ROWS WITH TIES` also returns rows that **tie** with the last one. Needs `ORDER BY`.
```sql
DROP TABLE IF EXISTS marks CASCADE;
CREATE TABLE marks (name text, score int);
INSERT INTO marks VALUES ('Asha',90),('Ravi',85),('Neha',85),('Karan',70);

SELECT name, score FROM marks ORDER BY score DESC FETCH FIRST 2 ROWS WITH TIES;
--  Asha  | 90
--  Ravi  | 85
--  Neha  | 85     <- included because it ties with row 2
```

### Same thing in SQL Server / MySQL / PostgreSQL / Oracle
| Task | SQL Server | MySQL | PostgreSQL | Oracle 12c+ |
|---|---|---|---|---|
| first 3 rows | `SELECT TOP 3 ...` | `... LIMIT 3` | `... LIMIT 3` or `FETCH FIRST 3 ROWS ONLY` | `FETCH FIRST 3 ROWS ONLY` |
| skip 2, take 3 | `OFFSET 2 ROWS FETCH NEXT 3 ROWS ONLY` | `LIMIT 2, 3` or `LIMIT 3 OFFSET 2` | `LIMIT 3 OFFSET 2` | `OFFSET 2 ROWS FETCH NEXT 3 ROWS ONLY` |
| top 50 % | `TOP 50 PERCENT` | not built in | not built in (compute count) | `FETCH FIRST 50 PERCENT ROWS ONLY` |

**In short:** same idea, three spellings; `FETCH FIRST` is the standard one.

## ===== SQL Aliases =====
An **alias** is a **temporary name** for a column or a table. It exists only while the query runs. Aliases make long names short and output headings readable.

### Column aliases
A column alias renames a column **in the output only**; the real table does not change. Good for aggregate results, calculated columns and nicer headings. The word `AS` is **optional**.
```sql
-- no-run
SELECT column_name AS alias_name FROM table_name;
SELECT column_name alias_name FROM table_name;     -- AS left out
```
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (id int PRIMARY KEY, name text, age int, city text);
INSERT INTO customers VALUES
 (1,'Asha',24,'Pune'),(2,'Ravi',29,'Delhi'),(3,'Neha',24,'Pune'),
 (4,'Karan',22,'Mumbai'),(5,'Meera',29,'Delhi'),(6,'Arjun',21,'Pune');

SELECT id AS customer_no, name FROM customers ORDER BY id LIMIT 2;
--  customer_no | name
--            1 | Asha
--            2 | Ravi

-- alias on a calculation, AS left out, and an alias with a space (double quotes) (my addition)
SELECT COUNT(*) total, ROUND(AVG(age), 1) AS "Average Age" FROM customers;
--  total | Average Age
--      6 |        24.8
```

### Table aliases
A table alias gives a table a **short name** for one query. It is needed when the **same table appears twice** (a **self join**).

Example: find customers who have the **same age and city** as another customer (different id).
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (id int PRIMARY KEY, name text, age int, city text);
INSERT INTO customers VALUES
 (1,'Asha',24,'Pune'),(2,'Ravi',29,'Delhi'),(3,'Neha',24,'Pune'),
 (4,'Karan',22,'Mumbai'),(5,'Meera',29,'Delhi'),(6,'Arjun',21,'Pune');

SELECT DISTINCT c1.name, c1.age, c1.city
FROM customers AS c1
JOIN customers AS c2
  ON c1.age = c2.age AND c1.city = c2.city AND c1.id <> c2.id
ORDER BY c1.name;
--  Asha  | 24 | Pune
--  Meera | 29 | Delhi
--  Neha  | 24 | Pune
--  Ravi  | 29 | Delhi
```
`c1` and `c2` are two "copies" of the same table. `c1.id <> c2.id` stops a row from matching itself.

### Column and table aliases together
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (id int PRIMARY KEY, name text, age int, city text);
INSERT INTO customers VALUES
 (1,'Asha',24,'Pune'),(2,'Ravi',29,'Delhi'),(3,'Neha',24,'Pune'),
 (4,'Karan',22,'Mumbai'),(5,'Meera',29,'Delhi'),(6,'Arjun',21,'Pune');

SELECT c.name AS customer, c.city AS location
FROM customers AS c
WHERE c.age >= 24
ORDER BY c.id;
--  customer | location
--  Asha     | Pune
--  Ravi     | Delhi
--  Neha     | Pune
--  Meera    | Delhi
```

Remember (my addition): a column alias **cannot** be used in `WHERE` (and in PostgreSQL not in `HAVING` either), but it **can** be used in `ORDER BY` (see the execution order at the top). PostgreSQL also accepts an output alias in `GROUP BY`; that is a convenience, not standard SQL.

**In short:** aliases are nicknames that live only inside one query.

## ===== Mini project: Social Media Data Analysis =====
My own small schema for a photo/video sharing app. Goal: use the clauses of this section (`WHERE`, `WITH`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`, `DISTINCT`, `FETCH ... WITH TIES`, aliases) to answer real questions.

```
 users (user_id PK, username, city, joined_on)
   |1
   |        posts (post_id PK, user_id FK, posted_on, topic, content_type)
   +----< posts
            |1
            +----< likes    (post_id FK, user_id FK)       one row per like
            +----< comments (comment_id PK, post_id FK, user_id FK, body)
```

The whole project is one block so it runs on its own. Results are under each query.

```sql
DROP TABLE IF EXISTS comments, likes, posts, users CASCADE;
CREATE TABLE users (user_id int PRIMARY KEY, username text NOT NULL, city text, joined_on date);
CREATE TABLE posts (post_id int PRIMARY KEY, user_id int REFERENCES users, posted_on date,
                    topic text, content_type text);
CREATE TABLE likes (post_id int REFERENCES posts, user_id int REFERENCES users,
                    PRIMARY KEY (post_id, user_id));
CREATE TABLE comments (comment_id int PRIMARY KEY, post_id int REFERENCES posts,
                       user_id int REFERENCES users, body text);

INSERT INTO users VALUES
 (1,'asha_k','Pune','2024-01-10'),(2,'ravi_s','Delhi','2024-02-15'),
 (3,'neha_m','Mumbai','2024-03-01'),(4,'karan_p','Pune','2024-05-20'),
 (5,'meera_j','Delhi','2024-06-11');
INSERT INTO posts VALUES
 (101,1,'2024-07-01','travel','photo'),(102,1,'2024-07-03','food','video'),
 (103,2,'2024-07-02','tech','text'),  (104,3,'2024-07-05','travel','video'),
 (105,3,'2024-07-06','food','photo'), (106,3,'2024-07-08','tech','video'),
 (107,4,'2024-07-09','food','text'),  (108,5,'2024-07-10','travel','photo');
INSERT INTO likes VALUES
 (101,2),(101,3),(101,4),(102,2),(102,3),(103,1),(103,3),(103,4),(103,5),
 (104,1),(104,2),(104,4),(104,5),(105,1),(106,1),(106,2),(106,5),(108,1),(108,3);
INSERT INTO comments VALUES
 (1,101,2,'Nice place'),(2,103,1,'Useful tip'),(3,104,2,'Wow'),
 (4,104,5,'Where is this?'),(5,106,4,'Great demo'),(6,108,3,'Love it');

-- Q1. How many posts did each user make? (GROUP BY + ORDER BY two keys)
SELECT u.username, COUNT(p.post_id) AS posts
FROM users AS u
LEFT JOIN posts AS p ON p.user_id = u.user_id
GROUP BY u.username
ORDER BY posts DESC, u.username;
--  neha_m  | 3
--  asha_k  | 2
--  karan_p | 1
--  meera_j | 1
--  ravi_s  | 1

-- Q2. Top 3 most-liked posts (LIMIT cuts a tie!)
SELECT post_id, COUNT(*) AS like_count
FROM likes
GROUP BY post_id
ORDER BY like_count DESC, post_id
LIMIT 3;
--  103 | 4
--  104 | 4
--  101 | 3

-- Q3. Same question, but keep ties with the 3rd place (FETCH ... WITH TIES)
SELECT post_id, COUNT(*) AS like_count
FROM likes
GROUP BY post_id
ORDER BY like_count DESC
FETCH FIRST 3 ROWS WITH TIES;
--  104 | 4
--  103 | 4
--  106 | 3
--  101 | 3      (order inside a tie is not fixed; adding post_id to ORDER BY would remove the ties, so sort again in an outer query if you need a fixed order)

-- Q4. Engagement (likes + comments) per topic, using CTEs
WITH like_counts AS (
    SELECT post_id, COUNT(*) AS n FROM likes GROUP BY post_id
),
comment_counts AS (
    SELECT post_id, COUNT(*) AS n FROM comments GROUP BY post_id
)
SELECT p.topic,
       SUM(COALESCE(l.n, 0)) AS likes,
       SUM(COALESCE(c.n, 0)) AS comments,
       SUM(COALESCE(l.n, 0) + COALESCE(c.n, 0)) AS engagement
FROM posts AS p
LEFT JOIN like_counts AS l ON l.post_id = p.post_id
LEFT JOIN comment_counts AS c ON c.post_id = p.post_id
GROUP BY p.topic
ORDER BY engagement DESC;
--  travel |     9 |        4 |         13
--  tech   |     7 |        2 |          9
--  food   |     3 |        0 |          3

-- Q5. Creators who received at least 4 likes in total (HAVING)
SELECT u.username, COUNT(l.user_id) AS likes_received
FROM users AS u
JOIN posts AS p ON p.user_id = u.user_id
LEFT JOIN likes AS l ON l.post_id = p.post_id
GROUP BY u.username
HAVING COUNT(l.user_id) >= 4
ORDER BY likes_received DESC;
--  neha_m | 8
--  asha_k | 5
--  ravi_s | 4

-- Q6. Which cities have users who post videos? (WHERE + DISTINCT)
SELECT DISTINCT u.city
FROM users AS u
JOIN posts AS p ON p.user_id = u.user_id
WHERE p.content_type = 'video'
ORDER BY u.city;
--  Mumbai
--  Pune

-- Q7. Average likes per post, by content type (CTE + GROUP BY)
WITH per_post AS (
    SELECT p.post_id, p.content_type, COUNT(l.user_id) AS n
    FROM posts AS p
    LEFT JOIN likes AS l ON l.post_id = p.post_id
    GROUP BY p.post_id, p.content_type
)
SELECT content_type, ROUND(AVG(n), 2) AS avg_likes
FROM per_post
GROUP BY content_type
ORDER BY avg_likes DESC, content_type;
--  video | 3.00
--  photo | 2.00
--  text  | 2.00

-- Q8. Most active commenter (GROUP BY + ORDER BY + LIMIT 1)
SELECT u.username, COUNT(*) AS comments_written
FROM comments AS c
JOIN users AS u ON u.user_id = c.user_id
GROUP BY u.username
ORDER BY comments_written DESC, u.username
LIMIT 1;
--  ravi_s | 2

-- Q9. Feed paging: newest posts first, page 2, 3 posts per page (LIMIT + OFFSET)
SELECT post_id, posted_on, topic
FROM posts
ORDER BY posted_on DESC
LIMIT 3 OFFSET 3;
--  105 | 2024-07-06 | food
--  104 | 2024-07-05 | travel
--  102 | 2024-07-03 | food
```

What I practised: `WHERE` filters rows before grouping (Q6), `HAVING` filters groups (Q5), CTEs split a hard question into steps (Q4, Q7), and `LIMIT` vs `WITH TIES` changes the answer when values tie (Q2 vs Q3).

### One line to remember
Clauses run in the order **FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT**; `WHERE` filters rows, `HAVING` filters groups, and only `ORDER BY` makes the row order (and so `LIMIT`) predictable.

## Practice questions

**1.** Why does `SELECT name, salary*12 AS yearly FROM employees WHERE yearly > 600000;` fail, while the same alias works in `ORDER BY`?
<details><summary>Answer</summary>

`WHERE` runs (step 2) before `SELECT` (step 5), so the alias `yearly` does not exist yet. `ORDER BY` runs after `SELECT` (step 7), so the alias is known. Fix: `WHERE salary * 12 > 600000`, or compute it in a CTE first.
</details>

**2.** Write a query to show departments that have **more than 1 employee earning over 40000**.
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT dept, COUNT(*) AS cnt
FROM employees
WHERE salary > 40000          -- row filter first
GROUP BY dept
HAVING COUNT(*) > 1           -- group filter after
ORDER BY dept;
--  HR | 2
--  IT | 2
```
Sales is gone because Karan (35000) was removed by `WHERE`, leaving only 1 row in that group.
</details>

**3.** Get the **2nd highest salary** using `LIMIT/OFFSET`, and say what can go wrong.
<details><summary>Answer</summary>

`SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;` → 60000. Without `DISTINCT`, if two people share the top salary, `OFFSET 1` returns the top salary again. Without `ORDER BY`, the result is random.
</details>

**4.** What is the difference between `SELECT DISTINCT a, b` and `SELECT DISTINCT a`?
<details><summary>Answer</summary>

`DISTINCT a, b` removes rows only when the **pair** (a, b) repeats, so the same `a` can appear several times with different `b` values. `DISTINCT a` returns each `a` once.
</details>
