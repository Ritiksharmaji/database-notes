# LATERAL subqueries (my addition)
> Part of **Subqueries** (GeeksforGeeks PostgreSQL tutorial, section 6). Notes are in my own words.

A normal subquery in `FROM` **cannot see** the other tables in the same `FROM`. Adding the keyword **`LATERAL`** lets it **refer to columns of the tables listed before it**. So it runs (logically) **once per row** of the earlier table, like a `for each` loop.

```
FROM departments d
CROSS JOIN LATERAL (SELECT ... WHERE e.department = d.department_name LIMIT 2) t
                                                    ^ uses the current d row
for each d in departments:
    run the subquery with that d
    join d with every row the subquery returned
```

Typical uses:
- **Top-N per group** ("2 best paid per department").
- Reusing a calculated value in WHERE without repeating the expression.
- Calling a set-returning function per row (`generate_series`, `unnest`).

## Top-N per group
```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, department text, salary int);
CREATE TABLE departments (dept_id int PRIMARY KEY, department_name text, location text);
INSERT INTO employees VALUES
  (1, 'Asha', 'IT', 85000), (2, 'Ravi', 'IT', 62000), (3, 'Neha', 'Sales', 48000),
  (4, 'Karan', 'Sales', 55000), (5, 'Diya', 'HR', 40000), (6, 'Om', 'Finance', 70000),
  (7, 'Meera', 'HR', 45000), (8, 'Arjun', 'Finance', 52000);
INSERT INTO departments VALUES
  (1, 'IT', 'Pune'), (2, 'Sales', 'Mumbai'), (3, 'HR', 'Pune'), (4, 'Finance', 'Delhi'), (5, 'Legal', 'Delhi');

-- the 2 best-paid employees of every department
SELECT d.department_name, t.employee_name, t.salary
FROM departments d
CROSS JOIN LATERAL (
  SELECT e.employee_name, e.salary
  FROM employees e
  WHERE e.department = d.department_name     -- refers to d: only allowed with LATERAL
  ORDER BY e.salary DESC
  LIMIT 2
) AS t
ORDER BY d.department_name, t.salary DESC;
--  department_name | employee_name | salary
-- -----------------+---------------+--------
--  Finance         | Om            |  70000
--  Finance         | Arjun         |  52000
--  HR              | Meera         |  45000
--  HR              | Diya          |  40000
--  IT              | Asha          |  85000
--  IT              | Ravi          |  62000
--  Sales           | Karan         |  55000
--  Sales           | Neha          |  48000

-- LEFT JOIN LATERAL ... ON true keeps departments with no employees (Legal)
SELECT d.department_name, t.employee_name
FROM departments d
LEFT JOIN LATERAL (
  SELECT e.employee_name FROM employees e
  WHERE e.department = d.department_name
  ORDER BY e.salary DESC LIMIT 1
) AS t ON true
ORDER BY d.dept_id;
--  department_name | employee_name
-- -----------------+---------------
--  IT              | Asha
--  Sales           | Karan
--  HR              | Meera
--  Finance         | Om
--  Legal           | (null)
```
Without `LATERAL` the first query fails with an error like `invalid reference to FROM-clause entry for table "d"`.

## Reusing a computed value, and functions per row
```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, salary int);
CREATE TABLE courses (course text PRIMARY KEY, weeks int);
INSERT INTO employees VALUES (1, 'Asha', 85000), (2, 'Ravi', 62000), (3, 'Neha', 48000);
INSERT INTO courses VALUES ('SQL', 2), ('Java', 3);

-- compute "annual" once, then use it in SELECT, WHERE and ORDER BY
SELECT e.employee_name, a.annual
FROM employees e
CROSS JOIN LATERAL (SELECT e.salary * 12 AS annual) AS a
WHERE a.annual > 700000
ORDER BY a.annual DESC;
--  employee_name | annual
-- ---------------+---------
--  Asha          | 1020000
--  Ravi          |  744000

-- one row per week of each course (functions in FROM are lateral automatically)
SELECT c.course, w AS week
FROM courses c, generate_series(1, c.weeks) AS w
ORDER BY c.course, w;
--  course | week
-- --------+------
--  Java   |    1
--  Java   |    2
--  Java   |    3
--  SQL    |    1
--  SQL    |    2
```

| Need | Simplest Postgres tool |
|---|---|
| 1 top row per group | `DISTINCT ON` (section 4) |
| N top rows per group | `LATERAL ... ORDER BY ... LIMIT N` (or a window function with `ROW_NUMBER()`) |
| A value per row from another table | correlated scalar subquery or `LATERAL` |
| Several columns per row from another table | `LATERAL` (a scalar subquery can return only one column) |

One line to remember: LATERAL = a subquery in FROM that can see the current row of the tables before it, like a for-each loop.

See also: [SQL subqueries](../../../sql/geeksforgeeks-notes/12-sql-subqueries/notes.md) and [SQL operators (EXISTS, ANY, ALL)](../../../sql/geeksforgeeks-notes/07-sql-operators/notes.md).

---
← [ANY and ALL with arrays (my addition)](08-any-and-all-with-arrays.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Online course platform](10-mini-project-online-course-platform.md) →
