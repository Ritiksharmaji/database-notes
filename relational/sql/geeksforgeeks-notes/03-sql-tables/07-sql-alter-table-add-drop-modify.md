# SQL ALTER TABLE: ADD, DROP, MODIFY
> Part of **SQL Tables** (GeeksforGeeks SQL tutorial, section 3). Notes are in my own words.

`ALTER TABLE` changes the **structure** of a table that already exists – **without deleting it** – so the design can grow with new needs. It can:
- add, remove or change columns,
- rename the table or a column,
- change data types and constraints.

Quick example: rename a table.
```sql
DROP TABLE IF EXISTS staff CASCADE;
DROP TABLE IF EXISTS workers CASCADE;
CREATE TABLE workers (id INT PRIMARY KEY, name TEXT);
ALTER TABLE workers RENAME TO staff;
SELECT to_regclass('staff') IS NOT NULL AS renamed;
-- result: t
```

## Syntax keywords
```sql
-- no-run
ALTER TABLE table_name ADD column_name datatype;
```
| Keyword | Does |
|---|---|
| `table_name` | the table to change |
| `ADD` | add a new column |
| `DROP COLUMN` | remove a column |
| `ALTER COLUMN` | change a column's type or definition |

All the next examples start from this `staff` table:
```
 staff(id, name, address VARCHAR(30), grade CHAR(1))
```

## ADD – new column
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id INT PRIMARY KEY, name TEXT, address VARCHAR(30), grade CHAR(1));
INSERT INTO staff VALUES (1,'Asha','Pune','A'), (2,'Ravi','Delhi','B');

ALTER TABLE staff ADD email VARCHAR(100);         -- works in MySQL, Oracle, SQL Server, Postgres
-- Postgres extra: add with a default, existing rows get it too
ALTER TABLE staff ADD COLUMN active BOOLEAN NOT NULL DEFAULT true;

SELECT id, name, email, active FROM staff ORDER BY id;
-- result:
--  id | name | email | active
-- ----+------+-------+--------
--   1 | Asha |       | t
--   2 | Ravi |       | t
```

## ALTER COLUMN / MODIFY – change a column
Each system words this differently:
```sql
-- no-run
-- SQL Server
ALTER TABLE staff ALTER COLUMN address VARCHAR(100);
-- MySQL
ALTER TABLE staff MODIFY COLUMN address VARCHAR(100);
-- Oracle
ALTER TABLE staff MODIFY address VARCHAR2(100);
```
PostgreSQL adds the word **`TYPE`**:
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id INT PRIMARY KEY, name TEXT, address VARCHAR(30), grade CHAR(1), pin TEXT);
INSERT INTO staff VALUES (1,'Asha','Pune','A','411001');

ALTER TABLE staff ALTER COLUMN address TYPE VARCHAR(100);

-- my addition: when the old values need converting, say how with USING
ALTER TABLE staff ALTER COLUMN pin TYPE INT USING pin::INT;

-- other column changes in Postgres
ALTER TABLE staff ALTER COLUMN name SET NOT NULL;
ALTER TABLE staff ALTER COLUMN grade SET DEFAULT 'C';

SELECT column_name, data_type, character_maximum_length AS max_len
FROM information_schema.columns
WHERE table_name = 'staff' AND column_name IN ('address', 'pin')
ORDER BY column_name;
-- result:
--  column_name |     data_type     | max_len
-- -------------+-------------------+---------
--  address     | character varying |     100
--  pin         | integer           |
```

## DROP – remove a column
This is **permanent**: the column and all its values are gone.
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id INT PRIMARY KEY, name TEXT, grade CHAR(1));

ALTER TABLE staff DROP COLUMN grade;
-- Postgres extra: IF EXISTS avoids an error if it is already gone
ALTER TABLE staff DROP COLUMN IF EXISTS grade;

SELECT string_agg(column_name, ', ' ORDER BY ordinal_position) AS columns_left
FROM information_schema.columns WHERE table_name = 'staff';
-- result:
--  columns_left
-- --------------
--  id, name
```

## RENAME COLUMN
Keeps the type and data, changes only the name.
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id INT PRIMARY KEY, name TEXT);
INSERT INTO staff VALUES (1, 'Neha');

ALTER TABLE staff RENAME COLUMN name TO employee_name;
SELECT * FROM staff;
-- result:
--  id | employee_name
-- ----+---------------
--   1 | Neha
```
(SQL Server: `EXEC sp_rename 'staff.name', 'employee_name', 'COLUMN';`)

## RENAME TO – rename the table
```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id INT PRIMARY KEY, employee_name TEXT);
INSERT INTO staff VALUES (1, 'Neha');

ALTER TABLE staff RENAME TO employees;    -- MySQL, PostgreSQL, Oracle (not SQL Server)
SELECT * FROM employees;
-- result:
--  id | employee_name
-- ----+---------------
--   1 | Neha
```

**In short:** `ADD` / `DROP COLUMN` / `ALTER COLUMN ... TYPE` (Postgres) or `MODIFY` (MySQL/Oracle) / `RENAME COLUMN` / `RENAME TO`.

---
← [SQL Temporary Tables](06-sql-temporary-tables.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL Auto Increment](08-sql-auto-increment.md) →
