# Triggers
> Part of **Miscellaneous SQL Topics** (GeeksforGeeks SQL tutorial, section 14). Notes are in my own words.


A **trigger** is a piece of code the database **runs by itself** when a certain event happens on a table — `INSERT`, `UPDATE` or `DELETE`. You never call it directly. It is used to **automate work** and **keep data consistent** (audit logs, timestamps, validation, totals).

## How a trigger is built in PostgreSQL

Postgres splits a trigger into **two objects**:
1. A **trigger function** — written in PL/pgSQL, returns type `trigger`.
2. A **`CREATE TRIGGER`** statement — ties the function to a table, an event and a timing.

```sql
-- no-run
-- PostgreSQL template
CREATE OR REPLACE FUNCTION fn_name() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    -- NEW = the new row (INSERT/UPDATE), OLD = the old row (UPDATE/DELETE)
    RETURN NEW;          -- BEFORE row triggers: return the row to save (or NULL to skip it)
END;
$$;

CREATE TRIGGER trg_name
{BEFORE | AFTER | INSTEAD OF} {INSERT | UPDATE | DELETE} [OR ...]
ON table_name
FOR EACH {ROW | STATEMENT}
EXECUTE FUNCTION fn_name();
```

```sql
-- no-run
-- SQL Server form (one object; uses the virtual tables "inserted" and "deleted")
CREATE TRIGGER trg_name ON users
AFTER UPDATE
AS
BEGIN
    UPDATE users SET updated_at = GETDATE()
    WHERE id IN (SELECT id FROM inserted);
END;
```

## Example: keep an "updated_at" timestamp up to date

Steps: (1) create the table, (2) create the trigger, (3) insert data, (4) update a row and see the trigger work.

```sql
DROP TABLE IF EXISTS app_users CASCADE;
-- Step 1: table
CREATE TABLE app_users (
    id         int PRIMARY KEY,
    name       text,
    email      text,
    updated_at timestamp DEFAULT '2026-01-01 00:00'
);

-- Step 2: trigger function + trigger
CREATE OR REPLACE FUNCTION set_updated_at() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    NEW.updated_at := '2026-12-21 10:00';   -- in real code: now()
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_users_updated
BEFORE UPDATE ON app_users
FOR EACH ROW EXECUTE FUNCTION set_updated_at();

-- Step 3: data
INSERT INTO app_users (id, name, email) VALUES
  (1, 'Asha', 'asha@mail.test'),
  (2, 'Ravi', 'ravi@mail.test');

-- Step 4: update one row
UPDATE app_users SET email = 'asha.k@mail.test' WHERE id = 1;

SELECT id, name, email, updated_at FROM app_users ORDER BY id;
--  id | name |      email       |     updated_at
-- ----+------+------------------+---------------------
--   1 | Asha | asha.k@mail.test | 2026-12-21 10:00:00
--   2 | Ravi | ravi@mail.test   | 2026-01-01 00:00:00
```

I used a fixed timestamp so the output is repeatable; normally you write `NEW.updated_at := now();`.

## Types of triggers

| Type | Fires on | Used for |
|---|---|---|
| **DDL trigger** | `CREATE`, `ALTER`, `DROP` (schema changes) | tracking or **blocking** structure changes |
| **DML trigger** | `INSERT`, `UPDATE`, `DELETE` (data changes) | validation, change logs, cascading updates |
| **Logon trigger** | a user **logs in** (SQL Server) | login auditing, access control, limiting sessions |

### DDL triggers

In SQL Server you write `CREATE TRIGGER ... ON DATABASE FOR CREATE_TABLE, ALTER_TABLE, DROP_TABLE` and roll back. In PostgreSQL the same idea is an **event trigger**.

```sql
-- no-run
-- SQL Server: stop anyone creating, altering or dropping tables
CREATE TRIGGER block_table_changes ON DATABASE
FOR CREATE_TABLE, ALTER_TABLE, DROP_TABLE
AS
BEGIN
    PRINT 'Table changes are not allowed';
    ROLLBACK;
END;
```

```sql
-- no-run
-- PostgreSQL event trigger (needs superuser, and it is database-wide,
-- so I did not put it in a runnable block — it would block DROP TABLE in later blocks)
CREATE OR REPLACE FUNCTION stop_drops() RETURNS event_trigger
LANGUAGE plpgsql AS $$
BEGIN
    RAISE EXCEPTION 'DROP is blocked: %', tg_tag;
END;
$$;
CREATE EVENT TRIGGER no_drops ON ddl_command_start
WHEN TAG IN ('DROP TABLE')
EXECUTE FUNCTION stop_drops();
-- DROP TABLE x;  →  ERROR:  DROP is blocked: DROP TABLE
```

### DML triggers — block changes on a sensitive table

Raising an error is enough to stop the statement; an explicit rollback is optional because the error already cancels the change.

```sql
DROP TABLE IF EXISTS exam_marks CASCADE;
CREATE TABLE exam_marks (student text, marks int);
INSERT INTO exam_marks VALUES ('Neha', 88);

CREATE OR REPLACE FUNCTION lock_marks() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    RAISE EXCEPTION 'exam_marks is read-only (% blocked)', TG_OP;
END;
$$;

CREATE TRIGGER trg_lock_marks
BEFORE INSERT OR UPDATE OR DELETE ON exam_marks
FOR EACH STATEMENT EXECUTE FUNCTION lock_marks();

-- Try a change, catch the error so the block keeps running
DO $$
BEGIN
    UPDATE exam_marks SET marks = 100 WHERE student = 'Neha';
EXCEPTION WHEN others THEN
    RAISE NOTICE 'caught: %', SQLERRM;
END;
$$;
-- NOTICE:  caught: exam_marks is read-only (UPDATE blocked)

SELECT * FROM exam_marks;
--  student | marks
-- ---------+-------
--  Neha    |    88      (unchanged)
```

### Logon triggers

These exist in **SQL Server** (`CREATE TRIGGER ... ON ALL SERVER FOR LOGON`), and the message goes to the SQL Server error log. PostgreSQL has **no logon trigger** (my addition). The usual Postgres alternatives are the `log_connections = on` setting, or the `login` event trigger added in PostgreSQL 17.

```sql
-- no-run
-- SQL Server
CREATE TRIGGER log_logins ON ALL SERVER
FOR LOGON
AS
BEGIN
    PRINT 'User logged in: ' + ORIGINAL_LOGIN();
END;
```

## Real-world uses

1. **Update a related table** — when a grade changes, recalculate the student's total.
2. **Validate data** — reject marks outside 0–100.

## BEFORE vs AFTER triggers

| Timing | Runs | Good for |
|---|---|---|
| **BEFORE** | before the row is written | **checking** or **changing** the row (`NEW.x := ...`) |
| **AFTER** | after the row is written | **logging** and **updating other tables** |
| **INSTEAD OF** (my addition) | in place of the action | making a **view** writable |

Note: a BEFORE trigger is the right place for validation — it can stop a bad row before anything is stored.

## Example: validation (BEFORE) + automatic totals (AFTER) on a student report

```sql
DROP TABLE IF EXISTS marks CASCADE;
DROP TABLE IF EXISTS report CASCADE;
CREATE TABLE marks (
    student text,
    subject text,
    score   int
);
CREATE TABLE report (
    student    text PRIMARY KEY,
    total      int,
    subjects   int,
    percentage numeric(5,2)
);

-- BEFORE: validation
CREATE OR REPLACE FUNCTION check_score() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    IF NEW.score < 0 OR NEW.score > 100 THEN
        RAISE EXCEPTION 'score % is out of range 0-100', NEW.score;
    END IF;
    RETURN NEW;
END;
$$;
CREATE TRIGGER trg_check_score
BEFORE INSERT OR UPDATE ON marks
FOR EACH ROW EXECUTE FUNCTION check_score();

-- AFTER: recalculate total and percentage in another table
CREATE OR REPLACE FUNCTION refresh_report() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO report (student, total, subjects, percentage)
    SELECT student, SUM(score), COUNT(*), ROUND(SUM(score) * 100.0 / (COUNT(*) * 100), 2)
    FROM marks WHERE student = NEW.student
    GROUP BY student
    ON CONFLICT (student) DO UPDATE
       SET total = EXCLUDED.total,
           subjects = EXCLUDED.subjects,
           percentage = EXCLUDED.percentage;
    RETURN NULL;              -- return value of an AFTER trigger is ignored
END;
$$;
CREATE TRIGGER trg_refresh_report
AFTER INSERT OR UPDATE ON marks
FOR EACH ROW EXECUTE FUNCTION refresh_report();

INSERT INTO marks VALUES
  ('Karan', 'maths',   72),
  ('Karan', 'science', 88),
  ('Neha',  'maths',   95);

-- A bad row is stopped by the BEFORE trigger
DO $$
BEGIN
    INSERT INTO marks VALUES ('Neha', 'science', 140);
EXCEPTION WHEN others THEN
    RAISE NOTICE 'caught: %', SQLERRM;
END;
$$;
-- NOTICE:  caught: score 140 is out of range 0-100

SELECT * FROM report ORDER BY student;
--  student | total | subjects | percentage
-- ---------+-------+----------+------------
--  Karan   |   160 |        2 |      80.00
--  Neha    |    95 |        1 |      95.00
```

## Viewing and managing triggers

SQL Server lists triggers from `sys.triggers` (columns like `name` and `is_instead_of_trigger`). In Postgres use the catalog `pg_trigger` or `information_schema.triggers`; in psql type `\d table_name`.

```sql
DROP TABLE IF EXISTS t_demo CASCADE;
CREATE TABLE t_demo (id int, note text);
CREATE OR REPLACE FUNCTION t_demo_fn() RETURNS trigger
LANGUAGE plpgsql AS $$ BEGIN RETURN NEW; END; $$;
CREATE TRIGGER trg_t_demo BEFORE INSERT ON t_demo
FOR EACH ROW EXECUTE FUNCTION t_demo_fn();

SELECT trigger_name, event_manipulation, action_timing, event_object_table
FROM information_schema.triggers
WHERE event_object_table = 't_demo';
--  trigger_name | event_manipulation | action_timing | event_object_table
-- --------------+--------------------+---------------+--------------------
--  trg_t_demo   | INSERT             | BEFORE        | t_demo

ALTER TABLE t_demo DISABLE TRIGGER trg_t_demo;   -- switch off for a while
ALTER TABLE t_demo ENABLE TRIGGER trg_t_demo;    -- switch on again
DROP TRIGGER trg_t_demo ON t_demo;               -- remove it
```

**One line to remember:** A trigger = automatic code on INSERT/UPDATE/DELETE; in Postgres it is a `RETURNS trigger` function plus `CREATE TRIGGER`; BEFORE to check/change, AFTER to log/update others.

---
← [Pivot and Unpivot](01-pivot-and-unpivot.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL Hosting](03-sql-hosting.md) →
