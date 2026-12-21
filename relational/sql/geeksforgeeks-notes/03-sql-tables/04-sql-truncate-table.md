# SQL TRUNCATE TABLE
> Part of **SQL Tables** (GeeksforGeeks SQL tutorial, section 3). Notes are in my own words.

`TRUNCATE TABLE` **removes all rows** but **keeps the table** (columns, constraints, indexes stay). It is meant for emptying big tables fast.

- **Faster than `DELETE`**, because it does not delete and log rows one by one – it just throws away the data pages.
- **Rollback:** in many databases (MySQL, Oracle) it **cannot be rolled back** – it commits by itself. **In PostgreSQL (and SQL Server) it can be rolled back inside a transaction** (my addition, shown below).

## Syntax
```sql
-- no-run
TRUNCATE TABLE table_name;
```

## Example
```sql
DROP TABLE IF EXISTS worker CASCADE;
CREATE TABLE worker (worker_id INT PRIMARY KEY, name TEXT, dept TEXT);
INSERT INTO worker VALUES (1,'Asha','IT'), (2,'Ravi','HR'), (3,'Karan','IT');

TRUNCATE TABLE worker;

SELECT * FROM worker;          -- the table exists but is empty
-- result:
--  worker_id | name | dept
-- -----------+------+------
-- (0 rows)
```

## PostgreSQL extras (my addition)
```sql
DROP TABLE IF EXISTS worker CASCADE;
CREATE TABLE worker (worker_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name TEXT);
INSERT INTO worker (name) VALUES ('Asha'), ('Ravi');

-- 1. TRUNCATE inside a transaction can be undone in Postgres
BEGIN;
  TRUNCATE worker;
ROLLBACK;
SELECT count(*) AS rows_after_rollback FROM worker;
-- result: 2

-- 2. RESTART IDENTITY resets the auto-number counter
TRUNCATE worker RESTART IDENTITY;
INSERT INTO worker (name) VALUES ('Neha');
SELECT * FROM worker;
-- result:
--  worker_id | name
-- -----------+------
--          1 | Neha
```
A table that another table points to with a foreign key cannot be truncated alone:
```sql
-- no-run
TRUNCATE learner;
-- real output:
-- ERROR:  cannot truncate a table referenced in a foreign key constraint
-- DETAIL:  Table "enrollment" references "learner".
-- HINT:  Truncate table "enrollment" at the same time, or use TRUNCATE ... CASCADE.
```

## DELETE vs TRUNCATE vs DROP (my addition)
| | `DELETE` | `TRUNCATE` | `DROP TABLE` |
|---|---|---|---|
| Family | DML | DDL | DDL |
| Removes | chosen rows (`WHERE`) or all | all rows | rows **and** the table |
| Table still exists? | yes | yes | no |
| `WHERE` allowed? | yes | no | no |
| Speed on big tables | slow (row by row) | very fast | very fast |
| Fires row `DELETE` triggers? | yes | no | no |
| Resets identity? | no | with `RESTART IDENTITY` (Postgres) / yes (MySQL, SQL Server) | – |
| Rollback | yes | Postgres & SQL Server: yes; MySQL & Oracle: no | Postgres: yes; MySQL & Oracle: no |

**In short:** `TRUNCATE` = "empty the table, keep the box"; fast, no `WHERE`.

---
← [SQL ALTER TABLE: RENAME](03-sql-alter-table-rename.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL Cloning or Copying a Table](05-sql-cloning-or-copying-a-table.md) →
