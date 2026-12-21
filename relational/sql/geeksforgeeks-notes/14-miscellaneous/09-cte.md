# CTE (Common Table Expression)
> Part of **Miscellaneous SQL Topics** (GeeksforGeeks SQL tutorial, section 14). Notes are in my own words.


A **CTE** is a **named, temporary result set** written with `WITH` at the start of a query. It exists only while that one statement runs. Think of it as a "named subquery" you can refer to below.

Why use it:
- breaks a long query into **readable steps**,
- the same CTE can be **used more than once** in the query,
- enables **recursive** queries (trees, hierarchies),
- replaces deeply **nested subqueries**.

## Syntax

```sql
-- no-run
WITH cte_name (optional_column_list) AS (
    SELECT ...            -- the inner query = a virtual table
)
SELECT ... FROM cte_name; -- the main query uses it
```

Several CTEs are separated by commas: `WITH a AS (...), b AS (SELECT ... FROM a) SELECT ...`.

## Example: average salary per department

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
    emp_id     int PRIMARY KEY,
    name       text,
    dept       text,
    salary     int,
    manager_id int
);
INSERT INTO employees VALUES
  (1, 'Meera', 'Admin', 150000, NULL),
  (2, 'Asha',  'IT',     90000, 1),
  (3, 'Neha',  'HR',     60000, 1),
  (4, 'Ravi',  'IT',     75000, 2),
  (5, 'Karan', 'IT',     70000, 2),
  (6, 'Imran', 'HR',     52000, 3),
  (7, 'Dev',   'IT',     45000, 4);

WITH dept_avg AS (
    SELECT dept, ROUND(AVG(salary)) AS avg_salary
    FROM employees
    GROUP BY dept
)
SELECT * FROM dept_avg ORDER BY dept;
--  dept  | avg_salary
-- -------+------------
--  Admin |     150000
--  HR    |      56000
--  IT    |      70000

-- Using the CTE again: who earns above their department's average?
WITH dept_avg AS (
    SELECT dept, AVG(salary) AS avg_salary FROM employees GROUP BY dept
)
SELECT e.name, e.dept, e.salary
FROM employees e
JOIN dept_avg d ON d.dept = e.dept
WHERE e.salary > d.avg_salary
ORDER BY e.dept, e.name;
--  name | dept | salary
-- ------+------+--------
--  Neha | HR   |  60000
--  Asha | IT   |  90000
--  Ravi | IT   |  75000
```

## Recursive CTE

A **recursive CTE** refers to **itself**. It is the standard way to walk **hierarchies** (org charts, category trees, folder paths) or to generate sequences. It has two parts joined by `UNION ALL`:

1. **Anchor member** — the starting rows (the base case), e.g. the top boss with no manager.
2. **Recursive member** — joins the table to the rows found in the previous step to get the **next level**.

The engine repeats step 2 until it returns **no new rows**. Always make sure it stops — a cycle in the data can loop forever. Guards: a `WHERE level < 10` condition, or (Postgres 14+) the `CYCLE` clause (my addition). SQL Server has `OPTION (MAXRECURSION n)`.

```
           Meera (Admin)            level 1
           /         \
      Asha (IT)    Neha (HR)        level 2
       /     \          \
   Ravi    Karan       Imran        level 3
    |
   Dev                              level 4
```

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept text, salary int, manager_id int);
INSERT INTO employees VALUES
  (1,'Meera','Admin',150000,NULL), (2,'Asha','IT',90000,1), (3,'Neha','HR',60000,1),
  (4,'Ravi','IT',75000,2), (5,'Karan','IT',70000,2), (6,'Imran','HR',52000,3),
  (7,'Dev','IT',45000,4);

WITH RECURSIVE org AS (
    -- Step 1: anchor — top of the tree
    SELECT emp_id, name, manager_id, 1 AS level, name::text AS path
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- Step 2: recursive — people who report to someone already found
    SELECT e.emp_id, e.name, e.manager_id, o.level + 1, o.path || ' > ' || e.name
    FROM employees e
    JOIN org o ON e.manager_id = o.emp_id
    WHERE o.level < 10                       -- safety stop
)
-- Step 3: show name, level and manager name
SELECT o.name, o.level, m.name AS manager, o.path
FROM org o
LEFT JOIN employees m ON m.emp_id = o.manager_id
ORDER BY o.path;
--  name  | level | manager |           path
-- -------+-------+---------+---------------------------
--  Meera |     1 |         | Meera
--  Asha  |     2 | Meera   | Meera > Asha
--  Karan |     3 | Asha    | Meera > Asha > Karan
--  Ravi  |     3 | Asha    | Meera > Asha > Ravi
--  Dev   |     4 | Ravi    | Meera > Asha > Ravi > Dev
--  Neha  |     2 | Meera   | Meera > Neha
--  Imran |     3 | Neha    | Meera > Neha > Imran
```

```sql
-- Recursive CTE as a number generator (my addition)
WITH RECURSIVE nums(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM nums WHERE n < 5
)
SELECT string_agg(n::text, ',') AS numbers FROM nums;
--  numbers
-- -----------
--  1,2,3,4,5
```

## Uses of CTEs
- Split a complex query into **named, reusable steps**.
- Make SQL **easier to read** and review.
- Handle **hierarchical data** with recursion.

## Limitations
- **Temporary** — gone after the statement; not stored like a view.
- **Performance** — referencing a large CTE many times can be slow. In Postgres 12+ a CTE used once is usually inlined; you can force behaviour with `AS MATERIALIZED` / `AS NOT MATERIALIZED` (my addition).
- **Restrictions** — some databases limit CTEs together with `INSERT/UPDATE/DELETE`. (Postgres is generous: it allows data-modifying CTEs like `WITH moved AS (DELETE ... RETURNING *) INSERT ...`, my addition.)

## CTE vs subquery

| | **CTE** | **Subquery** |
|---|---|---|
| Reuse | can be referenced **many times** in the query | written where used; repeat it to reuse |
| Readability | top-down, named steps | nesting gets hard to read |
| Recursion | yes (`WITH RECURSIVE`) | no |
| Efficiency | good when the same result is needed several times | may be recalculated for each use |

**One line to remember:** `WITH name AS (...)` = a named temporary result for one query; `WITH RECURSIVE` = anchor + recursive part for trees.

---
← [Cursors](08-cursors.md) | [Section overview](README.md) · [Quick view](notes.md) | [Database Tuning](10-database-tuning.md) →
