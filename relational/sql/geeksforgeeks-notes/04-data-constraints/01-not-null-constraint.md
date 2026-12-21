# NOT NULL Constraint
> Part of **Data Constraints** (GeeksforGeeks SQL tutorial, section 4). Notes are in my own words.

A **NOT NULL** constraint says: *this column must always have a value*. A row with `NULL` in that column is rejected.

NOT NULL vs PRIMARY KEY:
- `NOT NULL` only checks that **a value is present**. Two rows can still have the same value.
- `PRIMARY KEY` checks that a value is present **and** that it is **unique**.

Key points:
- Use it for **mandatory fields** (name, email, account number...).
- It is checked on **INSERT and on UPDATE** (you cannot later set the column to NULL).
- It is a **column-level** rule (it belongs to one column only).

## Syntax
```sql
-- no-run
-- syntax template
CREATE TABLE table_name (
    column1 data_type(size) NOT NULL,
    column2 data_type(size) NOT NULL,
    column3 data_type(size)            -- this one may be NULL
);
```
Parts:
1. `CREATE TABLE table_name` – makes the table.
2. `column data_type(size)` – the column and its type.
3. `NOT NULL` – the keyword that forbids empty values.

There are **two ways** to add it:
1. While **creating** the table (inside the column definition).
2. On an **existing** table with `ALTER TABLE`.

## Example 1: NOT NULL while creating a table
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (
    student_id INT NOT NULL,
    full_name  VARCHAR(50),        -- may be NULL
    city       VARCHAR(30)         -- may be NULL
);

INSERT INTO student VALUES (1, 'Asha', 'Pune');
INSERT INTO student VALUES (2, NULL, 'Delhi');     -- fine: full_name may be NULL

DO $$
BEGIN
    INSERT INTO student VALUES (NULL, 'Ravi', 'Agra');
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE 'Rejected: %', SQLERRM;
END $$;
-- NOTICE:  Rejected: null value in column "student_id" of relation "student" violates not-null constraint

SELECT * FROM student ORDER BY student_id;
--  student_id | full_name | city
-- ------------+-----------+-------
--           1 | Asha      | Pune
--           2 |           | Delhi
```

The same error without catching it (tested by hand):
```sql
-- no-run
INSERT INTO student VALUES (NULL, 'Ravi', 'Agra');
-- ERROR:  null value in column "student_id" of relation "student" violates not-null constraint
-- DETAIL:  Failing row contains (null, Ravi, Agra).
```

## Example 2: NOT NULL together with PRIMARY KEY
A column can carry many rules. Here `emp_id` is `NOT NULL` **and** the primary key (the PK already implies NOT NULL, writing both is just extra clear).
```sql
DROP TABLE IF EXISTS emp CASCADE;
CREATE TABLE emp (
    emp_id  INT NOT NULL PRIMARY KEY,
    name    VARCHAR(40) NOT NULL,
    country VARCHAR(30),
    age     INT,
    salary  NUMERIC(10,2)
);

INSERT INTO emp VALUES
    (1, 'Neha',  'India', 28, 52000),
    (2, 'Karan', 'India', 31, 61000),
    (3, 'Meera', 'Nepal', 25, 43000);

DO $$
BEGIN
    INSERT INTO emp VALUES (NULL, 'Vikram', 'India', 40, 70000);
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE 'Rejected: %', SQLERRM;
END $$;
-- NOTICE:  Rejected: null value in column "emp_id" of relation "emp" violates not-null constraint

SELECT count(*) FROM emp;
-- result: 3
```

## Example 3: Adding NOT NULL to an existing table
The command is **different in each database**:

```sql
-- no-run
-- MySQL: repeat the full column definition with MODIFY
ALTER TABLE student MODIFY student_id INT NOT NULL;

-- Oracle
ALTER TABLE student MODIFY (student_id NOT NULL);

-- SQL Server: repeat the type with ALTER COLUMN
ALTER TABLE student ALTER COLUMN student_id INT NOT NULL;
```

| Database | Add NOT NULL | Remove NOT NULL |
|---|---|---|
| PostgreSQL | `ALTER COLUMN c SET NOT NULL` | `ALTER COLUMN c DROP NOT NULL` |
| MySQL | `MODIFY c INT NOT NULL` | `MODIFY c INT NULL` |
| SQL Server | `ALTER COLUMN c INT NOT NULL` | `ALTER COLUMN c INT NULL` |
| Oracle | `MODIFY (c NOT NULL)` | `MODIFY (c NULL)` |

PostgreSQL version (runnable). **(my addition)** If the column already has NULLs, adding NOT NULL fails, so fix the old rows first.
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (
    student_id INT,
    full_name  VARCHAR(50)
);
INSERT INTO student VALUES (1, 'Asha'), (NULL, 'Ravi');

-- Try to add the rule while a NULL is still there
DO $$
BEGIN
    ALTER TABLE student ALTER COLUMN student_id SET NOT NULL;
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE 'Cannot add yet: %', SQLERRM;
END $$;
-- NOTICE:  Cannot add yet: column "student_id" of relation "student" contains null values

-- Fix the old data, then add the rule
UPDATE student SET student_id = 2 WHERE student_id IS NULL;
ALTER TABLE student ALTER COLUMN student_id SET NOT NULL;

DO $$
BEGIN
    INSERT INTO student VALUES (NULL, 'Neha');
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE 'Rejected: %', SQLERRM;
END $$;
-- NOTICE:  Rejected: null value in column "student_id" of relation "student" violates not-null constraint

-- UPDATE to NULL is also blocked
DO $$
BEGIN
    UPDATE student SET student_id = NULL WHERE full_name = 'Asha';
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE 'Rejected update: %', SQLERRM;
END $$;
-- NOTICE:  Rejected update: null value in column "student_id" of relation "student" violates not-null constraint
```

## In short
NOT NULL = "this field is required". It does not stop duplicates.

---
[Section overview](README.md) · [Quick view](notes.md) | [PRIMARY KEY Constraint](02-primary-key-constraint.md) →
