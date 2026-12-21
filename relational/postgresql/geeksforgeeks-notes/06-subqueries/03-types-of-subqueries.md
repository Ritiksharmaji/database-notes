# Types of Subqueries
> Part of **Subqueries** (GeeksforGeeks PostgreSQL tutorial, section 6). Notes are in my own words.

| Type | Returns | Used with | Runs |
|---|---|---|---|
| **Single-row** (scalar) | one value (1 row, 1 column) | `=`, `<>`, `>`, `<`, `>=`, `<=` | once |
| **Multi-row** | one column, many rows | `IN`, `ANY`, `ALL` | once |
| **Correlated** | depends on the current outer row | any operator, `EXISTS` | (logically) once **per outer row** |

## 1. Single-row subquery
Returns exactly **one value**, so you can compare with normal operators.

```sql
-- no-run
WHERE column = (SELECT MAX(column) FROM table_name);
```

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, department text, salary int);
INSERT INTO employees VALUES
  (1, 'Asha', 'IT', 85000), (2, 'Ravi', 'IT', 62000), (3, 'Neha', 'Sales', 48000),
  (4, 'Karan', 'Sales', 55000), (5, 'Diya', 'HR', 40000), (6, 'Om', 'Finance', 70000),
  (7, 'Meera', 'HR', 45000), (8, 'Arjun', 'Finance', 52000);

-- who earns the highest salary?
SELECT employee_name, salary
FROM employees
WHERE salary = (SELECT MAX(salary) FROM employees);
--  employee_name | salary
-- ---------------+--------
--  Asha          |  85000

-- a scalar subquery that finds no row gives NULL (my addition)
SELECT (SELECT salary FROM employees WHERE employee_name = 'Nobody') AS result;
--  result
-- --------
--  (null)
```
Steps:
1. The inner query runs: `MAX(salary)` = 85000.
2. The outer query becomes `WHERE salary = 85000`.
3. Asha's row is returned (if two people shared the top salary, both would be).

If the subquery returns **more than one row**, Postgres stops with an error (my addition):
```sql
-- no-run
SELECT employee_name FROM employees
WHERE salary = (SELECT salary FROM employees WHERE department = 'IT');
-- ERROR:  more than one row returned by a subquery used as an expression
```
Fix: use `IN` / `= ANY` (many values), or make the subquery return one value (`MAX`, `LIMIT 1`, a unique key).

## 2. Multi-row subquery
Returns **many rows** (one column). Use `IN`, `ANY` or `ALL`.

```sql
-- no-run
WHERE column IN (SELECT ...);
```

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, department text, salary int);
CREATE TABLE departments (dept_id int PRIMARY KEY, department_name text, location text);
INSERT INTO employees VALUES
  (1, 'Asha', 'IT', 85000), (2, 'Ravi', 'IT', 62000), (3, 'Neha', 'Sales', 48000),
  (4, 'Karan', 'Sales', 55000), (5, 'Diya', 'HR', 40000), (6, 'Om', 'Finance', 70000),
  (7, 'Meera', 'HR', 45000), (8, 'Arjun', 'Finance', 52000);
INSERT INTO departments VALUES (1, 'IT', 'Pune'), (2, 'Sales', 'Mumbai'), (3, 'HR', 'Pune'), (4, 'Finance', 'Delhi');

-- employees whose department is located in Pune
SELECT employee_name, department
FROM employees
WHERE department IN (SELECT department_name FROM departments WHERE location = 'Pune')
ORDER BY emp_id;
--  employee_name | department
-- ---------------+------------
--  Asha          | IT
--  Ravi          | IT
--  Diya          | HR
--  Meera         | HR
```
Steps:
1. Inner query: departments in Pune -> `('IT', 'HR')`.
2. Outer query: `WHERE department IN ('IT', 'HR')`.

## 3. Correlated subquery
A **correlated** subquery **uses a column of the outer query**. So it cannot run alone; logically it runs **once for each outer row**, with that row's values plugged in.

Features:
- Refers to columns of the **outer** query (here `e.department`).
- Is evaluated **for each row** the outer query looks at.
- Good for **row-by-row** comparisons such as "compared with **my own** group".

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, department text, salary int);
INSERT INTO employees VALUES
  (1, 'Asha', 'IT', 85000), (2, 'Ravi', 'IT', 62000), (3, 'Neha', 'Sales', 48000),
  (4, 'Karan', 'Sales', 55000), (5, 'Diya', 'HR', 40000), (6, 'Om', 'Finance', 70000),
  (7, 'Meera', 'HR', 45000), (8, 'Arjun', 'Finance', 52000);

-- employees who earn more than the average of THEIR OWN department
SELECT e.employee_name, e.department, e.salary
FROM employees e
WHERE e.salary > (SELECT AVG(x.salary)
                  FROM employees x
                  WHERE x.department = e.department)   -- link to the outer row
ORDER BY e.emp_id;
--  employee_name | department | salary
-- ---------------+------------+--------
--  Asha          | IT         |  85000
--  Karan         | Sales      |  55000
--  Om            | Finance    |  70000
--  Meera         | HR         |  45000
```

What happens row by row:
```
outer row             inner query runs with...         dept avg   salary > avg ?
Asha   IT     85000   x.department = 'IT'              73500      yes -> keep
Ravi   IT     62000   x.department = 'IT'              73500      no
Neha   Sales  48000   x.department = 'Sales'           51500      no
Karan  Sales  55000   x.department = 'Sales'           51500      yes -> keep
Diya   HR     40000   x.department = 'HR'              42500      no
Om     Finance 70000  x.department = 'Finance'         61000      yes -> keep
Meera  HR     45000   x.department = 'HR'              42500      yes -> keep
Arjun  Finance 52000  x.department = 'Finance'         61000      no
```
**Aliases** (`e`, `x`) are important here: they tell Postgres which `employees` you mean in each place.

**Performance (my addition):** "once per row" is the logical meaning. The Postgres planner often rewrites correlated `EXISTS`/`IN` subqueries into joins, and it caches results in some cases. For big tables, check with `EXPLAIN`; a `JOIN` to a pre-grouped subquery is often faster than a correlated scalar subquery.

---
← [Where a Subquery Can Go](02-where-a-subquery-can-go.md) | [Section overview](README.md) · [Quick view](notes.md) | [Subquery Examples: WHERE, UPDATE, DELETE, FROM](04-subquery-examples-where-update-delete-from.md) →
