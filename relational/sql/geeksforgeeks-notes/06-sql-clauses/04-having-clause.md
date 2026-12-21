# HAVING Clause
> Part of **SQL Clauses** (GeeksforGeeks SQL tutorial, section 6). Notes are in my own words.

**HAVING** filters **groups** after `GROUP BY` has made them. It usually checks an aggregate like `SUM`, `COUNT` or `AVG`.

- If there is **no `GROUP BY`**, the whole table is treated as **one group**. Then the `SELECT` list and `HAVING` can only use aggregates.

## Syntax
```sql
-- no-run
SELECT column, AGGREGATE(column2)
FROM table_name
GROUP BY column
HAVING condition_on_aggregate;
```

## WHERE vs HAVING
| | WHERE | HAVING |
|---|---|---|
| Filters | single **rows** | **groups** |
| Runs | before `GROUP BY` | after `GROUP BY` |
| Can use aggregates? | No | Yes |

## Demo: cities with at least 2 employees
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

## Example 1: filter on the total salary of the whole table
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

## Example 2: departments with average salary above 45000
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

## Examples 3, 4, 5: HAVING without GROUP BY (one group)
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

---
← [WITH Clause (CTE)](03-with-clause.md) | [Section overview](README.md) · [Quick view](notes.md) | [ORDER BY Clause](05-order-by-clause.md) →
