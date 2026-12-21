# PRIMARY KEY
> Part of **Constraints** (GeeksforGeeks PostgreSQL tutorial, section 9). Notes are in my own words.


A **primary key** is the column (or set of columns) that **uniquely identifies each row**. A table can have **only one** primary key, but that key may be made of one column or several columns.

What a primary key gives you:
- **No duplicates** in the key column(s).
- **No NULLs** in the key column(s). (Primary key = `UNIQUE` + `NOT NULL`.)
- **Faster lookups**: PostgreSQL automatically builds a **unique B-tree index** for it, named `<table>_pkey` by default.

## Syntax

1. Primary key while creating the table:

```sql
-- no-run
-- syntax template
CREATE TABLE table_name (
    column_1 data_type,
    column_2 data_type,
    PRIMARY KEY (column_1)
);

-- or inline on the column:
CREATE TABLE table_name (
    column_1 data_type PRIMARY KEY,
    column_2 data_type
);
```

2. Primary key added later with `ALTER TABLE`:

```sql
-- no-run
-- syntax template
ALTER TABLE table_name
ADD CONSTRAINT constraint_name PRIMARY KEY (column_name);
```

## Types of primary key

| Type | Columns | Example |
|---|---|---|
| **Simple** | One column | `student_id` |
| **Composite** | Two or more columns; the **combination** must be unique | `(student_id, course_id)` |

## Example 1: Primary key at CREATE TABLE time

```sql
DROP TABLE IF EXISTS students CASCADE;

CREATE TABLE students (
    student_id   INT PRIMARY KEY,
    student_name VARCHAR(50),
    city         VARCHAR(50)
);

INSERT INTO students VALUES
    (1, 'Asha', 'Pune'),
    (2, 'Ravi', 'Indore');

SELECT * FROM students ORDER BY student_id;
-- result:
--  student_id | student_name |  city
-- ------------+--------------+--------
--           1 | Asha         | Pune
--           2 | Ravi         | Indore
```

## Example 2: The primary key rejects duplicates and NULLs

```sql
DROP TABLE IF EXISTS students CASCADE;

CREATE TABLE students (
    student_id   INT PRIMARY KEY,
    student_name VARCHAR(50),
    city         VARCHAR(50)
);
INSERT INTO students VALUES (1, 'Asha', 'Pune'), (2, 'Ravi', 'Indore');

-- 1) same id again
DO $$
BEGIN
    INSERT INTO students VALUES (1, 'Neha', 'Bhopal');
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE 'duplicate: %', SQLERRM;
END $$;
-- NOTICE:  duplicate: duplicate key value violates unique constraint "students_pkey"

-- 2) NULL id
DO $$
BEGIN
    INSERT INTO students VALUES (NULL, 'Karan', 'Delhi');
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE 'null: %', SQLERRM;
END $$;
-- NOTICE:  null: null value in column "student_id" of relation "students" violates not-null constraint

SELECT count(*) FROM students;
-- result: 2   (neither bad row got in)
```

In plain psql (without the `DO` wrapper) you would see the full message with a `DETAIL` line:

```
ERROR:  duplicate key value violates unique constraint "students_pkey"
DETAIL:  Key (student_id)=(1) already exists.
```

Note: the error **codes** are useful in PL/pgSQL. `unique_violation` = `23505`, `not_null_violation` = `23502`, `foreign_key_violation` = `23503`, `check_violation` = `23514`, `exclusion_violation` = `23P01` (my addition).

## Example 3: Add a primary key to an existing table

Here `fee_payments` was created without a key. We add one with `ALTER TABLE`.

```sql
DROP TABLE IF EXISTS fee_payments CASCADE;

CREATE TABLE fee_payments (
    payment_id   INT,
    student_name VARCHAR(50),
    paid_on      DATE
);

ALTER TABLE fee_payments
ADD CONSTRAINT pk_fee_payments PRIMARY KEY (payment_id);

INSERT INTO fee_payments VALUES (1, 'Asha', '2026-07-01');   -- works

DO $$
BEGIN
    INSERT INTO fee_payments VALUES (1, 'Ravi', '2026-07-02');
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "pk_fee_payments"

DO $$
BEGIN
    INSERT INTO fee_payments VALUES (NULL, 'Neha', '2026-07-03');
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  null value in column "payment_id" of relation "fee_payments" violates not-null constraint

SELECT * FROM fee_payments;
-- result:
--  payment_id | student_name |  paid_on
-- ------------+--------------+------------
--           1 | Asha         | 2026-07-01
```

Notice the index got **our** name `pk_fee_payments`, not `fee_payments_pkey`.

(my addition) `ADD PRIMARY KEY` **fails** if the table already has duplicate or NULL values in that column. Clean the data first.

```sql
DROP TABLE IF EXISTS old_marks CASCADE;
CREATE TABLE old_marks (roll_no INT, marks INT);
INSERT INTO old_marks VALUES (1, 80), (1, 75), (2, 90);

DO $$
BEGIN
    ALTER TABLE old_marks ADD PRIMARY KEY (roll_no);
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  could not create unique index "old_marks_pkey"
```

## Example 4: Composite primary key

A student can join many courses, and a course has many students. The **pair** `(student_id, course_id)` must be unique.

```sql
DROP TABLE IF EXISTS enrollments CASCADE;

CREATE TABLE enrollments (
    student_id  INT,
    course_id   INT,
    enrolled_on DATE,
    PRIMARY KEY (student_id, course_id)
);

INSERT INTO enrollments VALUES
    (101, 1, '2026-01-10'),
    (101, 2, '2026-01-12'),   -- same student, different course: OK
    (102, 1, '2026-01-15'),   -- same course, different student: OK
    (103, 3, '2026-01-20');

DO $$
BEGIN
    INSERT INTO enrollments VALUES (101, 1, '2026-02-01');   -- same pair again
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "enrollments_pkey"

SELECT * FROM enrollments ORDER BY student_id, course_id;
-- result:
--  student_id | course_id | enrolled_on
-- ------------+-----------+-------------
--         101 |         1 | 2026-01-10
--         101 |         2 | 2026-01-12
--         102 |         1 | 2026-01-15
--         103 |         3 | 2026-01-20
```

## Postgres extras for primary keys (my addition)

- **Auto-numbered key**: use `GENERATED ALWAYS AS IDENTITY` (the modern way) or `SERIAL` (the old way).
- **Drop a primary key**: `ALTER TABLE t DROP CONSTRAINT <name>;` You need the name, which is `<table>_pkey` unless you chose one.
- `\d table` shows the key under **Indexes:** as `"students_pkey" PRIMARY KEY, btree (student_id)`.

```sql
DROP TABLE IF EXISTS clubs CASCADE;

CREATE TABLE clubs (
    club_id   INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    club_name TEXT NOT NULL
);

INSERT INTO clubs (club_name) VALUES ('Chess'), ('Drama'), ('Robotics')
RETURNING club_id, club_name;
-- result:
--  club_id | club_name
-- ---------+-----------
--        1 | Chess
--        2 | Drama
--        3 | Robotics

-- drop the key by its default name
ALTER TABLE clubs DROP CONSTRAINT clubs_pkey;

SELECT count(*) AS pk_count
FROM pg_constraint
WHERE conrelid = 'clubs'::regclass AND contype = 'p';
-- result: 0
```

**In short:** one primary key per table, it is `UNIQUE + NOT NULL`, it can span several columns, and Postgres backs it with a unique index called `<table>_pkey`.

---

---
[Section overview](README.md) · [Quick view](notes.md) | [FOREIGN KEY](02-foreign-key.md) →
