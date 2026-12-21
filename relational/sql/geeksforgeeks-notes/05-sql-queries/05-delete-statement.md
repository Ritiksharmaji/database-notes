# DELETE Statement
> Part of **SQL Queries** (GeeksforGeeks SQL tutorial, section 5). Notes are in my own words.

`DELETE` **removes rows** from a table. The **table itself stays** (its columns, constraints and indexes are kept). This is different from `DROP TABLE`, which removes the whole table.

Key points:
- Rows are chosen by a **condition** (`WHERE`).
- The table structure, constraints and indexes remain.
- It can remove **one row, many rows or all rows**.

## Syntax
```sql
-- no-run
DELETE FROM table_name WHERE some_condition;
```
- `table_name` – the table.
- `some_condition` – which rows to remove. **No WHERE = all rows are removed.**

There is **no `*`** in DELETE. `DELETE * FROM employees;` is **invalid** SQL (MS Access allows it, real SQL databases do not).
```sql
-- no-run
DELETE * FROM employees;
-- PostgreSQL: ERROR:  syntax error at or near "*"
```

## Examples
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
    id         INT PRIMARY KEY,
    name       VARCHAR(30),
    email      VARCHAR(60),
    department VARCHAR(30)
);
INSERT INTO employees VALUES
    (1, 'Asha',  'asha@co.in',  'Development'),
    (2, 'Ravi',  'ravi@co.in',  'Testing'),
    (3, 'Neha',  'neha@co.in',  'Development'),
    (4, 'Karan', 'karan@co.in', 'HR'),
    (5, 'Meera', 'meera@co.in', 'Development');

-- Intro: remove one row by id
DELETE FROM employees WHERE id = 5;

-- Example 1: one row by name
DELETE FROM employees WHERE name = 'Karan';
SELECT id, name FROM employees ORDER BY id;
--  id | name
-- ----+------
--   1 | Asha
--   2 | Ravi
--   3 | Neha

-- Example 2: many rows with one condition
DELETE FROM employees WHERE department = 'Development';
SELECT id, name, department FROM employees;
--  id | name | department
-- ----+------+------------
--   2 | Ravi | Testing

-- Example 3: all rows (no WHERE). Table stays, but is empty.
DELETE FROM employees;
SELECT count(*) FROM employees;
-- result: 0
```

## Undo a DELETE with ROLLBACK
DELETE is DML, so inside a **transaction** you can undo it with `ROLLBACK`. Use it to recover from a mistake, or to test a delete and then cancel it.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(30));
INSERT INTO employees VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha');

BEGIN;
DELETE FROM employees;                 -- oops, all rows
SELECT count(*) FROM employees;        -- inside the transaction
-- result: 0
ROLLBACK;                              -- undo

SELECT count(*) FROM employees;
-- result: 3
```
SQL Server writes `BEGIN TRANSACTION;` instead of `BEGIN;`. In psql/most tools each statement is **auto-committed** unless you start a transaction first, so after a plain DELETE it is too late to roll back.

## DELETE vs TRUNCATE vs DROP (my addition)
| | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Removes | chosen rows (or all) | all rows | the whole table |
| WHERE allowed | yes | no | no |
| Table stays | yes | yes | no |
| Speed on big tables | slower (row by row) | very fast | fast |
| Fires row triggers | yes | no | no |
| Rollback in PostgreSQL | yes | yes (inside a transaction) | yes (inside a transaction) |
| Type | DML | DDL | DDL |

## In short
DELETE removes rows, not the table. No WHERE = empty table. Use a transaction if you may need to undo.

---
← [UPDATE Statement](04-update-statement.md) | [Section overview](README.md) · [Quick view](notes.md) | [Delete Duplicate Rows](06-delete-duplicate-rows.md) →
