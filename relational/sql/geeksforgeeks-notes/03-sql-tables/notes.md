# SQL Tables
> Source topics: GeeksforGeeks SQL tutorial, section 3. Notes are in my own words.

All runnable examples are for **PostgreSQL 17**. Each ```sql block runs on its own in an empty database (it drops and re-creates its own tables). MySQL / SQL Server / Oracle / MS Access forms are in `-- no-run` blocks with the dialect named. Error messages shown in `-- no-run` blocks are **real Postgres 17 output** that I got when I tried them.

## ===== SQL CREATE TABLE =====
`CREATE TABLE` makes a **new table**: you give the table a name and list its **columns**, each with a **data type** (and optional size and rules).

It lets you:
- create new tables,
- decide the column names and their types,
- organise data in a clear row-and-column shape.

### Syntax
```sql
-- no-run
CREATE TABLE table_name (
    column_1 datatype,
    column_2 datatype,
    ...
    column_n datatype(size)
);
```
- `table_name` – name of the new table
- `column_1 ...` – names of the columns
- `datatype` – what kind of value each column holds (and its size, like `VARCHAR(50)`)

### Working example
A `customer` table with a primary key and a `CHECK` rule on age:
```sql
DROP TABLE IF EXISTS customer CASCADE;

CREATE TABLE customer (
    customer_id INT PRIMARY KEY,
    first_name  VARCHAR(50),
    last_name   VARCHAR(50),
    country     VARCHAR(50),
    age         INT CHECK (age >= 0 AND age <= 99),   -- only 0..99 allowed
    phone       VARCHAR(15)                           -- see note below
);

INSERT INTO customer VALUES
 (1, 'Asha',  'Rao',   'India',     22, '98200 11111'),
 (2, 'Ravi',  'Kumar', 'Nepal',     25, '98200 22222'),
 (3, 'Neha',  'Shah',  'Singapore', 21, '98200 33333'),
 (4, 'Karan', 'Das',   'Canada',    24, '98200 44444'),
 (5, 'Jaya',  'Iyer',  'Kenya',     23, '98200 55555');

SELECT customer_id, first_name, country, age FROM customer;
-- result:
--  customer_id | first_name |  country  | age
-- -------------+------------+-----------+-----
--            1 | Asha       | India     |  22
--            2 | Ravi       | Nepal     |  25
--            3 | Neha       | Singapore |  21
--            4 | Karan      | Canada    |  24
--            5 | Jaya       | Kenya     |  23
```

**Phone number type:** you often see `phone INT(10)` in MySQL examples. That is a bad idea (my addition): a phone "number" is really **text** – it can start with `0` or `+`, contain spaces, and a 10-digit number like 9876543210 is **bigger than the INT limit** (2,147,483,647). Postgres also has no `INT(10)` display width. Use `VARCHAR`.

What the `CHECK` rule does with a bad value:
```sql
-- no-run
INSERT INTO customer VALUES (6, 'Old', 'Man', 'India', 120, '0');
-- real output:
-- ERROR:  new row for relation "customer" violates check constraint "customer_age_check"
-- DETAIL:  Failing row contains (6, Old, Man, India, 120, 0).
```

#### Inserting a lot of data
For many rows, do not run thousands of single `INSERT`s. Use a **multi-row INSERT** (as above) or **bulk load** from a file – in Postgres that is `COPY` / psql's `\copy` (my addition):
```sql
-- no-run
-- psql: load a CSV file into the table
\copy customer FROM 'customers.csv' WITH (FORMAT csv, HEADER true)
```

### Create a table from an existing table
`CREATE TABLE ... AS SELECT` (often called **CTAS**) makes a new table **from the result of a query** – both the columns and the rows.
```sql
-- no-run
CREATE TABLE new_table AS
SELECT column_1, column_2 FROM existing_table;
```
```sql
DROP TABLE IF EXISTS customer_short CASCADE;
DROP TABLE IF EXISTS customer CASCADE;
CREATE TABLE customer (customer_id INT PRIMARY KEY, first_name VARCHAR(50), country VARCHAR(50));
INSERT INTO customer VALUES (1,'Asha','India'), (2,'Ravi','Nepal'), (3,'Neha','Singapore');

CREATE TABLE customer_short AS
SELECT customer_id, first_name FROM customer;   -- only two columns copied

SELECT * FROM customer_short;
-- result:
--  customer_id | first_name
-- -------------+------------
--            1 | Asha
--            2 | Ravi
--            3 | Neha
```
Use `SELECT *` to copy **all** columns. (Keys and other rules are **not** copied – see "Cloning a table" below.)

### Tips for CREATE TABLE
1. **Add rules at creation time:** `NOT NULL`, `UNIQUE`, `DEFAULT`, `CHECK`, `PRIMARY KEY`.
2. **Use `IF NOT EXISTS`** so a script does not fail when the table is already there.
3. **Look at the structure** after creating it. MySQL: `DESC table_name;`. Postgres has no `DESC` (I got `ERROR: syntax error at or near "DESC"`) – use `\d table_name` in psql, or query `information_schema.columns`.

```sql
DROP TABLE IF EXISTS course CASCADE;

CREATE TABLE IF NOT EXISTS course (
    course_id  INT PRIMARY KEY,
    title      VARCHAR(80) NOT NULL UNIQUE,
    credits    SMALLINT    NOT NULL DEFAULT 3 CHECK (credits > 0)
);
CREATE TABLE IF NOT EXISTS course (course_id INT);   -- second time: only a NOTICE, no error

-- Postgres version of "DESC course"
SELECT column_name, data_type, is_nullable, column_default
FROM information_schema.columns
WHERE table_name = 'course'
ORDER BY ordinal_position;
-- result:
--  column_name |     data_type     | is_nullable | column_default
-- -------------+-------------------+-------------+----------------
--  course_id   | integer           | NO          |
--  title       | character varying | NO          |
--  credits     | smallint          | NO          | 3
```
```sql
-- no-run
-- MySQL
DESC course;
-- PostgreSQL (psql)
\d course
```

**In short:** `CREATE TABLE name (column type rules, ...)`; add constraints early; `CREATE TABLE ... AS SELECT` copies data but not rules.

## ===== SQL DROP TABLE =====
`DROP TABLE` **deletes a table completely**: its rows, its structure, and things that belong to it – **indexes, constraints, triggers, permissions**. You can only get it back from a **backup** (or a database recovery feature).

### Syntax
```sql
-- no-run
DROP TABLE table_name;
```

### Step 1: create a table to play with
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

### How DROP TABLE works
- **Everything goes:** data, indexes, triggers, constraints and permissions of that table.
- **No undo** in most systems. (Postgres exception, my addition: DDL is transactional, so `BEGIN; DROP TABLE t; ROLLBACK;` brings it back – but once committed, it is gone.)

#### DROP TABLE IF EXISTS
Drops only if the table is there; otherwise just a notice, **no error**. Great for scripts (every example in these notes starts with it).
```sql
DROP TABLE IF EXISTS category;   -- table does not exist: NOTICE, script continues
SELECT 'still running' AS status;
-- result:
--     status
-- ---------------
--  still running
```

#### Tables other objects depend on (my addition)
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

#### Partitioned tables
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

#### Temporary tables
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

#### Checking that a table was dropped
| System | Command |
|---|---|
| MySQL | `SHOW TABLES;` – the name is not in the list; `DESC t;` now gives an error |
| any (standard) | `SELECT * FROM information_schema.tables WHERE table_name = 't';` → no rows |
| Postgres | `\dt` in psql, or `SELECT to_regclass('t');` → NULL |

**In short:** `DROP TABLE` removes data + structure + everything attached; use `IF EXISTS` in scripts and `CASCADE` only when you mean it.

## ===== SQL ALTER TABLE: RENAME =====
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

### Syntax (four common forms)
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

### Examples on a `pupil` table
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

### More things ALTER can do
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

### Dialect differences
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

## ===== SQL TRUNCATE TABLE =====
`TRUNCATE TABLE` **removes all rows** but **keeps the table** (columns, constraints, indexes stay). It is meant for emptying big tables fast.

- **Faster than `DELETE`**, because it does not delete and log rows one by one – it just throws away the data pages.
- **Rollback:** in many databases (MySQL, Oracle) it **cannot be rolled back** – it commits by itself. **In PostgreSQL (and SQL Server) it can be rolled back inside a transaction** (my addition, shown below).

### Syntax
```sql
-- no-run
TRUNCATE TABLE table_name;
```

### Example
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

### PostgreSQL extras (my addition)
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

### DELETE vs TRUNCATE vs DROP (my addition)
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

## ===== SQL Cloning or Copying a Table =====
**Cloning** makes a copy of a table – for a **backup**, or to **test/analyse** without touching the real data.

Quick copy with CTAS:
```sql
DROP TABLE IF EXISTS employee_copy CASCADE;
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (emp_id INT PRIMARY KEY, name TEXT);
INSERT INTO employee VALUES (1,'Asha'), (2,'Ravi');

CREATE TABLE employee_copy AS SELECT * FROM employee;
SELECT * FROM employee_copy;
-- result:
--  emp_id | name
-- --------+------
--       1 | Asha
--       2 | Ravi
```

### Three ways to clone
| Method | Copies structure | Copies rows | Keeps keys / unique / auto-increment |
|---|---|---|---|
| **Simple cloning** (`CREATE TABLE ... AS SELECT`) | columns + types only | yes | **no** |
| **Shallow cloning** (`LIKE`) | yes, with rules | **no** | yes (mostly) |
| **Deep cloning** (`LIKE` + `INSERT ... SELECT`) | yes, with rules | yes | yes (mostly) |

The original MySQL forms:
```sql
-- no-run
-- MySQL
CREATE TABLE student_copy AS SELECT * FROM student;      -- simple
CREATE TABLE student_shallow LIKE student;               -- shallow
CREATE TABLE student_deep LIKE student;                  -- deep, step 1
INSERT INTO student_deep SELECT * FROM student;          -- deep, step 2
```
In Postgres `LIKE` goes **inside brackets** and you choose what to copy: `CREATE TABLE b (LIKE a INCLUDING ALL);` (my addition).

### Step 1: the original table
Every example below uses this `student` table: auto-number id (identity), unique roll number.

### Simple cloning
```sql
DROP TABLE IF EXISTS student_copy CASCADE;
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (
    student_id INT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name       TEXT,
    roll_no    VARCHAR(10) UNIQUE
);
INSERT INTO student (name, roll_no) VALUES ('Asha','S100'), ('Ravi','S200'), ('Neha','S300');

CREATE TABLE student_copy AS SELECT * FROM student;

-- the drawback: no primary key, no unique, no auto-number in the copy
INSERT INTO student_copy VALUES (0, 'Karan', 'S400'), (0, 'Jaya', 'S100');   -- id 0 twice, roll S100 twice - accepted!
INSERT INTO student_copy (name, roll_no) VALUES ('Imran', 'S500');          -- no auto number -> NULL id

SELECT * FROM student_copy;
-- result:
--  student_id | name  | roll_no
-- ------------+-------+---------
--           1 | Asha  | S100
--           2 | Ravi  | S200
--           3 | Neha  | S300
--           0 | Karan | S400
--           0 | Jaya  | S100
--             | Imran | S500
```
**Drawback:** keys, unique rules and auto-increment are **lost**, so bad data gets in. You must add them back by hand (`ALTER TABLE ... ADD PRIMARY KEY ...`).

### Shallow cloning
Same structure **with** the rules, but **no rows**.
```sql
DROP TABLE IF EXISTS student_shallow CASCADE;
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (
    student_id INT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name       TEXT,
    roll_no    VARCHAR(10) UNIQUE
);
INSERT INTO student (name, roll_no) VALUES ('Asha','S100'), ('Ravi','S200'), ('Neha','S300');

CREATE TABLE student_shallow (LIKE student INCLUDING ALL);

SELECT count(*) AS rows_in_clone FROM student_shallow;
-- result: 0

-- auto-number works in the clone (it has its own counter starting at 1)
INSERT INTO student_shallow (name, roll_no) VALUES ('Karan','S400'), ('Jaya','S500'), ('Imran','S600');
SELECT * FROM student_shallow;
-- result:
--  student_id | name  | roll_no
-- ------------+-------+---------
--           1 | Karan | S400
--           2 | Jaya  | S500
--           3 | Imran | S600
```
**Limits:** indexes, keys and auto-increment come along, but **triggers, foreign keys, permissions and some metadata do not**. So the clone does not behave 100% like the original. (Postgres `LIKE` also never copies foreign keys or triggers.)

### Deep cloning
Structure **and** rows: first `LIKE`, then `INSERT ... SELECT`.
```sql
DROP TABLE IF EXISTS student_deep CASCADE;
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (
    student_id INT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name       TEXT,
    roll_no    VARCHAR(10) UNIQUE
);
INSERT INTO student (name, roll_no) VALUES ('Asha','S100'), ('Ravi','S200'), ('Neha','S300');

CREATE TABLE student_deep (LIKE student INCLUDING ALL);   -- step 1: structure
INSERT INTO student_deep SELECT * FROM student;            -- step 2: rows

-- Postgres trap (my addition): the clone's counter is still at 1, but ids 1..3 are taken.
-- Move the counter past the copied rows before inserting new ones:
SELECT setval(pg_get_serial_sequence('student_deep', 'student_id'),
              (SELECT max(student_id) FROM student_deep));
-- result: setval = 3

INSERT INTO student_deep (name, roll_no) VALUES ('Karan','S400'), ('Jaya','S500');
SELECT * FROM student_deep ORDER BY student_id;
-- result:
--  student_id | name  | roll_no
-- ------------+-------+---------
--           1 | Asha  | S100
--           2 | Ravi  | S200
--           3 | Neha  | S300
--           4 | Karan | S400
--           5 | Jaya  | S500
```
Without the `setval` line, the first new insert fails:
```sql
-- no-run
-- real output:
-- ERROR:  duplicate key value violates unique constraint "student_deep_pkey"
-- DETAIL:  Key (student_id)=(1) already exists.
```
(MySQL does not have this trap: its `AUTO_INCREMENT` jumps past the highest id automatically.)

**In short:** simple = data without rules, shallow = rules without data, deep = both.

## ===== SQL Temporary Tables =====
A **temporary table** holds data **only for a while** – usually your current **session** (connection). It is great for **in-between results** of a long calculation, and it never changes your permanent tables.
- It lives in a special temporary area (SQL Server: the **TempDB** database; Postgres: a per-session schema called `pg_temp_N`).
- It is **dropped automatically** when the session ends.

### SQL Server style
```sql
-- no-run
-- SQL Server: "#" in front of the name = local temp table
CREATE TABLE #emp_details (id INT, name VARCHAR(25));
INSERT INTO #emp_details VALUES (1, 'Asha'), (2, 'Ravi');
SELECT * FROM #emp_details;
```

### PostgreSQL: `CREATE TEMP TABLE`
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

### Types of temporary tables

#### 1. Local temporary table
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

#### 2. Global temporary table
- SQL Server: two `##` (`##temp_table`).
- Can be **shared by many sessions**.
```sql
-- no-run
-- SQL Server
CREATE TABLE ##staff_shared (emp_id INT, emp_name VARCHAR(50));
```
**Postgres has no global temporary tables** (my addition). Writing `GLOBAL TEMP` is accepted with `WARNING:  GLOBAL is deprecated in temporary table creation`, and the table behaves exactly like a local one. If many sessions must share short-lived data, use a normal (or `UNLOGGED`) table and clean it up yourself.

### Local vs global
| | Local (`#`) | Global (`##`) |
|---|---|---|
| Who can see it | only the session that created it | all sessions |
| When it is dropped | when that session ends | when the creating session ends **and** no other session is still using it |
| Used for | data for one session only | temporary data shared by several users/sessions |
| Pick it when | one user/session needs the data | many users/sessions need the same data |

### Postgres extras (my addition)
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

## ===== SQL ALTER TABLE: ADD, DROP, MODIFY =====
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

### Syntax keywords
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

### ADD – new column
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

### ALTER COLUMN / MODIFY – change a column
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

### DROP – remove a column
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

### RENAME COLUMN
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

### RENAME TO – rename the table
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

## ===== SQL Auto Increment =====
**Auto increment** makes the database **generate a new unique number by itself** for each new row – usually for the **primary key** – so you do not type ids by hand. Every major system supports it, each with its own syntax: SQL Server, MySQL, PostgreSQL, MS Access, Oracle.

### SQL Server: `IDENTITY(start, step)`
- `starting_value` – first number (e.g. 101)
- `increment_value` – how much to add each time (e.g. 1)
```sql
-- no-run
-- SQL Server
CREATE TABLE students (
    student_id INT IDENTITY(101, 1) PRIMARY KEY,
    first_name VARCHAR(50),
    last_name  VARCHAR(50)
);
INSERT INTO students (first_name, last_name) VALUES ('Asha', 'Rao');
INSERT INTO students (first_name, last_name) VALUES ('Ravi', 'Kumar');
INSERT INTO students (first_name, last_name) VALUES ('Neha', 'Shah');
-- ids become 101, 102, 103
```

### MySQL: `AUTO_INCREMENT`
Starts at 1, adds 1 for each row by default.
```sql
-- no-run
-- MySQL
CREATE TABLE students (
    student_id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name  VARCHAR(50)
);
INSERT INTO students (first_name, last_name) VALUES ('Asha', 'Rao');

-- change the next starting value
ALTER TABLE students AUTO_INCREMENT = 500;

-- change the step (a server/session setting, affects all tables)
SET @@auto_increment_increment = 10;
```

### PostgreSQL: `SERIAL` (old way) and `IDENTITY` (modern way)
`SERIAL` is shorthand: an integer column + a hidden sequence + a default of `nextval(...)`.
```sql
DROP TABLE IF EXISTS students CASCADE;

CREATE TABLE students (
    student_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50),
    last_name  VARCHAR(50)
);
INSERT INTO students (first_name, last_name) VALUES ('Asha', 'Rao');
INSERT INTO students (first_name, last_name) VALUES ('Ravi', 'Kumar');
INSERT INTO students (first_name, last_name) VALUES ('Neha', 'Shah');

SELECT * FROM students;
-- result:
--  student_id | first_name | last_name
-- ------------+------------+-----------
--           1 | Asha       | Rao
--           2 | Ravi       | Kumar
--           3 | Neha       | Shah
```

The **SQL-standard identity column** (Postgres 10+, my addition) – recommended for new tables. It is the Postgres twin of SQL Server's `IDENTITY(101,1)`:
```sql
DROP TABLE IF EXISTS students CASCADE;

CREATE TABLE students (
    student_id INT GENERATED ALWAYS AS IDENTITY (START WITH 101 INCREMENT BY 1) PRIMARY KEY,
    first_name VARCHAR(50),
    last_name  VARCHAR(50)
);
INSERT INTO students (first_name, last_name) VALUES ('Asha','Rao'), ('Ravi','Kumar'), ('Neha','Shah');

-- change the next value (like MySQL's AUTO_INCREMENT = 500)
ALTER TABLE students ALTER COLUMN student_id RESTART WITH 500;
-- change the step (only for this column, unlike MySQL's global setting)
ALTER TABLE students ALTER COLUMN student_id SET INCREMENT BY 10;

INSERT INTO students (first_name, last_name) VALUES ('Karan','Das'), ('Jaya','Iyer');

SELECT student_id, first_name FROM students ORDER BY student_id;
-- result:
--  student_id | first_name
-- ------------+------------
--         101 | Asha
--         102 | Ravi
--         103 | Neha
--         500 | Karan
--         510 | Jaya
```
`GENERATED ALWAYS` blocks hand-typed ids (that protects the counter); `GENERATED BY DEFAULT` allows them.
```sql
-- no-run
INSERT INTO learner VALUES (5, 'Asha');     -- learner_id is GENERATED ALWAYS
-- real output:
-- ERROR:  cannot insert a non-DEFAULT value into column "learner_id"
-- DETAIL:  Column "learner_id" is an identity column defined as GENERATED ALWAYS.
-- HINT:  Use OVERRIDING SYSTEM VALUE to override.
```

### MS Access: `AUTOINCREMENT`
Starts at 1, step 1 by default; `AUTOINCREMENT(start, step)` changes both.
```sql
-- no-run
-- MS Access
CREATE TABLE students (
    student_id AUTOINCREMENT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name  VARCHAR(50)
);
-- custom start and step:
--   student_id AUTOINCREMENT(101, 1) PRIMARY KEY
```

### Oracle: a SEQUENCE + `NEXTVAL`
Older Oracle has no auto-increment column, so you make a **sequence** and ask it for the next number in each insert. (Oracle 12c+ also has `GENERATED AS IDENTITY` – my addition.)
```sql
-- no-run
-- Oracle
CREATE SEQUENCE seq_students
    MINVALUE 1
    START WITH 101
    INCREMENT BY 1
    CACHE 20;

INSERT INTO students (student_id, first_name, last_name)
VALUES (seq_students.NEXTVAL, 'Asha', 'Rao');
```
Postgres can do the same thing with `nextval('name')`:
```sql
DROP TABLE IF EXISTS students CASCADE;
DROP SEQUENCE IF EXISTS seq_students;

CREATE SEQUENCE seq_students MINVALUE 1 START WITH 101 INCREMENT BY 1 CACHE 20;
CREATE TABLE students (student_id INT PRIMARY KEY, first_name VARCHAR(50), last_name VARCHAR(50));

INSERT INTO students VALUES (nextval('seq_students'), 'Asha', 'Rao');
INSERT INTO students VALUES (nextval('seq_students'), 'Ravi', 'Kumar');

SELECT * FROM students;
-- result:
--  student_id | first_name | last_name
-- ------------+------------+-----------
--         101 | Asha       | Rao
--         102 | Ravi       | Kumar
```

### Same thing in each system
| System | Auto-number column | Start at 101, step 1 |
|---|---|---|
| SQL Server | `INT IDENTITY` | `IDENTITY(101,1)` |
| MySQL | `INT AUTO_INCREMENT` | `ALTER TABLE t AUTO_INCREMENT = 101` |
| PostgreSQL | `SERIAL` or `INT GENERATED ALWAYS AS IDENTITY` | `... AS IDENTITY (START WITH 101)` |
| MS Access | `AUTOINCREMENT` | `AUTOINCREMENT(101,1)` |
| Oracle | `SEQUENCE` + `.NEXTVAL` (or identity in 12c+) | `CREATE SEQUENCE s START WITH 101` |

**In short:** let the database number your rows; in Postgres prefer `GENERATED ... AS IDENTITY`.

## ===== SQL Sequences =====
A **sequence** is a separate database object that **hands out unique numbers** one after another – perfect for ids and primary keys.
- You decide **start, step, minimum, maximum**.
- **A number is never given out twice, even after a ROLLBACK** – the used number is simply lost, so gaps can appear.

### How it works
A sequence remembers its **last value**. Each call of "next value" adds the **increment** and returns the result. When it hits its limit it either **stops with an error** or, with `CYCLE`, **starts again**.

### Syntax
```sql
-- no-run
-- Oracle style (as usually taught)
CREATE SEQUENCE sequence_name
    START WITH  initial_value
    INCREMENT BY increment_value     -- may be negative
    MINVALUE    min_value
    MAXVALUE    max_value
    CYCLE | NOCYCLE;
```
| Part | Meaning |
|---|---|
| `START WITH` | first number given out |
| `INCREMENT BY` | step; negative = counts down |
| `MINVALUE` / `MAXVALUE` | lowest / highest allowed number |
| `CYCLE` / `NOCYCLE` | restart after the limit, or stop with an error |

Postgres uses the same words, except it writes **`NO CYCLE`** (with a space). I tried `NOCYCLE` in Postgres and got `ERROR: syntax error at or near "NOCYCLE"`.

| Use next value | Oracle | SQL Server | PostgreSQL |
|---|---|---|---|
| next number | `seq.NEXTVAL` | `NEXT VALUE FOR seq` | `nextval('seq')` |
| last number in my session | `seq.CURRVAL` | – | `currval('seq')` |

### Example 1: ascending sequence with CYCLE
The classic version is 1 to 100 with `MINVALUE 0`. To **see** the cycle, I use a small maximum of 4:
```sql
DROP SEQUENCE IF EXISTS sequence_1;

CREATE SEQUENCE sequence_1
    START WITH 1
    INCREMENT BY 1
    MINVALUE 0
    MAXVALUE 4
    CYCLE;

SELECT string_agg(nextval('sequence_1')::text, ', ') AS numbers
FROM generate_series(1, 7);
-- result:
--        numbers
-- ---------------------
--  1, 2, 3, 4, 0, 1, 2
```
Notice: after the max (4) an ascending sequence restarts at **MINVALUE** (here 0), **not** at the START value (1). With `MINVALUE 0`, a "1 to 100" sequence actually cycles back to 0. Set `MINVALUE 1` if you want it to restart at 1. (my addition)

### Example 2: descending sequence
Start high and step by −1. Here 4 down to 1 so the cycle is visible:
```sql
DROP SEQUENCE IF EXISTS sequence_2;

CREATE SEQUENCE sequence_2
    START WITH 4
    INCREMENT BY -1
    MINVALUE 1
    MAXVALUE 4
    CYCLE;

SELECT string_agg(nextval('sequence_2')::text, ', ') AS numbers
FROM generate_series(1, 6);
-- result:
--       numbers
-- ------------------
--  4, 3, 2, 1, 4, 3
```
A descending sequence restarts at **MAXVALUE** after reaching the minimum.

`NO CYCLE` stops instead (my addition):
```sql
-- no-run
CREATE SEQUENCE token_seq START WITH 1 MAXVALUE 2 NO CYCLE;
SELECT nextval('token_seq');   -- 1
SELECT nextval('token_seq');   -- 2
SELECT nextval('token_seq');
-- real output:
-- ERROR:  nextval: reached maximum value of sequence "token_seq" (2)
```

### Using a sequence when inserting
One sequence can feed ids to **several tables**, so numbers stay unique across all of them.
```sql
DROP TABLE IF EXISTS students CASCADE;
DROP TABLE IF EXISTS teachers CASCADE;
DROP SEQUENCE IF EXISTS person_id_seq;

CREATE SEQUENCE person_id_seq START WITH 1 INCREMENT BY 1;

CREATE TABLE students (id INT PRIMARY KEY, name CHAR(20));
CREATE TABLE teachers (id INT PRIMARY KEY, name CHAR(20));

INSERT INTO students VALUES (nextval('person_id_seq'), 'Asha');
INSERT INTO students VALUES (nextval('person_id_seq'), 'Ravi');
INSERT INTO teachers VALUES (nextval('person_id_seq'), 'Mrs. Kapoor');   -- same sequence
INSERT INTO students VALUES (nextval('person_id_seq'), 'Neha');

SELECT 'student' AS kind, id, trim(name) AS name FROM students
UNION ALL
SELECT 'teacher', id, trim(name) FROM teachers
ORDER BY id;
-- result:
--   kind   | id |    name
-- ---------+----+-------------
--  student |  1 | Asha
--  student |  2 | Ravi
--  teacher |  3 | Mrs. Kapoor
--  student |  4 | Neha

-- currval = the last number THIS session got (my addition)
SELECT currval('person_id_seq') AS last_given;
-- result: 4
```
A neater way is to make the sequence the column **default**, so inserts do not mention it:
`id INT DEFAULT nextval('person_id_seq') PRIMARY KEY` (my addition; used in the mini project below).

### Numbers are not reused after ROLLBACK
```sql
DROP TABLE IF EXISTS ticket CASCADE;
DROP SEQUENCE IF EXISTS ticket_seq;
CREATE SEQUENCE ticket_seq;
CREATE TABLE ticket (ticket_no INT DEFAULT nextval('ticket_seq') PRIMARY KEY, holder TEXT);

INSERT INTO ticket (holder) VALUES ('Asha');          -- gets 1
BEGIN;
  INSERT INTO ticket (holder) VALUES ('Ravi');        -- gets 2 ...
ROLLBACK;                                             -- ... row undone, number 2 is NOT given back
INSERT INTO ticket (holder) VALUES ('Neha');          -- gets 3

SELECT * FROM ticket ORDER BY ticket_no;
-- result:
--  ticket_no | holder
-- -----------+--------
--          1 | Asha
--          3 | Neha
```
So **never** expect ids with no gaps (e.g. for invoice numbers that must be continuous, use a different design).

### Cache in sequences
- `CACHE n` keeps the next **n numbers ready in memory**, so the database does not write to disk for every `nextval` → **faster**.
- Example: with `CACHE 15`, 15 numbers are reserved at once. If the server restarts (or, in Postgres, the session ends) before they are used, those numbers are **skipped → gaps**.
- `NOCACHE` (Oracle) / `CACHE 1` (Postgres default) means fewer gaps but slower.
```sql
DROP SEQUENCE IF EXISTS sequence_3;
CREATE SEQUENCE sequence_3 START WITH 1 INCREMENT BY 1 CACHE 15;

SELECT sequencename, start_value, increment_by, cache_size
FROM pg_sequences WHERE sequencename = 'sequence_3';
-- result:
--  sequencename | start_value | increment_by | cache_size
-- --------------+-------------+--------------+------------
--  sequence_3   |           1 |            1 |         15
```
In Postgres the cache is **per session**: two sessions using a `CACHE 15` sequence might get 1, 2, 3... and 16, 17, 18... – unique, but not in order of time (my addition).

### Features of sequences
- **Order:** can count up or down.
- **Reusable:** one sequence can serve many tables.
- **Independent:** not tied to any single table.
- **Efficient:** no need to work out the next id by hand (no `SELECT max(id)+1`, which breaks when two users insert at once).

**In short:** a sequence is a stand-alone number generator: `START`, `INCREMENT`, `MIN/MAX`, `CYCLE`, `CACHE`; numbers are never reused, so gaps are normal.

## ===== Mini project: Student Management System =====
My own small project that uses the ideas of this section: `CREATE TABLE` with constraints, **identity** auto-numbers, a **sequence** used as a column default, `ALTER TABLE` (add / rename column), **cloning** a table for backup, and a **temporary table**. Then some analysis queries.

### Schema
```
 department                     course
 ┌──────────────┐               ┌──────────────────┐
 │ dept_id  PK  │◄──────┬───────│ dept_id  FK      │
 │ dept_name UQ │       │       │ course_code  PK  │
 └──────────────┘       │       │ title, credits   │
                        │       └────────┬─────────┘
 student                │                │
 ┌──────────────────┐   │       enrollment│
 │ student_id PK    │   │       ┌─────────▼────────┐
 │  (identity 1001+)│   │       │ student_id  PK,FK│
 │ roll_no UQ       │   │       │ course_code PK,FK│
 │  (STU + sequence)│   │       │ marks 0..100     │
 │ full_name        │   │       └─────────▲────────┘
 │ dept_id FK ──────┼───┘                 │
 │ join_year, city  │─────────────────────┘
 └──────────────────┘
```

The whole project is **one runnable block** (so it works on its own): setup first, then queries Q1–Q10 with their real results.

```sql
-- ============ SETUP ============
DROP TABLE IF EXISTS enrollment, course, student, department, student_backup CASCADE;
DROP TABLE IF EXISTS needs_help;
DROP SEQUENCE IF EXISTS roll_no_seq;

CREATE TABLE department (
    dept_id   INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL UNIQUE
);

-- a sequence that builds roll numbers STU001, STU002, ...
CREATE SEQUENCE roll_no_seq START WITH 1 INCREMENT BY 1;

CREATE TABLE student (
    student_id  INT GENERATED ALWAYS AS IDENTITY (START WITH 1001) PRIMARY KEY,
    roll_no     VARCHAR(10) NOT NULL UNIQUE
                DEFAULT 'STU' || lpad(nextval('roll_no_seq')::text, 3, '0'),
    full_name   VARCHAR(60) NOT NULL,
    dept_id     INT REFERENCES department(dept_id),
    join_year   SMALLINT CHECK (join_year BETWEEN 2000 AND 2100),
    city        VARCHAR(40)
);

CREATE TABLE course (
    course_code VARCHAR(10) PRIMARY KEY,
    title       VARCHAR(80) NOT NULL,
    credits     SMALLINT NOT NULL CHECK (credits > 0),
    dept_id     INT REFERENCES department(dept_id)
);

CREATE TABLE enrollment (
    student_id  INT REFERENCES student(student_id) ON DELETE CASCADE,
    course_code VARCHAR(10) REFERENCES course(course_code),
    marks       NUMERIC(5,2) CHECK (marks BETWEEN 0 AND 100),
    PRIMARY KEY (student_id, course_code)
);

INSERT INTO department (dept_name) VALUES ('Computer Science'), ('Electronics'), ('Mechanical');

INSERT INTO student (full_name, dept_id, join_year, city) VALUES
 ('Asha Rao',     1, 2024, 'Pune'),
 ('Ravi Kumar',   1, 2023, 'Delhi'),
 ('Neha Shah',    2, 2024, 'Mumbai'),
 ('Karan Das',    3, 2022, 'Pune'),
 ('Jaya Iyer',    2, 2023, 'Chennai'),
 ('Imran Khan',   1, 2024, 'Delhi'),
 ('Meera Joshi',  3, 2024, 'Nagpur');

INSERT INTO course VALUES
 ('CS101', 'Intro to Databases', 4, 1),
 ('CS102', 'Data Structures',    4, 1),
 ('EC101', 'Digital Circuits',   3, 2),
 ('ME101', 'Thermodynamics',     3, 3);

INSERT INTO enrollment VALUES
 (1001,'CS101',88), (1001,'CS102',92),
 (1002,'CS101',67), (1002,'CS102',34),
 (1003,'EC101',75), (1003,'CS101',58),
 (1004,'ME101',81),
 (1005,'EC101',29),
 (1006,'CS101',95), (1006,'CS102',71);
-- Meera (1007) has not enrolled in anything yet

-- the ids and roll numbers were generated for us:
SELECT student_id, roll_no, full_name FROM student ORDER BY student_id;
--  student_id | roll_no |  full_name
-- ------------+---------+-------------
--        1001 | STU001  | Asha Rao
--        1002 | STU002  | Ravi Kumar
--        1003 | STU003  | Neha Shah
--        1004 | STU004  | Karan Das
--        1005 | STU005  | Jaya Iyer
--        1006 | STU006  | Imran Khan
--        1007 | STU007  | Meera Joshi

-- ============ Q1. Students with their department ============
SELECT s.roll_no, s.full_name, d.dept_name
FROM student s JOIN department d ON d.dept_id = s.dept_id
ORDER BY d.dept_name, s.full_name;
--  roll_no |  full_name  |    dept_name
-- ---------+-------------+------------------
--  STU001  | Asha Rao    | Computer Science
--  STU006  | Imran Khan  | Computer Science
--  STU002  | Ravi Kumar  | Computer Science
--  STU005  | Jaya Iyer   | Electronics
--  STU003  | Neha Shah   | Electronics
--  STU004  | Karan Das   | Mechanical
--  STU007  | Meera Joshi | Mechanical

-- ============ Q2. How many students in each department ============
SELECT d.dept_name, COUNT(s.student_id) AS students
FROM department d LEFT JOIN student s ON s.dept_id = d.dept_id
GROUP BY d.dept_name
ORDER BY students DESC, d.dept_name;
--     dept_name     | students
-- ------------------+----------
--  Computer Science |        3
--  Electronics      |        2
--  Mechanical       |        2

-- ============ Q3. Course report: enrolled, average, best ============
SELECT c.course_code, c.title, COUNT(e.student_id) AS enrolled,
       ROUND(AVG(e.marks), 2) AS avg_marks, MAX(e.marks) AS best
FROM course c LEFT JOIN enrollment e ON e.course_code = c.course_code
GROUP BY c.course_code, c.title
ORDER BY c.course_code;
--  course_code |       title        | enrolled | avg_marks | best
-- -------------+--------------------+----------+-----------+-------
--  CS101       | Intro to Databases |        4 |     77.00 | 95.00
--  CS102       | Data Structures    |        3 |     65.67 | 92.00
--  EC101       | Digital Circuits   |        2 |     52.00 | 75.00
--  ME101       | Thermodynamics     |        1 |     81.00 | 81.00

-- ============ Q4. Topper of each course (Postgres DISTINCT ON) ============
SELECT DISTINCT ON (e.course_code) e.course_code, s.full_name AS topper, e.marks
FROM enrollment e JOIN student s ON s.student_id = e.student_id
ORDER BY e.course_code, e.marks DESC;
--  course_code |   topper   | marks
-- -------------+------------+-------
--  CS101       | Imran Khan | 95.00
--  CS102       | Asha Rao   | 92.00
--  EC101       | Neha Shah  | 75.00
--  ME101       | Karan Das  | 81.00

-- ============ Q5. Students not enrolled in any course ============
SELECT s.roll_no, s.full_name
FROM student s
WHERE NOT EXISTS (SELECT 1 FROM enrollment e WHERE e.student_id = s.student_id);
--  roll_no |  full_name
-- ---------+-------------
--  STU007  | Meera Joshi

-- ============ Q6. Grade for every enrollment ============
SELECT s.full_name, e.course_code, e.marks,
       CASE WHEN e.marks >= 85 THEN 'A'
            WHEN e.marks >= 70 THEN 'B'
            WHEN e.marks >= 50 THEN 'C'
            WHEN e.marks >= 35 THEN 'D'
            ELSE 'F' END AS grade
FROM enrollment e JOIN student s ON s.student_id = e.student_id
ORDER BY e.course_code, e.marks DESC;
--  full_name  | course_code | marks | grade
-- ------------+-------------+-------+-------
--  Imran Khan | CS101       | 95.00 | A
--  Asha Rao   | CS101       | 88.00 | A
--  Ravi Kumar | CS101       | 67.00 | C
--  Neha Shah  | CS101       | 58.00 | C
--  Asha Rao   | CS102       | 92.00 | A
--  Imran Khan | CS102       | 71.00 | B
--  Ravi Kumar | CS102       | 34.00 | F
--  Neha Shah  | EC101       | 75.00 | B
--  Jaya Iyer  | EC101       | 29.00 | F
--  Karan Das  | ME101       | 81.00 | B

-- ============ Q7. Credit-weighted average per student ============
SELECT s.full_name,
       SUM(c.credits) AS credits_taken,
       ROUND(SUM(e.marks * c.credits) / SUM(c.credits), 2) AS weighted_avg
FROM enrollment e
JOIN student s ON s.student_id = e.student_id
JOIN course  c ON c.course_code = e.course_code
GROUP BY s.full_name
ORDER BY weighted_avg DESC;
--  full_name  | credits_taken | weighted_avg
-- ------------+---------------+--------------
--  Asha Rao   |             8 |        90.00
--  Imran Khan |             8 |        83.00
--  Karan Das  |             3 |        81.00
--  Neha Shah  |             7 |        65.29
--  Ravi Kumar |             8 |        50.50
--  Jaya Iyer  |             3 |        29.00

-- ============ Q8. Temporary table: who needs extra classes (marks < 35) ============
CREATE TEMP TABLE needs_help AS
SELECT s.full_name, e.course_code, e.marks
FROM enrollment e JOIN student s ON s.student_id = e.student_id
WHERE e.marks < 35;

SELECT * FROM needs_help ORDER BY marks;
--  full_name  | course_code | marks
-- ------------+-------------+-------
--  Jaya Iyer  | EC101       | 29.00
--  Ravi Kumar | CS102       | 34.00

-- ============ Q9. Backup clone, then ALTER the live table ============
CREATE TABLE student_backup AS SELECT * FROM student;        -- simple clone (data only)

ALTER TABLE student ADD COLUMN email VARCHAR(100);
UPDATE student SET email = lower(split_part(full_name, ' ', 1)) || '@college.edu';
ALTER TABLE student RENAME COLUMN city TO home_city;

SELECT roll_no, email, home_city FROM student WHERE dept_id = 1 ORDER BY roll_no;
--  roll_no |       email       | home_city
-- ---------+-------------------+-----------
--  STU001  | asha@college.edu  | Pune
--  STU002  | ravi@college.edu  | Delhi
--  STU006  | imran@college.edu | Delhi

-- the backup still has the old shape: 7 rows, no email column
SELECT (SELECT COUNT(*) FROM student_backup) AS backup_rows,
       (SELECT COUNT(*) FROM information_schema.columns
        WHERE table_name = 'student_backup' AND column_name = 'email') AS backup_has_email;
--  backup_rows | backup_has_email
-- -------------+------------------
--            7 |                0

-- ============ Q10. A new admission: id and roll number are automatic ============
INSERT INTO student (full_name, dept_id, join_year, home_city) VALUES ('Sara Ali', 2, 2025, 'Indore');
SELECT student_id, roll_no, full_name FROM student WHERE full_name = 'Sara Ali';
--  student_id | roll_no | full_name
-- ------------+---------+-----------
--        1008 | STU008  | Sara Ali
```

Ideas to extend it yourself: add an `attendance` table **partitioned by month**, a `TRUNCATE ... RESTART IDENTITY` script to reset test data, and a view for the course report.

### One line to remember
`CREATE TABLE` builds the box with rules, `ALTER TABLE` reshapes it, `TRUNCATE` empties it, `DROP TABLE` throws it away; clone with `AS SELECT` (data only) or `LIKE` (rules), use temp tables for scratch work, and let **identity columns / sequences** number your rows – gaps are normal.

## Practice questions

1. You copied `orders` with `CREATE TABLE orders_copy AS SELECT * FROM orders;`. Why can someone now insert two rows with the same `order_id` into the copy, and how do you fix it?
<details><summary>Answer</summary>

`CREATE TABLE ... AS SELECT` copies only column names, types and rows – **not** the primary key, unique constraints or auto-number. Fix it with `ALTER TABLE orders_copy ADD PRIMARY KEY (order_id);`, or clone with `CREATE TABLE orders_copy (LIKE orders INCLUDING ALL);` followed by `INSERT INTO orders_copy SELECT * FROM orders;` and a `setval(...)` for the identity counter.
</details>

2. A sequence is `START WITH 5 INCREMENT BY 5 MINVALUE 0 MAXVALUE 15 CYCLE`. What do the first six `nextval` calls return?
<details><summary>Answer</summary>

`5, 10, 15, 0, 5, 10`. After the maximum (15), an ascending cycling sequence restarts at MINVALUE (0), not at the start value.
</details>

3. Write the PostgreSQL commands to: change `marks` from `INT` to `NUMERIC(5,2)`, rename table `pupil` to `pupil_details`, and remove column `remarks`.
<details><summary>Answer</summary>

```
ALTER TABLE pupil ALTER COLUMN marks TYPE NUMERIC(5,2);
ALTER TABLE pupil RENAME TO pupil_details;
ALTER TABLE pupil_details DROP COLUMN remarks;
```
</details>

4. In PostgreSQL, you run `BEGIN; TRUNCATE results; ROLLBACK;`. Are the rows still there? Would the same be true in MySQL?
<details><summary>Answer</summary>

Yes, in PostgreSQL the rows come back, because `TRUNCATE` is transactional there. In MySQL, `TRUNCATE` commits by itself (implicit commit), so the rows would be gone.
</details>
