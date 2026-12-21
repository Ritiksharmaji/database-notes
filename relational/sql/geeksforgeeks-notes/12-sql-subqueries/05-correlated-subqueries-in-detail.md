# Correlated Subqueries in Detail
> Part of **SQL Subqueries** (GeeksforGeeks SQL tutorial, section 12). Notes are in my own words.

A **correlated subquery** refers to a column from the outer query. So its result is **different for each outer row**, and it is evaluated **once per row** of the outer query.

## How it works (step by step)
1. Take **one row** from the outer query.
2. Run the subquery, using that row's values.
3. Use the subquery's answer to decide about that row (keep / drop / update ...).
4. Go to the next outer row and repeat.

```
 outer row: Asha (dept 10)  --> inner: AVG(salary) WHERE dept_id = 10 --> 75000 --> 90000 > 75000 keep
 outer row: Ravi (dept 10)  --> inner: AVG(salary) WHERE dept_id = 10 --> 75000 --> 60000 > 75000 drop
 outer row: Neha (dept 20)  --> inner: AVG(salary) WHERE dept_id = 20 --> 45000 --> 50000 > 45000 keep
 ...
```

## Syntax
```sql
-- no-run
-- syntax template
SELECT column1, column2, ...
FROM table1 outer_alias
WHERE column1 operator (SELECT column1
                        FROM table2
                        WHERE table2.expr = outer_alias.expr);
```

(my addition) Modern optimizers (PostgreSQL included) often **rewrite** a correlated subquery into a join, so "once per row" is the **meaning**, not always the real execution.

The examples use these tables (note `manager_id`: who is the boss of whom):

```
 departments                    employees
 +---------+-------------+      +--------+-------+---------+--------+------------+
 | dept_id | dept_name   |      | emp_id | name  | dept_id | salary | manager_id |
 +---------+-------------+      +--------+-------+---------+--------+------------+
 |  101    | Engineering |      |   1    | Asha  |  101    | 95000  |   NULL     |
 |  102    | Marketing   |      |   2    | Ravi  |  101    | 70000  |    1       |
 |  103    | Legal       |      |   3    | Neha  |  101    | 64000  |    1       |
 +---------+-------------+      |   4    | Karan |  102    | 58000  |   NULL     |
                                |   5    | Pooja |  102    | 52000  |    4       |
                                +--------+-------+---------+--------+------------+
```

## Example 1: compare each row with its own group
```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name TEXT);
CREATE TABLE employees (
    emp_id INT PRIMARY KEY, name TEXT, dept_id INT REFERENCES departments,
    salary NUMERIC(10,2), manager_id INT REFERENCES employees(emp_id));
INSERT INTO departments VALUES (101, 'Engineering'), (102, 'Marketing'), (103, 'Legal');
INSERT INTO employees VALUES
 (1, 'Asha', 101, 95000, NULL), (2, 'Ravi', 101, 70000, 1), (3, 'Neha', 101, 64000, 1),
 (4, 'Karan', 102, 58000, NULL), (5, 'Pooja', 102, 52000, 4);

SELECT e.name, e.salary, e.dept_id
FROM employees e
WHERE e.salary > (SELECT AVG(x.salary) FROM employees x WHERE x.dept_id = e.dept_id)
ORDER BY e.dept_id;
-- dept 101 avg = 76333.33, dept 102 avg = 55000
-- result:
--  name  |  salary  | dept_id
-- -------+----------+---------
--  Asha  | 95000.00 |     101
--  Karan | 58000.00 |     102
```

## Example 2: correlated subquery in UPDATE
Set the salary of everyone in department 101 to their **department average**, rounded to 2 decimals.

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name TEXT);
CREATE TABLE employees (
    emp_id INT PRIMARY KEY, name TEXT, dept_id INT REFERENCES departments,
    salary NUMERIC(10,2), manager_id INT REFERENCES employees(emp_id));
INSERT INTO departments VALUES (101, 'Engineering'), (102, 'Marketing'), (103, 'Legal');
INSERT INTO employees VALUES
 (1, 'Asha', 101, 95000, NULL), (2, 'Ravi', 101, 70000, 1), (3, 'Neha', 101, 64000, 1),
 (4, 'Karan', 102, 58000, NULL), (5, 'Pooja', 102, 52000, 4);

UPDATE employees e
SET salary = (SELECT ROUND(AVG(x.salary), 2)
              FROM employees x
              WHERE x.dept_id = e.dept_id)
WHERE e.dept_id = 101;

SELECT name, dept_id, salary FROM employees ORDER BY emp_id;
-- result:
--  name  | dept_id |  salary
-- -------+---------+----------
--  Asha  |     101 | 76333.33
--  Ravi  |     101 | 76333.33
--  Neha  |     101 | 76333.33
--  Karan |     102 | 58000.00
--  Pooja |     102 | 52000.00
```

The subquery sees the table **as it was before** the UPDATE started, so all three get the same average.

## Example 3: subquery in DELETE
Delete the employees of department 101 who are **not managers** (nobody reports to them).

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name TEXT);
CREATE TABLE employees (
    emp_id INT PRIMARY KEY, name TEXT, dept_id INT REFERENCES departments,
    salary NUMERIC(10,2), manager_id INT REFERENCES employees(emp_id));
INSERT INTO departments VALUES (101, 'Engineering'), (102, 'Marketing'), (103, 'Legal');
INSERT INTO employees VALUES
 (1, 'Asha', 101, 95000, NULL), (2, 'Ravi', 101, 70000, 1), (3, 'Neha', 101, 64000, 1),
 (4, 'Karan', 102, 58000, NULL), (5, 'Pooja', 102, 52000, 4);

DELETE FROM employees e
WHERE e.dept_id = 101
  AND NOT EXISTS (SELECT 1 FROM employees sub WHERE sub.manager_id = e.emp_id);

SELECT name FROM employees ORDER BY emp_id;
-- result: Asha, Karan, Pooja      (Ravi and Neha were removed)
```

Note: a DELETE like `WHERE emp_id IN (SELECT emp_id FROM employees WHERE dept_id = 101)` also works, but that inner query does **not** use the outer row, so it is a **normal (non-correlated)** subquery. The version above is truly correlated because of `sub.manager_id = e.emp_id`.

## Example 4: EXISTS: find managers
`EXISTS (subquery)` is **TRUE** if the subquery returns **at least one row** (the values do not matter, so people write `SELECT 1`).

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name TEXT);
CREATE TABLE employees (
    emp_id INT PRIMARY KEY, name TEXT, dept_id INT REFERENCES departments,
    salary NUMERIC(10,2), manager_id INT REFERENCES employees(emp_id));
INSERT INTO departments VALUES (101, 'Engineering'), (102, 'Marketing'), (103, 'Legal');
INSERT INTO employees VALUES
 (1, 'Asha', 101, 95000, NULL), (2, 'Ravi', 101, 70000, 1), (3, 'Neha', 101, 64000, 1),
 (4, 'Karan', 102, 58000, NULL), (5, 'Pooja', 102, 52000, 4);

-- employees who have at least one person reporting to them
SELECT m.emp_id, m.name
FROM employees m
WHERE EXISTS (SELECT 1 FROM employees e WHERE e.manager_id = m.emp_id)
ORDER BY m.emp_id;
-- result:
--  emp_id | name
-- --------+-------
--       1 | Asha
--       4 | Karan
```

## Example 5: NOT EXISTS: departments with no employees
`NOT EXISTS` is TRUE when the subquery returns **no rows**. Great for "find what has no match".

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name TEXT);
CREATE TABLE employees (
    emp_id INT PRIMARY KEY, name TEXT, dept_id INT REFERENCES departments,
    salary NUMERIC(10,2), manager_id INT REFERENCES employees(emp_id));
INSERT INTO departments VALUES (101, 'Engineering'), (102, 'Marketing'), (103, 'Legal');
INSERT INTO employees VALUES
 (1, 'Asha', 101, 95000, NULL), (2, 'Ravi', 101, 70000, 1), (3, 'Neha', 101, 64000, 1),
 (4, 'Karan', 102, 58000, NULL), (5, 'Pooja', 102, 52000, 4);

SELECT d.dept_id, d.dept_name
FROM departments d
WHERE NOT EXISTS (SELECT 1 FROM employees e WHERE e.dept_id = d.dept_id);
-- result:
--  dept_id | dept_name
-- ---------+-----------
--      103 | Legal
```

## Nested (independent) vs correlated subqueries
| | Nested / independent | Correlated |
|---|---|---|
| **Runs** | **once**, before the outer query uses it | **once per outer row** (logically) |
| **Depends on outer query?** | No, you can run it alone | Yes, it uses outer columns |
| **Speed** | usually faster on big data | can be slower (repeated work) |
| **Example** | `WHERE dept_id IN (SELECT dept_id FROM departments WHERE city = 'Pune')` | `WHERE salary > (SELECT AVG(salary) FROM employees x WHERE x.dept_id = e.dept_id)` |

**In short:** if the inner query mentions the outer table's alias, it is correlated.

---
← [Subquery Examples: WHERE, FROM and JOIN](04-subquery-examples-where-from-and-join.md) | [Section overview](README.md) · [Quick view](notes.md) | [Nested Queries and Their Operators](06-nested-queries-and-their-operators.md) →
