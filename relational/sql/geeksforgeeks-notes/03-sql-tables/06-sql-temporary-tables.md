# SQL Temporary Tables
> Part of **SQL Tables** (GeeksforGeeks SQL tutorial, section 3). Notes are in my own words.

A **temporary table** holds data **only for a while** – usually your current **session** (connection). It is great for **in-between results** of a long calculation, and it never changes your permanent tables.
- It lives in a special temporary area (SQL Server: the **TempDB** database; Postgres: a per-session schema called `pg_temp_N`).
- It is **dropped automatically** when the session ends.

## SQL Server style
```sql
-- no-run
-- SQL Server: "#" in front of the name = local temp table
CREATE TABLE #emp_details (id INT, name VARCHAR(25));
INSERT INTO #emp_details VALUES (1, 'Asha'), (2, 'Ravi');
SELECT * FROM #emp_details;
```

## PostgreSQL: `CREATE TEMP TABLE`
```sql
DROP TABLE IF EXISTS emp_details;
CREATE TEMP TABLE emp_details (id INT, name VARCHAR(25));
INSERT INTO emp_details VALUES (1, 'Asha'), (2, 'Ravi');
SELECT * FROM emp_details;
-- result:
--  id | name
-- ----+------
--   1 | Asha
--   2 | Ravi
```
(`TEMPORARY` and `TEMP` mean the same.)

## Types of temporary tables

### 1. Local temporary table
- SQL Server: one `#` (`#temp_table`).
- Seen **only by the session that made it**.

SQL Server example inside a stored procedure:
```sql
-- no-run
-- SQL Server
CREATE PROCEDURE load_staff
AS
BEGIN
    CREATE TABLE #staff_tmp (emp_id INT, emp_name VARCHAR(50));
    INSERT INTO #staff_tmp VALUES (1, 'Neha'), (2, 'Karan');
    SELECT * FROM #staff_tmp;
END
GO
EXEC load_staff;
-- in SQL Server, #staff_tmp is dropped when the procedure ends
```

Postgres version (my addition). Note the difference: a temp table created inside a Postgres procedure **stays for the whole session**, not just the procedure.
```sql
DROP TABLE IF EXISTS staff_tmp;
DROP PROCEDURE IF EXISTS load_staff();

CREATE PROCEDURE load_staff()
LANGUAGE plpgsql
AS $$
BEGIN
    DROP TABLE IF EXISTS staff_tmp;
    CREATE TEMP TABLE staff_tmp (emp_id INT, emp_name VARCHAR(50));
    INSERT INTO staff_tmp VALUES (1, 'Neha'), (2, 'Karan');
END;
$$;

CALL load_staff();
SELECT * FROM staff_tmp;          -- still there after the CALL
-- result:
--  emp_id | emp_name
-- --------+----------
--       1 | Neha
--       2 | Karan

DROP PROCEDURE load_staff();
```

### 2. Global temporary table
- SQL Server: two `##` (`##temp_table`).
- Can be **shared by many sessions**.
```sql
-- no-run
-- SQL Server
CREATE TABLE ##staff_shared (emp_id INT, emp_name VARCHAR(50));
```
**Postgres has no global temporary tables** (my addition). Writing `GLOBAL TEMP` is accepted with `WARNING:  GLOBAL is deprecated in temporary table creation`, and the table behaves exactly like a local one. If many sessions must share short-lived data, use a normal (or `UNLOGGED`) table and clean it up yourself.

## Local vs global
| | Local (`#`) | Global (`##`) |
|---|---|---|
| Who can see it | only the session that created it | all sessions |
| When it is dropped | when that session ends | when the creating session ends **and** no other session is still using it |
| Used for | data for one session only | temporary data shared by several users/sessions |
| Pick it when | one user/session needs the data | many users/sessions need the same data |

## Postgres extras (my addition)
```sql
DROP TABLE IF EXISTS marks;
CREATE TABLE marks (student TEXT, score INT);           -- a normal table
INSERT INTO marks VALUES ('Asha', 90);

-- 1. a temp table with the same name HIDES the permanent one in this session
CREATE TEMP TABLE marks (student TEXT, score INT);
INSERT INTO marks VALUES ('Temp row', 1);
SELECT * FROM marks;                 -- reads the temp table
-- result: Temp row | 1
SELECT * FROM public.marks;          -- schema name reaches the real one
-- result: Asha | 90
DROP TABLE marks;                    -- drops the temp one first
DROP TABLE marks;                    -- now the permanent one

-- 2. ON COMMIT DROP: table disappears at the end of the transaction
BEGIN;
  CREATE TEMP TABLE scratch (n INT) ON COMMIT DROP;
  INSERT INTO scratch VALUES (1), (2);
  SELECT sum(n) AS total FROM scratch;
COMMIT;
-- result: 3
SELECT to_regclass('scratch') IS NULL AS gone_after_commit;
-- result: t
```
Other option: `ON COMMIT DELETE ROWS` keeps the table but empties it after each transaction.

**In short:** temp tables hold short-lived, private working data; SQL Server uses `#`/`##`, Postgres uses `CREATE TEMP TABLE` (local only).

---
← [SQL Cloning or Copying a Table](05-sql-cloning-or-copying-a-table.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL ALTER TABLE: ADD, DROP, MODIFY](07-sql-alter-table-add-drop-modify.md) →
