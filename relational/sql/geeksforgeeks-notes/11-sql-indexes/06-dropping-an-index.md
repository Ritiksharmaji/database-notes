# Dropping an Index (DROP INDEX)
> Part of **SQL Indexes** (GeeksforGeeks SQL tutorial, section 11). Notes are in my own words.

Indexes make reads faster but **every INSERT/UPDATE/DELETE must update them**, and they take disk space. If an index is not used, **drop it**.

Key points:
1. Dropping unused indexes saves **storage** and **write time**.
2. An index that belongs to a **PRIMARY KEY or UNIQUE constraint** cannot be dropped directly; drop the **constraint** instead.
3. `IF EXISTS` avoids an error when the index is not there.

## Same thing in MySQL / SQL Server / PostgreSQL
| Database | Drop an index |
|---|---|
| SQL Server | `DROP INDEX index_name ON table_name;` |
| MySQL | `DROP INDEX index_name ON table_name;` or `ALTER TABLE t DROP INDEX index_name;` |
| PostgreSQL | `DROP INDEX index_name;` (no `ON table`, index names are unique per schema) |
| Oracle (my addition) | `DROP INDEX index_name;` |

```sql
-- no-run
-- SQL Server / MySQL
DROP INDEX idx_sales_product_qty ON sales;
```

## Example (PostgreSQL)
```sql
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (
    emp_id   INT,
    emp_name VARCHAR(20),
    age      INT,
    dob      DATE,
    salary   NUMERIC(7, 2)
);

-- step 1: create an index on two columns
CREATE INDEX idx_emp_id_name ON employee (emp_id, emp_name);
SELECT count(*) FROM pg_indexes WHERE tablename = 'employee';   -- result: 1

-- step 2: drop it (IF EXISTS = no error if it is already gone)
DROP INDEX IF EXISTS idx_emp_id_name;
DROP INDEX IF EXISTS idx_emp_id_name;   -- second time: only a NOTICE, not an error
-- NOTICE:  index "idx_emp_id_name" does not exist, skipping

-- step 3: verify
SELECT count(*) FROM pg_indexes WHERE tablename = 'employee';   -- result: 0
```

## Dropping the index of a PRIMARY KEY
```sql
-- no-run
DROP INDEX students_pkey;
-- ERROR:  cannot drop index students_pkey because constraint students_pkey on table students requires it
-- HINT:  You can drop constraint students_pkey on table students instead.
```

```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id INT PRIMARY KEY, name TEXT);

ALTER TABLE students DROP CONSTRAINT students_pkey;   -- this also removes the index
SELECT count(*) FROM pg_indexes WHERE tablename = 'students';   -- result: 0
```

(my addition) On a busy production table use `DROP INDEX CONCURRENTLY name;` (and `CREATE INDEX CONCURRENTLY`) so normal reads/writes are not blocked. It cannot run inside a transaction block.

---
← [Unique Index](05-unique-index.md) | [Section overview](README.md) · [Quick view](notes.md) | [Altering, Rebuilding and Renaming an Index](07-altering-rebuilding-and-renaming-an-index.md) →
