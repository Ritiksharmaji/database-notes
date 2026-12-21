# WITH Clause (CTE)
> Part of **SQL Clauses** (GeeksforGeeks SQL tutorial, section 6). Notes are in my own words.

The **WITH** clause creates a **Common Table Expression (CTE)**: a **named, temporary result** that lives only while one query runs. It makes long queries easier to read, maintain and reuse.

## Parts of a WITH clause
1. **WITH** – starts the CTE.
2. **Name** – your own name for the temporary result.
3. **AS** – links the name to its query.
4. **( ... )** – brackets around the inner query.
5. **Inner query** – usually a `SELECT` that produces the rows.

Then the **main query** uses the CTE name just like a table.

## Syntax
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

## Example 1: employees earning more than the average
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

## Example 2: employees with the lowest salary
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

## Nested (chained) WITH clauses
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

---
← [WHERE Clause](02-where-clause.md) | [Section overview](README.md) · [Quick view](notes.md) | [HAVING Clause](04-having-clause.md) →
