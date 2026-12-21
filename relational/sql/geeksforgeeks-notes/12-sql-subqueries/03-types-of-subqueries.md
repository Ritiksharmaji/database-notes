# Types of Subqueries
> Part of **SQL Subqueries** (GeeksforGeeks SQL tutorial, section 12). Notes are in my own words.

| Type | Returns | Used with | Runs |
|---|---|---|---|
| **Single-row** (scalar) | at most **one row** | `=`, `<`, `>`, `<=`, `>=`, `<>` | once |
| **Multi-row** | **many rows** | `IN`, `NOT IN`, `ANY`, `ALL`, `EXISTS` | once |
| **Correlated** | depends on the outer row | any of the above | **once per outer row** |

(Some books also name a **multi-column** subquery, e.g. `WHERE (a, b) IN (SELECT x, y ...)`. (my addition))

The examples below use these two tables:

```
 departments                         employees
 +---------+-----------+--------+    +--------+-------+---------+--------+
 | dept_id | dept_name | city   |    | emp_id | name  | dept_id | salary |
 +---------+-----------+--------+    +--------+-------+---------+--------+
 |   10    | IT        | Pune   |    |   1    | Asha  |   10    | 90000  |
 |   20    | HR        | Delhi  |    |   2    | Ravi  |   10    | 60000  |
 |   30    | Sales     | Pune   |    |   3    | Neha  |   20    | 50000  |
 +---------+-----------+--------+    |   4    | Karan |   20    | 40000  |
                                     |   5    | Pooja |   30    | 90000  |
                                     |   6    | Imran |   30    | 50000  |
                                     +--------+-------+---------+--------+
```

## Single-row subquery
Returns **one row**. With a plain comparison operator (`=`, `>` ...) it must also return **one column**.

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name TEXT, city TEXT);
CREATE TABLE employees (emp_id INT PRIMARY KEY, name TEXT, dept_id INT REFERENCES departments, salary INT);
INSERT INTO departments VALUES (10, 'IT', 'Pune'), (20, 'HR', 'Delhi'), (30, 'Sales', 'Pune');
INSERT INTO employees VALUES
 (1, 'Asha', 10, 90000), (2, 'Ravi', 10, 60000), (3, 'Neha', 20, 50000),
 (4, 'Karan', 20, 40000), (5, 'Pooja', 30, 90000), (6, 'Imran', 30, 50000);

-- who has the highest salary? (could be more than one person)
SELECT * FROM employees
WHERE salary = (SELECT MAX(salary) FROM employees)
ORDER BY emp_id;
-- result:
--  emp_id | name  | dept_id | salary
-- --------+-------+---------+--------
--       1 | Asha  |      10 |  90000
--       5 | Pooja |      30 |  90000
```

If a "single-row" subquery returns **more than one row**, you get an error (my addition):

```sql
-- no-run
-- same tables as above; two departments are in Pune
SELECT * FROM employees
WHERE dept_id = (SELECT dept_id FROM departments WHERE city = 'Pune');
-- ERROR:  more than one row returned by a subquery used as an expression
```

Fix: use `IN` instead of `=` (that makes it a multi-row subquery).

## Multi-row subquery
Returns **many rows**, so you need an operator that works with a list: `IN`, `ANY`, `ALL`.

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name TEXT, city TEXT);
CREATE TABLE employees (emp_id INT PRIMARY KEY, name TEXT, dept_id INT REFERENCES departments, salary INT);
INSERT INTO departments VALUES (10, 'IT', 'Pune'), (20, 'HR', 'Delhi'), (30, 'Sales', 'Pune');
INSERT INTO employees VALUES
 (1, 'Asha', 10, 90000), (2, 'Ravi', 10, 60000), (3, 'Neha', 20, 50000),
 (4, 'Karan', 20, 40000), (5, 'Pooja', 30, 90000), (6, 'Imran', 30, 50000);

-- employees working in any department located in Pune
SELECT name FROM employees
WHERE dept_id IN (SELECT dept_id FROM departments WHERE city = 'Pune')
ORDER BY name;
-- inner query returns (10, 30)
-- result: Asha, Imran, Pooja, Ravi
```

## Correlated subquery
The inner query **uses a column of the outer row**, so it cannot run alone. It is run **again for every outer row**, which can be **slow** on large tables.

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name TEXT, city TEXT);
CREATE TABLE employees (emp_id INT PRIMARY KEY, name TEXT, dept_id INT REFERENCES departments, salary INT);
INSERT INTO departments VALUES (10, 'IT', 'Pune'), (20, 'HR', 'Delhi'), (30, 'Sales', 'Pune');
INSERT INTO employees VALUES
 (1, 'Asha', 10, 90000), (2, 'Ravi', 10, 60000), (3, 'Neha', 20, 50000),
 (4, 'Karan', 20, 40000), (5, 'Pooja', 30, 90000), (6, 'Imran', 30, 50000);

-- employees who earn more than the average of THEIR OWN department
SELECT e.name, e.dept_id, e.salary
FROM employees e
WHERE e.salary > (SELECT AVG(x.salary)
                  FROM employees x
                  WHERE x.dept_id = e.dept_id)   -- e.dept_id comes from the outer row
ORDER BY e.dept_id;
-- dept averages: 10 -> 75000, 20 -> 45000, 30 -> 70000
-- result:
--  name  | dept_id | salary
-- -------+---------+--------
--  Asha  |      10 |  90000
--  Neha  |      20 |  50000
--  Pooja |      30 |  90000
```

---
← [Where a Subquery Can Go](02-where-a-subquery-can-go.md) | [Section overview](README.md) · [Quick view](notes.md) | [Subquery Examples: WHERE, FROM and JOIN](04-subquery-examples-where-from-and-join.md) →
