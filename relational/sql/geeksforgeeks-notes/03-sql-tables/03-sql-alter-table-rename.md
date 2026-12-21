# SQL ALTER TABLE: RENAME
> Part of **SQL Tables** (GeeksforGeeks SQL tutorial, section 3). Notes are in my own words.

Renaming a table is a common schema change. `ALTER TABLE ... RENAME` changes the **name only**; all **data and constraints stay**. Useful when the business meaning changes (e.g. "students" become "learners").

```sql
DROP TABLE IF EXISTS learners CASCADE;
DROP TABLE IF EXISTS students CASCADE;

CREATE TABLE students (student_id INT PRIMARY KEY, name TEXT);
INSERT INTO students VALUES (1, 'Asha');

ALTER TABLE students RENAME TO learners;
SELECT * FROM learners;
-- result:
--  student_id | name
-- ------------+------
--           1 | Asha
```

## Syntax (four common forms)
```sql
-- no-run
-- 1. rename a table
ALTER TABLE table_name RENAME TO new_table_name;
-- 2. rename a column
ALTER TABLE table_name RENAME COLUMN old_name TO new_name;
-- 3. add a column
ALTER TABLE table_name ADD column_name datatype;
-- 4. change a column's type (MySQL / Oracle form)
ALTER TABLE table_name MODIFY COLUMN column_name new_datatype;
```

## Examples on a `pupil` table
```sql
DROP TABLE IF EXISTS pupil_details CASCADE;
DROP TABLE IF EXISTS pupil CASCADE;

CREATE TABLE pupil (pupil_id INT PRIMARY KEY, name TEXT, age INT);
INSERT INTO pupil VALUES (1, 'Asha', 19), (2, 'Ravi', 20);

-- Example 1: rename a column
ALTER TABLE pupil RENAME COLUMN name TO first_name;

-- Example 2: rename the table to something clearer
ALTER TABLE pupil RENAME TO pupil_details;

-- Example 3: add a new column
ALTER TABLE pupil_details ADD marks INT;

-- Example 4: change marks from INT to DECIMAL(5,2) so it can hold 78.50
--   (Postgres form - MODIFY does not exist here)
ALTER TABLE pupil_details ALTER COLUMN marks TYPE DECIMAL(5,2);
UPDATE pupil_details SET marks = 78.5 WHERE pupil_id = 1;

SELECT * FROM pupil_details ORDER BY pupil_id;
-- result:
--  pupil_id | first_name | age | marks
-- ----------+------------+-----+-------
--         1 | Asha       |  19 | 78.50
--         2 | Ravi       |  20 |
```

## More things ALTER can do
```sql
DROP TABLE IF EXISTS pupil_details CASCADE;
CREATE TABLE pupil_details (pupil_id INT PRIMARY KEY, first_name TEXT, age INT, marks DECIMAL(5,2));

-- remove a column (its data is deleted too)
ALTER TABLE pupil_details DROP COLUMN marks;

-- give a column a default value
ALTER TABLE pupil_details ALTER COLUMN age SET DEFAULT 18;
INSERT INTO pupil_details (pupil_id, first_name) VALUES (3, 'Neha');   -- age not given

SELECT * FROM pupil_details;
-- result:
--  pupil_id | first_name | age
-- ----------+------------+-----
--         3 | Neha       |  18
```

## Dialect differences
Renaming syntax is **not the same everywhere**:
```sql
-- no-run
-- MySQL / MariaDB (old way): CHANGE needs the FULL column definition again
ALTER TABLE pupil CHANGE COLUMN name first_name VARCHAR(50) NOT NULL;
-- MySQL 8+, MariaDB 10.5+ also accept the standard form
ALTER TABLE pupil RENAME COLUMN name TO first_name;

-- Oracle: rename column (standard form) and rename table (two options)
ALTER TABLE pupil RENAME COLUMN name TO first_name;
ALTER TABLE pupil RENAME TO pupil_details;
RENAME pupil TO pupil_details;

-- SQL Server: uses a stored procedure, not ALTER TABLE
EXEC sp_rename 'pupil', 'pupil_details';                     -- table
EXEC sp_rename 'pupil_details.name', 'first_name', 'COLUMN'; -- column
```

| Task | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| rename table | `ALTER TABLE a RENAME TO b` / `RENAME TABLE a TO b` | `sp_rename 'a','b'` | `ALTER TABLE a RENAME TO b` |
| rename column | `RENAME COLUMN` (8+) or `CHANGE COLUMN` | `sp_rename 't.a','b','COLUMN'` | `ALTER TABLE t RENAME COLUMN a TO b` |
| change type | `MODIFY COLUMN c type` | `ALTER COLUMN c type` | `ALTER COLUMN c TYPE type` |

**In short:** `RENAME TO` for tables, `RENAME COLUMN ... TO` for columns; data is never touched. SQL Server uses `sp_rename`.

---
← [SQL DROP TABLE](02-sql-drop-table.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL TRUNCATE TABLE](04-sql-truncate-table.md) →
