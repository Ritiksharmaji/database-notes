# CREATE TABLE
> Part of **Table Management** (GeeksforGeeks PostgreSQL tutorial, section 3). Notes are in my own words.

`CREATE TABLE` makes a **new table** by describing its **structure**:
- the **column names** and the **data type** of each column,
- optional **constraints** (rules) that keep the data correct,
- so that rows are stored in an **organised, predictable** shape.

## Syntax
```sql
-- no-run
CREATE TABLE table_name (
  column_1 data_type [constraint],
  column_2 data_type [constraint],
  ...
  column_n data_type [constraint]
);
```
| Part | Meaning |
|---|---|
| `table_name` | name of the new table |
| `column_1 ... column_n` | the column names |
| `data_type` | what each column may hold (`int`, `text`, `numeric(10,2)`, `date`, ...) |
| `constraint` (optional) | a rule: `PRIMARY KEY`, `NOT NULL`, `UNIQUE`, `CHECK (...)`, `DEFAULT value` |

| Constraint | Rule it adds |
|---|---|
| `PRIMARY KEY` | unique + not null; identifies each row (Postgres also builds a btree index) |
| `NOT NULL` | value is required |
| `UNIQUE` | no two rows may have the same value (NULLs are allowed, and don't clash) |
| `CHECK (cond)` | every row must make `cond` true (or NULL) |
| `DEFAULT value` | used when the INSERT does not give this column (strictly a column default, not a constraint) |
| `REFERENCES t(col)` | (my addition) foreign key: value must exist in another table |

## Example: a `staff` table, then insert rows
The table has a primary key, two NOT NULL columns, a CHECK on salary, a UNIQUE email and a default join date. The INSERT leaves out `joined_on`, so the **default** (`CURRENT_DATE`) is used.
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (
  staff_id    int PRIMARY KEY,
  first_name  varchar(50) NOT NULL,
  last_name   varchar(50) NOT NULL,
  dept        varchar(50),
  salary      numeric(10,2) CHECK (salary >= 0),
  email       text UNIQUE,
  joined_on   date DEFAULT CURRENT_DATE
);

INSERT INTO staff (staff_id, first_name, last_name, dept, salary, email) VALUES
  (1, 'Asha',  'Kulkarni', 'HR',        42000, 'asha@corp.in'),
  (2, 'Ravi',  'Menon',    'Finance',   58000, 'ravi@corp.in'),
  (3, 'Neha',  'Joshi',    'IT',        71000, 'neha@corp.in'),
  (4, 'Karan', 'Singh',    'Marketing', 50000, 'karan@corp.in'),
  (5, 'Meera', 'Iyer',     'IT',        64000, 'meera@corp.in');

SELECT staff_id, first_name, dept, salary, joined_on = CURRENT_DATE AS joined_today FROM staff;
-- result:
--  staff_id | first_name |   dept    |  salary  | joined_today
-- ----------+------------+-----------+----------+--------------
--         1 | Asha       | HR        | 42000.00 | t
--         2 | Ravi       | Finance   | 58000.00 | t
--         3 | Neha       | IT        | 71000.00 | t
--         4 | Karan      | Marketing | 50000.00 | t
--         5 | Meera      | IT        | 64000.00 | t
-- (joined_on got today's date from the DEFAULT)
```

What each constraint does when broken (real messages):
```sql
-- no-run
INSERT INTO staff VALUES (6, 'Vikram', 'Rao', 'IT', -10, 'v@corp.in');
-- ERROR:  new row for relation "staff" violates check constraint "staff_salary_check"
-- DETAIL:  Failing row contains (6, Vikram, Rao, IT, -10.00, v@corp.in, 2026-12-21).

INSERT INTO staff (staff_id, first_name) VALUES (7, 'Isha');
-- ERROR:  null value in column "last_name" of relation "staff" violates not-null constraint

INSERT INTO staff VALUES (1, 'Dup', 'Dup', 'IT', 1, 'x@corp.in');
-- ERROR:  duplicate key value violates unique constraint "staff_pkey"
-- DETAIL:  Key (staff_id)=(1) already exists.
```

Look at the table with `\d staff` (psql):
```
                           Table "public.staff"
   Column   |         Type          | Collation | Nullable |   Default
------------+-----------------------+-----------+----------+--------------
 staff_id   | integer               |           | not null |
 first_name | character varying(50) |           | not null |
 last_name  | character varying(50) |           | not null |
 dept       | character varying(50) |           |          |
 salary     | numeric(10,2)         |           |          |
 email      | text                  |           |          |
 joined_on  | date                  |           |          | CURRENT_DATE
Indexes:
    "staff_pkey" PRIMARY KEY, btree (staff_id)
    "staff_email_key" UNIQUE CONSTRAINT, btree (email)
Check constraints:
    "staff_salary_check" CHECK (salary >= 0::numeric)
```
Postgres names constraints for you: `<table>_pkey`, `<table>_<col>_key`, `<table>_<col>_check`. `\dt` lists all tables.

## Create a table from an existing table: CREATE TABLE AS
`CREATE TABLE ... AS SELECT ...` builds a new table **from a query result**: it copies the chosen columns **and their rows**.
```sql
-- no-run
CREATE TABLE new_table_name AS
SELECT column1, column2, ...
FROM existing_table
WHERE condition;
```

Example: a full **backup copy**, and a filtered copy.
```sql
DROP TABLE IF EXISTS staff_backup, it_staff, staff_shape, staff CASCADE;
CREATE TABLE staff (
  staff_id  int PRIMARY KEY,
  name      text NOT NULL,
  dept      text,
  salary    numeric(10,2) CHECK (salary >= 0)
);
INSERT INTO staff VALUES (1, 'Asha', 'HR', 42000), (2, 'Ravi', 'Finance', 58000),
                         (3, 'Neha', 'IT', 71000), (4, 'Meera', 'IT', 64000);

CREATE TABLE staff_backup AS SELECT * FROM staff;                                    -- all rows
CREATE TABLE it_staff AS SELECT staff_id, name, salary FROM staff WHERE dept = 'IT'; -- some rows/cols
CREATE TABLE staff_shape (LIKE staff INCLUDING ALL);       -- (my addition) structure only, no rows

SELECT * FROM it_staff ORDER BY staff_id;
-- result:
--  staff_id | name  |  salary
-- ----------+-------+----------
--         3 | Neha  | 71000.00
--         4 | Meera | 64000.00

SELECT 'staff_backup' AS tbl, count(*) FROM staff_backup
UNION ALL SELECT 'staff_shape', count(*) FROM staff_shape;
-- result:
--      tbl      | count
-- --------------+-------
--  staff_backup |     4
--  staff_shape  |     0

-- which constraints were copied?
SELECT conrelid::regclass AS table_name, conname, contype
FROM pg_constraint
WHERE conrelid IN ('staff'::regclass, 'staff_backup'::regclass, 'staff_shape'::regclass)
ORDER BY 1, 2;
-- result:
--  table_name  |      conname       | contype
-- -------------+--------------------+---------
--  staff       | staff_pkey         | p
--  staff       | staff_salary_check | c
--  staff_shape | staff_salary_check | c
--  staff_shape | staff_shape_pkey   | p
-- staff_backup has NO primary key / check: CREATE TABLE AS copies data, not constraints.
```
psql answers `SELECT 4` for `CREATE TABLE ... AS` – the number of rows copied.

| Way (my addition) | Copies columns | Copies rows | Copies PK/CHECK/defaults/indexes |
|---|---|---|---|
| `CREATE TABLE t2 AS SELECT * FROM t` | yes | yes | no |
| `CREATE TABLE t2 AS SELECT * FROM t WITH NO DATA` | yes | no | no |
| `CREATE TABLE t2 (LIKE t INCLUDING ALL)` | yes | no | yes |
| `SELECT * INTO t2 FROM t` | yes | yes | no (older form of CREATE TABLE AS) |

## Other useful CREATE TABLE forms (my addition)
```sql
DROP TABLE IF EXISTS temp_marks CASCADE;
-- TEMP table: lives only for this session, then disappears
CREATE TEMP TABLE temp_marks (name text, marks int);
INSERT INTO temp_marks VALUES ('Asha', 80);
SELECT relname, relpersistence FROM pg_class WHERE relname = 'temp_marks';
-- result:
--   relname   | relpersistence
-- ------------+----------------
--  temp_marks | t                    (t = temporary, p = permanent, u = unlogged)

DROP TABLE IF EXISTS tickets CASCADE;
-- identity column + timestamptz default
CREATE TABLE IF NOT EXISTS tickets (
  ticket_id  int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  title      text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);
INSERT INTO tickets (title) VALUES ('Login fails'), ('Slow report') RETURNING ticket_id, title;
-- result:
--  ticket_id |    title
-- -----------+-------------
--          1 | Login fails
--          2 | Slow report
```
`CREATE TABLE IF NOT EXISTS` only prints a NOTICE if the table is already there (it does **not** check that the columns match).

## One line to remember
**`CREATE TABLE t (col type constraint, ...)` defines the shape; `CREATE TABLE t2 AS SELECT ...` copies data but not constraints; `LIKE t INCLUDING ALL` copies the shape with constraints.**

---
[Section overview](README.md) · [Quick view](notes.md) | [ALTER TABLE](02-alter-table.md) →
