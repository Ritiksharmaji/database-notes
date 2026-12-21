# SQL DROP TABLE
> Part of **SQL Tables** (GeeksforGeeks SQL tutorial, section 3). Notes are in my own words.

`DROP TABLE` **deletes a table completely**: its rows, its structure, and things that belong to it – **indexes, constraints, triggers, permissions**. You can only get it back from a **backup** (or a database recovery feature).

## Syntax
```sql
-- no-run
DROP TABLE table_name;
```

## Step 1: create a table to play with
(The usual demo first does `CREATE DATABASE` + `USE` – in Postgres you would create the database and `\c` into it; see section 2.)
```sql
DROP TABLE IF EXISTS category CASCADE;

CREATE TABLE category (
    category_id   INT PRIMARY KEY,
    category_name VARCHAR(50) NOT NULL,
    about         VARCHAR(50) NOT NULL       -- SQL Server would often use NVARCHAR here
);
INSERT INTO category VALUES
 (1, 'Snacks',   'Chips and namkeen'),
 (2, 'Drinks',   'Juices and lassi'),
 (3, 'Desserts', 'Sweets and ice cream');

SELECT * FROM category;
-- result:
--  category_id | category_name |        about
-- -------------+---------------+----------------------
--            1 | Snacks        | Chips and namkeen
--            2 | Drinks        | Juices and lassi
--            3 | Desserts      | Sweets and ice cream

-- Step 2: drop it
DROP TABLE category;

-- Step 3: check it is gone (to_regclass gives NULL when no such table exists)
SELECT to_regclass('category') IS NULL AS table_is_gone;
-- result:
--  table_is_gone
-- ---------------
--  t
```

## How DROP TABLE works
- **Everything goes:** data, indexes, triggers, constraints and permissions of that table.
- **No undo** in most systems. (Postgres exception, my addition: DDL is transactional, so `BEGIN; DROP TABLE t; ROLLBACK;` brings it back – but once committed, it is gone.)

### DROP TABLE IF EXISTS
Drops only if the table is there; otherwise just a notice, **no error**. Great for scripts (every example in these notes starts with it).
```sql
DROP TABLE IF EXISTS category;   -- table does not exist: NOTICE, script continues
SELECT 'still running' AS status;
-- result:
--     status
-- ---------------
--  still running
```

### Tables other objects depend on (my addition)
If a view or foreign key uses the table, Postgres refuses:
```sql
-- no-run
CREATE TABLE category (category_id INT PRIMARY KEY, category_name TEXT);
CREATE VIEW category_names AS SELECT category_name FROM category;
DROP TABLE category;
-- real output:
-- ERROR:  cannot drop table category because other objects depend on it
-- DETAIL:  view category_names depends on table category
-- HINT:  Use DROP ... CASCADE to drop the dependent objects too.
```
`DROP TABLE category CASCADE;` drops the view too.

### Partitioned tables
A **partitioned table** is one big logical table split into smaller physical pieces (partitions). Dropping the parent removes its **definition, every partition, their data and partition information**. (In SQL Server the **partition scheme** is also removed if no other table uses it; Postgres has no separate scheme object.)
```sql
DROP TABLE IF EXISTS attendance CASCADE;

CREATE TABLE attendance (
    student_id INT,
    class_day  DATE
) PARTITION BY RANGE (class_day);

CREATE TABLE attendance_2025 PARTITION OF attendance FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
CREATE TABLE attendance_2026 PARTITION OF attendance FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');
INSERT INTO attendance VALUES (1, '2025-08-01'), (2, '2026-02-10');

SELECT count(*) AS tables_before FROM information_schema.tables WHERE table_name LIKE 'attendance%';
-- result: 3   (parent + 2 partitions)

DROP TABLE attendance;     -- one command removes all three

SELECT count(*) AS tables_after FROM information_schema.tables WHERE table_name LIKE 'attendance%';
-- result: 0
```

### Temporary tables
```sql
-- no-run
-- MySQL
DROP TEMPORARY TABLE temp_scores;
```
Postgres has no `DROP TEMPORARY`; a normal `DROP TABLE` works on temp tables too:
```sql
DROP TABLE IF EXISTS temp_scores;
CREATE TEMP TABLE temp_scores (student TEXT, score INT);
DROP TABLE temp_scores;
SELECT to_regclass('temp_scores') IS NULL AS dropped;
-- result: t
```

### Checking that a table was dropped
| System | Command |
|---|---|
| MySQL | `SHOW TABLES;` – the name is not in the list; `DESC t;` now gives an error |
| any (standard) | `SELECT * FROM information_schema.tables WHERE table_name = 't';` → no rows |
| Postgres | `\dt` in psql, or `SELECT to_regclass('t');` → NULL |

**In short:** `DROP TABLE` removes data + structure + everything attached; use `IF EXISTS` in scripts and `CASCADE` only when you mean it.

---
← [SQL CREATE TABLE](01-sql-create-table.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL ALTER TABLE: RENAME](03-sql-alter-table-rename.md) →
