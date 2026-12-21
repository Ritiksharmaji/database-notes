# Common Table Expressions (CTE)
> Part of **Advanced PostgreSQL** (GeeksforGeeks PostgreSQL tutorial, section 14). Notes are in my own words.

A **CTE** is a **named, temporary result set** written with the **`WITH`** clause in front of a query. It lives **only while that one query runs**. You can think of it as a "view that exists for one statement". Benefits:
- breaks a big query into small, readable, named steps
- the same intermediate result can be used more than once in the main query
- organises several steps of work in a clear order

## Syntax
```sql
-- no-run
WITH cte_name [ (column1, column2, ...) ] AS (
    SELECT ...                 -- the CTE query
)
SELECT ... FROM cte_name ...;  -- the main query uses it like a table
```
- **WITH** – starts the CTE list
- **cte_name** – the name of the temporary result
- **(column list)** – optional new names for its columns
- **AS ( ... )** – the query that fills it
- **main query** – reads the CTE as if it were a normal table

## Example table
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, name text, dept text, salary int);
INSERT INTO staff VALUES
 (1,'Asha','Finance',72000),(2,'Ravi','IT',85000),(3,'Neha','Finance',64000),
 (4,'Karan','IT',91000),(5,'Meera','Sales',48000),(6,'Arjun','Sales',53000);
SELECT * FROM staff ORDER BY id;
--  id | name  |  dept   | salary
-- ----+-------+---------+--------
--   1 | Asha  | Finance |  72000
--   2 | Ravi  | IT      |  85000
--   3 | Neha  | Finance |  64000
--   4 | Karan | IT      |  91000
--   5 | Meera | Sales   |  48000
--   6 | Arjun | Sales   |  53000
```

## Example 1: Basic CTE
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, name text, dept text, salary int);
INSERT INTO staff VALUES
 (1,'Asha','Finance',72000),(2,'Ravi','IT',85000),(3,'Neha','Finance',64000),
 (4,'Karan','IT',91000),(5,'Meera','Sales',48000),(6,'Arjun','Sales',53000);

WITH it_team AS (
  SELECT name, salary FROM staff WHERE dept = 'IT'
)
SELECT * FROM it_team ORDER BY salary DESC;
--  name  | salary
-- -------+--------
--  Karan |  91000
--  Ravi  |  85000
```

## Example 2: CTE with aggregation
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, name text, dept text, salary int);
INSERT INTO staff VALUES
 (1,'Asha','Finance',72000),(2,'Ravi','IT',85000),(3,'Neha','Finance',64000),
 (4,'Karan','IT',91000),(5,'Meera','Sales',48000),(6,'Arjun','Sales',53000);

WITH dept_avg (dept, avg_salary) AS (
  SELECT dept, round(avg(salary)) FROM staff GROUP BY dept
)
SELECT s.name, s.dept, s.salary, d.avg_salary
FROM staff s JOIN dept_avg d USING (dept)
WHERE s.salary > d.avg_salary
ORDER BY s.dept;
--  name  |  dept   | salary | avg_salary
-- -------+---------+--------+------------
--  Asha  | Finance |  72000 |      68000
--  Karan | IT      |  91000 |      88000
--  Arjun | Sales   |  53000 |      50500
```
The CTE computes each department's average once; the main query finds people above their own department's average.

## Example 3: Several CTEs in one query
Separate CTEs with **commas**. A later CTE may read an earlier one.

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, name text, dept text, salary int);
INSERT INTO staff VALUES
 (1,'Asha','Finance',72000),(2,'Ravi','IT',85000),(3,'Neha','Finance',64000),
 (4,'Karan','IT',91000),(5,'Meera','Sales',48000),(6,'Arjun','Sales',53000);

WITH highest AS (SELECT max(salary) AS top FROM staff),
     lowest  AS (SELECT min(salary) AS bottom FROM staff),
     spread  AS (SELECT top - bottom AS gap FROM highest, lowest)
SELECT (SELECT top FROM highest)    AS max_salary,
       (SELECT bottom FROM lowest)  AS min_salary,
       (SELECT gap FROM spread)     AS gap;
--  max_salary | min_salary |  gap
-- ------------+------------+-------
--       91000 |      48000 | 43000
```

## Recursive CTE (my addition)
`WITH RECURSIVE` lets a CTE **refer to itself**. It has two parts joined by `UNION ALL`:
1. **anchor** – the starting rows
2. **recursive part** – reads the rows produced in the last round and makes new ones; it stops when a round gives no rows

```sql
DROP TABLE IF EXISTS org CASCADE;
CREATE TABLE org (id int PRIMARY KEY, name text, manager_id int REFERENCES org);
INSERT INTO org VALUES (1,'Asha',NULL),(2,'Ravi',1),(3,'Neha',1),(4,'Karan',2),(5,'Meera',4);

WITH RECURSIVE chain AS (
  SELECT id, name, 1 AS level, name::text AS path FROM org WHERE manager_id IS NULL   -- anchor
  UNION ALL
  SELECT o.id, o.name, c.level + 1, c.path || ' > ' || o.name                          -- recursive part
  FROM org o JOIN chain c ON o.manager_id = c.id
)
SELECT level, path FROM chain ORDER BY path;
--  level |           path
-- -------+---------------------------
--      1 | Asha
--      2 | Asha > Neha
--      2 | Asha > Ravi
--      3 | Asha > Ravi > Karan
--      4 | Asha > Ravi > Karan > Meera
```

## Data-modifying CTE (my addition)
In Postgres a CTE can hold an `INSERT`, `UPDATE` or `DELETE` with `RETURNING`. Example: move old rows to an archive in **one statement**.

```sql
DROP TABLE IF EXISTS orders, orders_archive CASCADE;
CREATE TABLE orders (id int PRIMARY KEY, customer text, placed date);
CREATE TABLE orders_archive (LIKE orders);
INSERT INTO orders VALUES (1,'Asha','2024-01-10'),(2,'Ravi','2025-06-01'),(3,'Neha','2023-11-20');

WITH moved AS (
  DELETE FROM orders WHERE placed < DATE '2025-01-01' RETURNING *
)
INSERT INTO orders_archive SELECT * FROM moved;

SELECT 'live' AS t, id FROM orders UNION ALL SELECT 'archive', id FROM orders_archive ORDER BY 1, 2;
--     t    | id
-- ---------+----
--  archive |  1
--  archive |  3
--  live    |  2
```

## MATERIALIZED / NOT MATERIALIZED (my addition)
Since PG 12, a simple CTE that is used **once** is **inlined** into the main query (the planner can push filters into it). A CTE used **twice or more** is computed once and stored (**materialized**). You can force either way:

```sql
-- no-run
WITH big AS MATERIALIZED     (SELECT ...)  -- compute once, keep the result (an "optimisation fence")
WITH big AS NOT MATERIALIZED (SELECT ...)  -- always inline it
```

**One line to remember:** `WITH name AS (query) SELECT ... FROM name;` – a CTE is a temporary named result for one statement; `RECURSIVE` walks trees.

See also: [SQL WITH clause notes](../../../sql/geeksforgeeks-notes/06-sql-clauses/notes.md)

---
← [Functions vs Procedures, RETURNS TABLE and Volatility (my addition)](06-functions-vs-procedures-returns-table-and.md) | [Section overview](README.md) · [Quick view](notes.md) | [Transactions](08-transactions.md) →
