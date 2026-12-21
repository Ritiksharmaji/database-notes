# MAX()
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

**`MAX(column)`** returns the **largest** value in a column. It ignores NULLs and works on **numbers, dates and text**.

- For dates it gives the **latest** date; for text the **last** value in sort order.
- With `GROUP BY` it gives the maximum **per group**.

## Syntax
```sql
-- no-run
SELECT MAX(column_name) FROM table_name [WHERE ...] [GROUP BY ...];
```

## Examples
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
  emp_id     int PRIMARY KEY,
  name       text NOT NULL,
  department text NOT NULL,
  salary     int,
  joined_on  date
);
INSERT INTO employees VALUES
  (1, 'Asha',  'Sales', 52000, '2021-04-12'),
  (2, 'Ravi',  'Sales', 61000, '2023-07-01'),
  (3, 'Neha',  'IT',    75000, '2020-01-20'),
  (4, 'Karan', 'IT',    68000, '2024-02-15'),
  (5, 'Divya', 'HR',    45000, '2022-09-05');

-- Example 1: highest salary in the whole table
SELECT MAX(salary) AS highest_salary FROM employees;
--  highest_salary
-- ----------------
--           75000

-- Example 2: highest salary in each department
SELECT department, MAX(salary) AS highest_salary
FROM employees
GROUP BY department
ORDER BY department;
--  department | highest_salary
-- ------------+----------------
--  HR         |          45000
--  IT         |          75000
--  Sales      |          61000

-- On a date and a text column (my addition)
SELECT MAX(joined_on) AS newest_joiner_date,
       MAX(name)      AS last_name_alphabetically
FROM employees;
--  newest_joiner_date | last_name_alphabetically
-- --------------------+--------------------------
--  2024-02-15         | Ravi
```

## WHO has the max? (my addition)
`MAX` returns only the value. To get the **whole row**, use a subquery, or `ORDER BY ... DESC LIMIT 1`, or Postgres's **`DISTINCT ON`** for "top row per group".
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, department text, salary int);
INSERT INTO employees VALUES
  (1, 'Asha', 'Sales', 52000), (2, 'Ravi', 'Sales', 61000), (3, 'Neha', 'IT', 75000),
  (4, 'Karan', 'IT', 68000), (5, 'Divya', 'HR', 45000);

-- whole table
SELECT name, salary FROM employees
WHERE salary = (SELECT MAX(salary) FROM employees);
--  name | salary
-- ------+--------
--  Neha |  75000

-- top earner in each department
SELECT DISTINCT ON (department) department, name, salary
FROM employees
ORDER BY department, salary DESC;
--  department | name  | salary
-- ------------+-------+--------
--  HR         | Divya |  45000
--  IT         | Neha  |  75000
--  Sales      | Ravi  |  61000
```

**One line to remember:** `MAX` gives the biggest value (latest date, last text); to get the row, compare with a subquery or use `DISTINCT ON`.

---
← [COUNT()](03-count.md) | [Section overview](README.md) · [Quick view](notes.md) | [MIN()](05-min.md) →
