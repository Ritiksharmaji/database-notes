# Table Management
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 3. Notes are in my own words.

```
 Life of a table
 CREATE TABLE  -->  ALTER TABLE  -->  TRUNCATE TABLE      -->  DROP TABLE
 (make shape)       (change shape)    (empty rows,             (remove shape
                                       keep shape)              + rows + indexes)
```

## ===== CREATE TABLE =====
`CREATE TABLE` makes a **new table** by describing its **structure**:
- the **column names** and the **data type** of each column,
- optional **constraints** (rules) that keep the data correct,
- so that rows are stored in an **organised, predictable** shape.

### Syntax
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

### Example: a `staff` table, then insert rows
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

### Create a table from an existing table: CREATE TABLE AS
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

### Other useful CREATE TABLE forms (my addition)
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

### One line to remember
**`CREATE TABLE t (col type constraint, ...)` defines the shape; `CREATE TABLE t2 AS SELECT ...` copies data but not constraints; `LIKE t INCLUDING ALL` copies the shape with constraints.**

## ===== ALTER TABLE =====
`ALTER TABLE` changes the **structure** of an existing table and **keeps its data**:
- add, change, drop or rename **columns**, or rename the **table**;
- add or remove **constraints** (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `CHECK`).

### Syntax
```sql
-- no-run
ALTER TABLE table_name action;
```
| Part | Meaning |
|---|---|
| `table_name` | the existing table |
| `action` | what to do: `ADD COLUMN`, `DROP COLUMN`, `ALTER COLUMN`, `RENAME COLUMN`, `RENAME TO`, `ADD CONSTRAINT`, `DROP CONSTRAINT`, ... |

### The six examples in one block
Start from a small `staff` table, then change it step by step.
```sql
DROP TABLE IF EXISTS staff, staff_members CASCADE;
CREATE TABLE staff (
  staff_id   int PRIMARY KEY,
  first_name varchar(50) NOT NULL,
  dept       varchar(50),
  salary     numeric(10,2)
);
INSERT INTO staff VALUES (1, 'Asha', 'HR', 42000), (2, 'Ravi', 'Finance', 58000), (3, 'Neha', 'IT', 71000);

ALTER TABLE staff ADD COLUMN email varchar(100);                    -- 1. add a column (NULL in old rows)
ALTER TABLE staff RENAME COLUMN dept TO department;                 -- 2. rename a column
ALTER TABLE staff ALTER COLUMN first_name TYPE varchar(100);        -- 3. change a column's type
ALTER TABLE staff RENAME TO staff_members;                          -- 4. rename the table
ALTER TABLE staff_members ADD CONSTRAINT chk_min_salary CHECK (salary >= 30000);  -- 5. add a CHECK
ALTER TABLE staff_members DROP COLUMN email;                        -- 6. drop a column

SELECT column_name, data_type, character_maximum_length
FROM information_schema.columns
WHERE table_name = 'staff_members'
ORDER BY ordinal_position;
-- result:
--  column_name |     data_type     | character_maximum_length
-- -------------+-------------------+--------------------------
--  staff_id    | integer           |
--  first_name  | character varying |                      100
--  department  | character varying |                       50
--  salary      | numeric           |
```
Each statement answers `ALTER TABLE`. After step 5 the new rule is enforced:
```sql
-- no-run
INSERT INTO staff_members VALUES (4, 'Karan', 'IT', 25000);
-- ERROR:  new row for relation "staff_members" violates check constraint "chk_min_salary"
-- DETAIL:  Failing row contains (4, Karan, IT, 25000.00).
```

### More ALTER TABLE actions (my addition)
Several actions can go into **one** `ALTER TABLE`, separated by commas.
```sql
DROP TABLE IF EXISTS products CASCADE;
CREATE TABLE products (
  sku    text,
  title  text,
  price  text,          -- stored as text by mistake
  stock  int
);
INSERT INTO products VALUES ('P1', 'Pen', '20', 100), ('P2', 'Notebook', '55.50', 40);

ALTER TABLE products
  ADD COLUMN category text DEFAULT 'stationery',                    -- old rows get the default
  ALTER COLUMN price TYPE numeric(8,2) USING price::numeric,        -- USING converts old values
  ALTER COLUMN title SET NOT NULL,
  ALTER COLUMN stock SET DEFAULT 0,
  ADD CONSTRAINT products_pkey PRIMARY KEY (sku);

ALTER TABLE products ALTER COLUMN category DROP DEFAULT;
ALTER TABLE products ADD CONSTRAINT price_positive CHECK (price > 0);
ALTER TABLE products DROP CONSTRAINT price_positive;
ALTER TABLE IF EXISTS no_such_table ADD COLUMN x int;   -- NOTICE: relation "no_such_table" does not exist, skipping

SELECT * FROM products ORDER BY sku;
-- result:
--  sku |  title   | price | stock |  category
-- -----+----------+-------+-------+------------
--  P1  | Pen      | 20.00 |   100 | stationery
--  P2  | Notebook | 55.50 |    40 | stationery
```
Errors I hit (real messages):
```sql
-- no-run
ALTER TABLE products ALTER COLUMN title TYPE int;
-- ERROR:  column "title" cannot be cast automatically to type integer
-- HINT:  You might need to specify "USING title::integer".

ALTER TABLE products ADD CONSTRAINT stock_big CHECK (stock > 50);
-- ERROR:  check constraint "stock_big" of relation "products" is violated by some row
--   (existing rows are checked; add NOT VALID to skip old rows)
```

| Action | Statement |
|---|---|
| add column | `ADD COLUMN c type [constraint]` |
| drop column | `DROP COLUMN c [CASCADE]` |
| rename column | `RENAME COLUMN a TO b` |
| change type | `ALTER COLUMN c TYPE t [USING expr]` |
| set / drop default | `ALTER COLUMN c SET DEFAULT v` / `DROP DEFAULT` |
| set / drop not null | `ALTER COLUMN c SET NOT NULL` / `DROP NOT NULL` |
| add constraint | `ADD CONSTRAINT name CHECK/UNIQUE/PRIMARY KEY/FOREIGN KEY ...` |
| drop constraint | `DROP CONSTRAINT name` |
| rename table | `RENAME TO new_name` |
| move to schema | `SET SCHEMA s` |

### One line to remember
**`ALTER TABLE t ADD/DROP/RENAME COLUMN`, `ALTER COLUMN ... TYPE/SET DEFAULT/SET NOT NULL`, `ADD/DROP CONSTRAINT`, `RENAME TO` – the data stays.**

## ===== DROP TABLE =====
`DROP TABLE` **permanently removes** a table:
- the **structure** and all **rows**, plus its **indexes, constraints, triggers** and other objects that belong to it;
- the table's **disk space is released**;
- one command can drop **one or many tables**.

### Syntax
```sql
-- no-run
DROP TABLE [IF EXISTS] table_name [, ...] [CASCADE | RESTRICT];
```
| Part | Meaning |
|---|---|
| `table_name` | table(s) to delete |
| `IF EXISTS` (optional) | no error if the table is missing – just a NOTICE |
| `CASCADE` (optional) | also drop objects that **depend** on the table (foreign keys pointing to it, views using it) |
| `RESTRICT` (optional, **default**) | refuse to drop if anything depends on the table |

### Setup for the examples
```sql
DROP TABLE IF EXISTS departments, staff, staff_backup, old_logs CASCADE;
CREATE TABLE departments (dept_id int PRIMARY KEY, dept_name text);
CREATE TABLE staff (
  staff_id int PRIMARY KEY,
  name     text,
  dept_id  int REFERENCES departments(dept_id)     -- staff depends on departments
);
CREATE TABLE staff_backup (LIKE staff);
CREATE TABLE old_logs (msg text);
INSERT INTO departments VALUES (10, 'IT'), (20, 'HR');
INSERT INTO staff VALUES (1, 'Asha', 10), (2, 'Ravi', 20);
CREATE VIEW it_people AS                            -- this view also depends on departments
  SELECT s.name FROM staff s JOIN departments d USING (dept_id) WHERE d.dept_name = 'IT';

-- 1. drop one table
DROP TABLE old_logs;

-- 2. drop only if it exists (no error the second time)
DROP TABLE IF EXISTS old_logs;
-- NOTICE:  table "old_logs" does not exist, skipping

-- 3. drop with CASCADE: removes the FK constraint on staff and the view
DROP TABLE departments CASCADE;
-- NOTICE:  drop cascades to 2 other objects
-- DETAIL:  drop cascades to constraint staff_dept_id_fkey on table staff
-- drop cascades to view it_people

SELECT count(*) AS views_left FROM pg_views WHERE viewname = 'it_people';
-- result: 0
-- staff itself is NOT dropped: only its foreign-key constraint is removed.

-- 4. drop several tables at once
DROP TABLE IF EXISTS staff_backup, staff;
SELECT count(*) AS tables_left FROM pg_tables
WHERE schemaname = 'public' AND tablename IN ('departments', 'staff', 'staff_backup', 'old_logs');
-- result: 0
```

What happens without CASCADE (real messages):
```sql
-- no-run
DROP TABLE old_logs;            -- already dropped
-- ERROR:  table "old_logs" does not exist

DROP TABLE departments;         -- same as DROP TABLE departments RESTRICT;
-- ERROR:  cannot drop table departments because other objects depend on it
-- DETAIL:  constraint staff_dept_id_fkey on table staff depends on table departments
-- view it_people depends on table departments
-- HINT:  Use DROP ... CASCADE to drop the dependent objects too.
```

### Troubleshooting
| Problem | Fix |
|---|---|
| Table does not exist | add `IF EXISTS` |
| Other objects depend on it | `CASCADE` to drop them too, or keep the default `RESTRICT` and remove/fix them yourself first |
| Permission denied (`must be owner of table x`) | only the owner, a member of the owning role, or a superuser can drop it |
| Data loss | there is **no undo** outside a transaction – take a backup (`pg_dump -t table`) first |

(my addition) In Postgres, `DROP TABLE` **is transactional**: inside `BEGIN ... ROLLBACK` the table comes back.

### One line to remember
**`DROP TABLE [IF EXISTS] t1, t2 [CASCADE]` – RESTRICT is the default; CASCADE removes dependent views and FK constraints, not the other tables.**

## ===== TRUNCATE TABLE =====
`TRUNCATE` **removes all rows** from one or more tables **very fast**. The table **structure, indexes and constraints stay**.

Key points:
- **Fast:** it does not scan and delete rows one by one (like `DELETE`); it simply gives the table new, empty storage.
- **Many tables** in one statement.
- **Transactional:** inside a transaction it can be **rolled back**.
- Note: identity/serial counters **keep going** by default; use **`RESTART IDENTITY`** to reset them.

### Syntax
```sql
-- no-run
TRUNCATE [TABLE] [ONLY] table_name [, ...]
  [RESTART IDENTITY | CONTINUE IDENTITY]
  [CASCADE | RESTRICT];
```
| Option | Meaning |
|---|---|
| `table_name` | table(s) to empty |
| `RESTART IDENTITY` | reset sequences owned by the table's columns (serial/identity start again at 1) |
| `CONTINUE IDENTITY` (**default**) | keep the counters where they are |
| `CASCADE` | also empty tables that **reference** these tables with foreign keys |
| `RESTRICT` (**default**) | refuse if another table references it (and isn't in the list) |

### Examples
```sql
DROP TABLE IF EXISTS leave_requests, employees, projects CASCADE;
CREATE TABLE employees (
  emp_id  int GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  name    text NOT NULL
);
CREATE TABLE leave_requests (
  req_id  serial PRIMARY KEY,
  emp_id  int REFERENCES employees(emp_id),      -- child of employees
  days    int
);
CREATE TABLE projects (proj_id serial PRIMARY KEY, title text);
INSERT INTO employees (name) VALUES ('Asha'), ('Ravi'), ('Neha');
INSERT INTO leave_requests (emp_id, days) VALUES (1, 2), (3, 5);
INSERT INTO projects (title) VALUES ('Portal'), ('Payroll');

-- Example 1: empty one table (identity continues by default)
TRUNCATE TABLE projects;
SELECT count(*) AS project_rows FROM projects;                       -- 0
INSERT INTO projects (title) VALUES ('Mobile app') RETURNING proj_id;
-- result: 3        (counter did NOT reset)

-- Example 3: RESTART IDENTITY
TRUNCATE projects RESTART IDENTITY;
INSERT INTO projects (title) VALUES ('Mobile app') RETURNING proj_id;
-- result: 1

-- Example 4: CASCADE through a foreign key
TRUNCATE TABLE employees CASCADE;
-- NOTICE:  truncate cascades to table "leave_requests"
SELECT (SELECT count(*) FROM employees) AS emp_rows, (SELECT count(*) FROM leave_requests) AS leave_rows;
-- result:
--  emp_rows | leave_rows
-- ----------+------------
--         0 |          0

-- Example 2: several tables at once (+ reset their counters)
INSERT INTO employees (name) VALUES ('Karan') RETURNING emp_id;      -- 4
TRUNCATE leave_requests, employees RESTART IDENTITY;
INSERT INTO employees (name) VALUES ('Karan') RETURNING emp_id;      -- 1

-- TRUNCATE can be rolled back
BEGIN;
TRUNCATE employees CASCADE;
ROLLBACK;
SELECT count(*) AS emp_rows FROM employees;
-- result: 1        (Karan is still there)
```
Without CASCADE, a referenced table can't be truncated alone:
```sql
-- no-run
TRUNCATE TABLE employees;
-- ERROR:  cannot truncate a table referenced in a foreign key constraint
-- DETAIL:  Table "leave_requests" references "employees".
-- HINT:  Truncate table "leave_requests" at the same time, or use TRUNCATE ... CASCADE.
```

### TRUNCATE vs DELETE vs DROP (my addition)
| | `DELETE FROM t` | `TRUNCATE t` | `DROP TABLE t` |
|---|---|---|---|
| Removes | chosen rows (`WHERE`) or all | all rows | rows **and** the table |
| Speed on big tables | slow (row by row, leaves dead rows for VACUUM) | very fast | very fast |
| `WHERE` allowed | yes | no | no |
| Fires row `DELETE` triggers | yes | no (has its own TRUNCATE trigger) | no |
| Resets identity | no | only with `RESTART IDENTITY` | n/a |
| Rollback in Postgres | yes | yes | yes |
| Lock | row locks | ACCESS EXCLUSIVE (blocks readers) | ACCESS EXCLUSIVE |
| `RETURNING` | yes | no | no |

### Troubleshooting
| Problem | Fix |
|---|---|
| Foreign key blocks it | `CASCADE`, or list the child table in the **same** TRUNCATE (`TRUNCATE child, parent;`) |

(my addition) The usual advice "truncate the child first, then the parent" does **not** work in Postgres: I tested `TRUNCATE c1;` then `TRUNCATE p1;` and the second one still failed with "cannot truncate a table referenced in a foreign key constraint", even though `c1` was empty. The check looks at the FK, not at the data. (`DELETE FROM p1;` does work once the child is empty.)
| Counters didn't reset | add `RESTART IDENTITY` |
| Permission denied | need the `TRUNCATE` privilege on the table (or be the owner) |
| Data loss | all rows are gone once committed – back up first |

### One line to remember
**`TRUNCATE t1, t2 [RESTART IDENTITY] [CASCADE]` empties tables fast and keeps their structure; it can be rolled back.**

See also: [SQL table notes](../../../sql/geeksforgeeks-notes/03-sql-tables/notes.md)

## ===== Mini project: Course registration tables =====
(my addition) Build, change, back up, empty and drop a small course-registration schema using only the commands of this section.
```sql
DROP TABLE IF EXISTS registrations, registrations_2026, students, courses CASCADE;

-- 1. CREATE TABLE with constraints
CREATE TABLE students (
  student_id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name       text NOT NULL,
  email      text UNIQUE
);
CREATE TABLE courses (
  code     varchar(10) PRIMARY KEY,
  title    text NOT NULL,
  credits  int CHECK (credits BETWEEN 1 AND 6)
);
CREATE TABLE registrations (
  student_id int REFERENCES students,
  code       varchar(10) REFERENCES courses,
  term       text DEFAULT '2026-odd',
  PRIMARY KEY (student_id, code)
);
INSERT INTO students (name, email) VALUES ('Asha', 'asha@uni.in'), ('Ravi', 'ravi@uni.in'), ('Neha', 'neha@uni.in');
INSERT INTO courses VALUES ('DB101', 'Databases', 4), ('JV201', 'Java', 3), ('PG301', 'PostgreSQL Admin', 2);
INSERT INTO registrations (student_id, code) VALUES (1, 'DB101'), (1, 'PG301'), (2, 'DB101'), (3, 'JV201');

-- 2. credits per student
SELECT s.name, sum(c.credits) AS credits
FROM registrations r JOIN students s USING (student_id) JOIN courses c USING (code)
GROUP BY s.name ORDER BY s.name;
-- result:
--  name | credits
-- ------+---------
--  Asha |       6
--  Neha |       3
--  Ravi |       4

-- 3. ALTER TABLE: add a grade column with a CHECK, rename a column
ALTER TABLE registrations ADD COLUMN grade char(1) CHECK (grade IN ('A','B','C','D','F'));
ALTER TABLE courses RENAME COLUMN title TO course_title;
UPDATE registrations SET grade = 'A' WHERE student_id = 1 AND code = 'DB101';
SELECT student_id, code, grade FROM registrations WHERE grade IS NOT NULL;
-- result:  1 | DB101 | A

-- 4. CREATE TABLE AS: archive this term
CREATE TABLE registrations_2026 AS SELECT * FROM registrations WHERE term = '2026-odd';
SELECT count(*) AS archived FROM registrations_2026;
-- result: 4

-- 5. TRUNCATE: start a new term (child table only, parents untouched)
TRUNCATE registrations;
SELECT (SELECT count(*) FROM registrations) AS current_rows,
       (SELECT count(*) FROM registrations_2026) AS archived_rows,
       (SELECT count(*) FROM students) AS students;
-- result:
--  current_rows | archived_rows | students
-- --------------+---------------+----------
--             0 |             4 |        3

-- 6. course with the most archived registrations
SELECT c.course_title, count(*) AS regs
FROM registrations_2026 a JOIN courses c USING (code)
GROUP BY c.course_title ORDER BY regs DESC, c.course_title LIMIT 1;
-- result:  Databases | 2

-- 7. DROP TABLE: try to remove courses (still referenced by registrations)
DROP TABLE courses CASCADE;            -- drops only the FK on registrations
SELECT count(*) AS fk_left FROM pg_constraint
WHERE conrelid = 'registrations'::regclass AND contype = 'f';
-- result: 1   (the FK to students is still there)

-- 8. clean up
DROP TABLE IF EXISTS registrations, registrations_2026, students;
```

### One line to remember
**CREATE defines, ALTER reshapes, TRUNCATE empties (fast, keeps shape), DROP deletes everything – add IF EXISTS / CASCADE / RESTART IDENTITY when you need them.**

## Practice questions
1. You ran `CREATE TABLE marks_copy AS SELECT * FROM marks;`. Does `marks_copy` have the primary key of `marks`?
<details><summary>Answer</summary>

No. `CREATE TABLE ... AS` copies only column names, types and rows. Constraints, defaults and indexes are not copied. Use `CREATE TABLE marks_copy (LIKE marks INCLUDING ALL);` followed by `INSERT INTO marks_copy SELECT * FROM marks;` if you need them.
</details>

2. Change column `price` from `text` to `numeric(8,2)` when it already holds values like `'20'`.
<details><summary>Answer</summary>

`ALTER TABLE products ALTER COLUMN price TYPE numeric(8,2) USING price::numeric;` – without `USING`, Postgres refuses with "cannot be cast automatically".
</details>

3. `TRUNCATE orders;` fails with "cannot truncate a table referenced in a foreign key constraint". Give two fixes.
<details><summary>Answer</summary>

(a) `TRUNCATE orders CASCADE;` (also empties the referencing tables), or (b) list the child table too: `TRUNCATE order_items, orders;`. Truncating the child first and then the parent separately does **not** work, because the FK still exists; the referencing table must be in the same TRUNCATE.
</details>

4. What does `DROP TABLE departments CASCADE;` remove when `staff.dept_id` references it and a view joins both tables?
<details><summary>Answer</summary>

It drops `departments`, the view, and the foreign-key **constraint** on `staff`. The `staff` table and its rows stay.
</details>
