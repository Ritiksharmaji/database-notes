# UNIQUE Index
> Part of **Indexes** (GeeksforGeeks PostgreSQL tutorial, section 13). Notes are in my own words.

A **UNIQUE index** makes sure no two rows have the **same value** in the indexed column (or the **same combination** of values when several columns are listed).

Key points:
- It **blocks duplicate values**.
- It protects **data integrity**, and because it is a normal B-tree, it **also speeds up lookups** on that column.
- It can be on **one column** or **many columns**.

## Syntax
```sql
-- no-run
CREATE UNIQUE INDEX index_name ON table_name (column_name [, ...]);
```

## Working: sample table and examples
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
  employee_id int PRIMARY KEY,
  full_name   text NOT NULL,
  department  text NOT NULL,
  email       text
);
INSERT INTO employees VALUES
  (101, 'Asha Rao',    'HR',    'asha@corp.in'),
  (102, 'Ravi Kumar',  'IT',    'ravi@corp.in'),
  (103, 'Neha Singh',  'Sales', 'neha@corp.in'),
  (104, 'Karan Mehta', 'IT',    'karan@corp.in');

-- Example 1: unique index on one column
CREATE UNIQUE INDEX idx_email ON employees (email);

-- Example 2: unique index on two columns (the PAIR must be unique)
CREATE UNIQUE INDEX idx_department_email ON employees (department, email);

SELECT indexname, indexdef FROM pg_indexes
WHERE tablename = 'employees' ORDER BY indexname;
--       indexname       |                                       indexdef
-- ----------------------+--------------------------------------------------------------------------------------
--  employees_pkey       | CREATE UNIQUE INDEX employees_pkey ON public.employees USING btree (employee_id)
--  idx_department_email | CREATE UNIQUE INDEX idx_department_email ON public.employees USING btree (department, email)
--  idx_email            | CREATE UNIQUE INDEX idx_email ON public.employees USING btree (email)
```
How the two-column rule works: `('IT', 'x@corp.in')` and `('HR', 'x@corp.in')` are **different pairs**, so `idx_department_email` alone would allow both. Only the **same pair twice** is rejected. (Here `idx_email` is stricter and would already reject the second one.)

### Example 3: inserting a duplicate
```sql
-- no-run
INSERT INTO employees VALUES (105, 'Divya Shah', 'HR', 'ravi@corp.in');
-- ERROR:  duplicate key value violates unique constraint "idx_email"
-- DETAIL:  Key (email)=(ravi@corp.in) already exists.
```
The same check, runnable, catching the error inside a `DO` block (my addition):
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (employee_id int PRIMARY KEY, email text);
CREATE UNIQUE INDEX idx_email ON employees (email);
INSERT INTO employees VALUES (101, 'ravi@corp.in');
DO $$
BEGIN
  INSERT INTO employees VALUES (105, 'ravi@corp.in');
EXCEPTION WHEN unique_violation THEN
  RAISE NOTICE 'blocked: %', SQLERRM;
END $$;
-- NOTICE:  blocked: duplicate key value violates unique constraint "idx_email"
SELECT count(*) FROM employees;
--  count
-- -------
--      1
```

## NULLs in a unique index (my addition)
By default **NULL is not equal to NULL**, so a unique index allows **many NULLs**. Since PostgreSQL 15 you can say **`NULLS NOT DISTINCT`** to allow only one NULL.
```sql
DROP TABLE IF EXISTS phones CASCADE;
CREATE TABLE phones (id int, phone text);
CREATE UNIQUE INDEX idx_phone ON phones (phone);
INSERT INTO phones VALUES (1, NULL), (2, NULL), (3, NULL);   -- all accepted
SELECT count(*) AS null_phones FROM phones WHERE phone IS NULL;
--  null_phones
-- -------------
--            3

DROP INDEX idx_phone;
DELETE FROM phones WHERE id > 1;
CREATE UNIQUE INDEX idx_phone_strict ON phones (phone) NULLS NOT DISTINCT;
INSERT INTO phones VALUES (2, NULL) ON CONFLICT DO NOTHING;   -- second NULL is now a conflict
SELECT count(*) AS null_phones FROM phones WHERE phone IS NULL;
--  null_phones
-- -------------
--            1
```

## UNIQUE constraint vs UNIQUE index (my addition)
| | `UNIQUE` constraint | `CREATE UNIQUE INDEX` |
|---|---|---|
| How | `ALTER TABLE t ADD CONSTRAINT c UNIQUE (col)` | `CREATE UNIQUE INDEX i ON t (col)` |
| Under the hood | Creates a unique B-tree index | Is the unique B-tree index |
| Can be a target of a **foreign key** | Yes | Yes (a full, non-partial one) |
| Can be **partial** (`WHERE`) or on an **expression** | No | **Yes** |
| Shows in `\d` as | `UNIQUE CONSTRAINT` | plain `UNIQUE` index |

Rule of thumb: use a **constraint** for business rules ("email must be unique"); use a **unique index** when you need `WHERE` or an expression (e.g. unique `lower(email)`).

**One line to remember:** a UNIQUE index rejects duplicate values (or duplicate combinations), but lets multiple NULLs in unless you say `NULLS NOT DISTINCT`.

---
← [DROP INDEX](03-drop-index.md) | [Section overview](README.md) · [Quick view](notes.md) | [Multicolumn Indexes](05-multicolumn-indexes.md) →
