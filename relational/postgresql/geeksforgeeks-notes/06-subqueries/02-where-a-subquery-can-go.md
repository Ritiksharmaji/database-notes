# Where a Subquery Can Go
> Part of **Subqueries** (GeeksforGeeks PostgreSQL tutorial, section 6). Notes are in my own words.

| Clause | What the subquery does there | Typical shape |
|---|---|---|
| `SELECT` | returns one calculated value per row (a **scalar subquery**) | `SELECT name, (SELECT MAX(x) FROM t) ...` |
| `FROM` | acts as a **temporary table** (a **derived table**) | `FROM (SELECT ...) AS d` |
| `WHERE` | gives values to filter rows | `WHERE col IN (SELECT ...)` |
| `HAVING` | gives values to filter **groups** | `HAVING AVG(x) > (SELECT AVG(x) ...)` |
| `INSERT` | supplies the rows to insert | `INSERT INTO t SELECT ...` |
| `UPDATE` | picks the rows to change, or the new value | `UPDATE t SET ... WHERE id IN (SELECT ...)` |
| `DELETE` | picks the rows to remove | `DELETE FROM t WHERE id IN (SELECT ...)` |

All examples in this section use these two tables:
```
employees                                       departments
+--------+---------------+------------+--------+   +---------+-----------------+----------+
| emp_id | employee_name | department | salary |   | dept_id | department_name | location |
+--------+---------------+------------+--------+   +---------+-----------------+----------+
|      1 | Asha          | IT         |  85000 |   |       1 | IT              | Pune     |
|      2 | Ravi          | IT         |  62000 |   |       2 | Sales           | Mumbai   |
|      3 | Neha          | Sales      |  48000 |   |       3 | HR              | Pune     |
|      4 | Karan         | Sales      |  55000 |   |       4 | Finance         | Delhi    |
|      5 | Diya          | HR         |  40000 |   +---------+-----------------+----------+
|      6 | Om            | Finance    |  70000 |
|      7 | Meera         | HR         |  45000 |   company average salary = 457000 / 8 = 57125
|      8 | Arjun         | Finance    |  52000 |
+--------+---------------+------------+--------+
```

## Subquery in SELECT, HAVING and INSERT
```sql
DROP TABLE IF EXISTS high_earners CASCADE;
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, department text, salary int);
INSERT INTO employees VALUES
  (1, 'Asha', 'IT', 85000), (2, 'Ravi', 'IT', 62000), (3, 'Neha', 'Sales', 48000),
  (4, 'Karan', 'Sales', 55000), (5, 'Diya', 'HR', 40000), (6, 'Om', 'Finance', 70000),
  (7, 'Meera', 'HR', 45000), (8, 'Arjun', 'Finance', 52000);

-- SELECT: a scalar subquery gives one value for every output row
SELECT employee_name, salary,
       (SELECT MAX(salary) FROM employees) - salary AS gap_to_top
FROM employees
WHERE department = 'Sales';
--  employee_name | salary | gap_to_top
-- ---------------+--------+------------
--  Neha          |  48000 |      37000
--  Karan         |  55000 |      30000

-- HAVING: departments whose average is above the company average
SELECT department, ROUND(AVG(salary)) AS dept_avg
FROM employees
GROUP BY department
HAVING AVG(salary) > (SELECT AVG(salary) FROM employees)
ORDER BY department;
--  department | dept_avg
-- ------------+----------
--  Finance    |    61000
--  IT         |    73500

-- INSERT: copy the above-average earners into another table
CREATE TABLE high_earners (emp_id int PRIMARY KEY, employee_name text, salary int);
INSERT INTO high_earners
SELECT emp_id, employee_name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees)
RETURNING *;
--  emp_id | employee_name | salary
-- --------+---------------+--------
--       1 | Asha          |  85000
--       2 | Ravi          |  62000
--       6 | Om            |  70000
```

One line to remember: a subquery can sit almost anywhere a value, a list or a table can sit.

---
← [What is a Subquery](01-what-is-a-subquery.md) | [Section overview](README.md) · [Quick view](notes.md) | [Types of Subqueries](03-types-of-subqueries.md) →
