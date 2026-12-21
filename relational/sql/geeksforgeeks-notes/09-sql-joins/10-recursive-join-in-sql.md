# Recursive Join in SQL
> Part of **SQL Joins** (GeeksforGeeks SQL tutorial, section 9). Notes are in my own words.

A **recursive join** walks **hierarchical** (tree-shaped) data, like employee → manager → manager's manager, using a **recursive CTE** (`WITH RECURSIVE`). It keeps joining the table to its own previous results until there is nothing new.

Key points:
- Handles **tree / parent-child** data of any depth.
- Repeatedly joins a table to itself (a self join done again and again).
- Written with `WITH RECURSIVE`.

## Syntax
```sql
-- no-run
WITH RECURSIVE cte_name AS (
    -- 1. anchor member: the starting row(s)
    SELECT cols FROM my_table WHERE <start condition>
    UNION ALL
    -- 2. recursive member: join the table to what the CTE found last time
    SELECT t.cols
    FROM my_table t
    JOIN cte_name c ON t.parent_col = c.id_col
)
SELECT * FROM cte_name;
```
How it runs:
1. Run the **anchor** → these rows are level 1.
2. Run the **recursive** part using only the rows found in the previous step → next level.
3. Add them with `UNION ALL`.
4. Repeat step 2 until it returns **no new rows**, then stop.

## Example: everyone under Asha
```
              Asha (1)
             /        \
        Ravi (2)     Neha (3)
        /     \           \
  Karan (4)  Meera (5)   Arjun (6)
     |
  Divya (7)
```
```sql
DROP TABLE IF EXISTS org CASCADE;
CREATE TABLE org (emp_id int PRIMARY KEY, emp_name text, manager_id int, age int);
INSERT INTO org VALUES
  (1,'Asha',NULL,52), (2,'Ravi',1,45), (3,'Neha',1,41),
  (4,'Karan',2,33),   (5,'Meera',2,29), (6,'Arjun',3,30), (7,'Divya',4,25);

WITH RECURSIVE hierarchy AS (
    SELECT emp_id, emp_name, manager_id, 1 AS level, emp_name::text AS path
    FROM org
    WHERE emp_id = 1                                  -- anchor: Asha
    UNION ALL
    SELECT o.emp_id, o.emp_name, o.manager_id, h.level + 1, h.path || ' > ' || o.emp_name
    FROM org o
    JOIN hierarchy h ON o.manager_id = h.emp_id       -- direct reports of last level
)
SELECT emp_id, emp_name, level, path FROM hierarchy ORDER BY path;
--  emp_id | emp_name | level |            path
-- --------+----------+-------+----------------------------
--       1 | Asha     |     1 | Asha
--       3 | Neha     |     2 | Asha > Neha
--       6 | Arjun    |     3 | Asha > Neha > Arjun
--       2 | Ravi     |     2 | Asha > Ravi
--       4 | Karan    |     3 | Asha > Ravi > Karan
--       7 | Divya    |     4 | Asha > Ravi > Karan > Divya
--       5 | Meera    |     3 | Asha > Ravi > Meera
```
Walk-through:
| Pass | Rows found | Why |
|---|---|---|
| anchor | Asha | `emp_id = 1` |
| 1 | Ravi, Neha | manager_id = 1 |
| 2 | Karan, Meera, Arjun | manager_id in (2, 3) |
| 3 | Divya | manager_id = 4 |
| 4 | none → stop | nobody reports to 5, 6, 7 |

## Going up: the chain of managers above Divya (my addition)
```sql
DROP TABLE IF EXISTS org CASCADE;
CREATE TABLE org (emp_id int PRIMARY KEY, emp_name text, manager_id int, age int);
INSERT INTO org VALUES
  (1,'Asha',NULL,52), (2,'Ravi',1,45), (3,'Neha',1,41),
  (4,'Karan',2,33),   (5,'Meera',2,29), (6,'Arjun',3,30), (7,'Divya',4,25);

WITH RECURSIVE up AS (
    SELECT emp_id, emp_name, manager_id, 0 AS steps FROM org WHERE emp_name = 'Divya'
    UNION ALL
    SELECT o.emp_id, o.emp_name, o.manager_id, u.steps + 1
    FROM org o JOIN up u ON o.emp_id = u.manager_id     -- join the other way round
)
SELECT steps, emp_name FROM up ORDER BY steps;
--  steps | emp_name
-- -------+----------
--      0 | Divya
--      1 | Karan
--      2 | Ravi
--      3 | Asha
```

## Graph traversal with a cycle guard (my addition)
Graphs (roads, friends) can have **cycles**; without a guard the query loops forever. Postgres 14+ has a `CYCLE` clause.
```sql
DROP TABLE IF EXISTS routes CASCADE;
CREATE TABLE routes (from_city text, to_city text);
INSERT INTO routes VALUES ('Pune','Mumbai'), ('Mumbai','Surat'), ('Surat','Pune'), ('Mumbai','Goa');

WITH RECURSIVE reach AS (
    SELECT to_city AS city, 1 AS hops FROM routes WHERE from_city = 'Pune'
    UNION ALL
    SELECT r.to_city, reach.hops + 1
    FROM routes r JOIN reach ON r.from_city = reach.city
) CYCLE city SET is_cycle USING visited
SELECT city, hops FROM reach WHERE NOT is_cycle ORDER BY hops, city;
--   city  | hops
-- --------+------
--  Mumbai |    1
--  Goa    |    2
--  Surat  |    2
--  Pune   |    3
```

## Applications
1. **Hierarchies** — org charts, bill of materials (a part made of parts).
2. **Parent-child** — product categories and sub-categories, folder trees, comment threads.
3. **Graph traversal** — social networks, transport routes.

## Dialects
| Database | Keyword |
|---|---|
| PostgreSQL, MySQL 8+, SQLite | `WITH RECURSIVE` |
| SQL Server, Oracle (11gR2+) | plain `WITH` (recursion detected automatically); Oracle also has `CONNECT BY` |

**In short:** anchor + `UNION ALL` + recursive member that joins back to the CTE; it stops when a pass finds no new rows.

---
← [SQL DELETE JOIN](09-sql-delete-join.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Healthcare Data Analysis](11-mini-project-healthcare-data-analysis.md) →
