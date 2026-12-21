# Triggers: Creating Them (my addition)
> Part of **Advanced PostgreSQL** (GeeksforGeeks PostgreSQL tutorial, section 14). Notes are in my own words.

The tutorial page in this section is about **dropping** triggers. To understand it you first need to know how to make one, so this whole part is (my addition).

A **trigger** is an object attached to a **table** (or view) that **automatically calls a function** when an event happens: `INSERT`, `UPDATE`, `DELETE` or `TRUNCATE`. Uses: validation, filling columns automatically, audit logs, keeping summary tables in sync.

In Postgres a trigger has **two parts**:
1. a **trigger function** – `CREATE FUNCTION ... RETURNS trigger` (no arguments in the declaration)
2. the **trigger** itself – `CREATE TRIGGER ... EXECUTE FUNCTION fn()` that says **when** to call it

```
INSERT/UPDATE/DELETE on table
        │
        ▼
   ┌──────────┐  BEFORE triggers (can change or skip the row)
   │  trigger │──────────────────────────────►  row written  ──► AFTER triggers (see final row)
   └──────────┘
```

## CREATE TRIGGER syntax
```sql
-- no-run
CREATE [ OR REPLACE ] TRIGGER trigger_name
  { BEFORE | AFTER | INSTEAD OF } { INSERT | UPDATE [ OF col, ... ] | DELETE | TRUNCATE } [ OR ... ]
  ON table_name
  [ REFERENCING { OLD | NEW } TABLE AS name ]      -- transition tables (AFTER ... FOR EACH STATEMENT)
  [ FOR [ EACH ] { ROW | STATEMENT } ]             -- default: STATEMENT
  [ WHEN ( condition ) ]
  EXECUTE FUNCTION function_name ( [ args ] );
```

## BEFORE / AFTER / INSTEAD OF
| Timing | Fires | Typical use |
|---|---|---|
| **BEFORE** | before the row is written | validate or **change** `NEW` (fill `updated_at`, lower-case email), or **skip** the row |
| **AFTER** | after the row is written (constraints already checked) | audit logs, update other tables – you see the final row |
| **INSTEAD OF** | instead of the action; **only on views**, row-level only | make a complex view "updatable" |

## ROW vs STATEMENT
| Level | Fires | Number of calls for `UPDATE ... ` touching 1000 rows |
|---|---|---|
| `FOR EACH ROW` | once **per affected row** | 1000 |
| `FOR EACH STATEMENT` (default) | once **per statement**, even if 0 rows changed | 1 |

## Special variables inside a trigger function
| Variable | Meaning |
|---|---|
| **`NEW`** | the new row (INSERT/UPDATE, row-level). NULL for DELETE and statement-level |
| **`OLD`** | the old row (UPDATE/DELETE, row-level). NULL for INSERT and statement-level |
| **`TG_OP`** | `'INSERT'`, `'UPDATE'`, `'DELETE'` or `'TRUNCATE'` |
| `TG_WHEN` | `'BEFORE'`, `'AFTER'` or `'INSTEAD OF'` |
| `TG_LEVEL` | `'ROW'` or `'STATEMENT'` |
| `TG_NAME` | name of the trigger that fired |
| `TG_TABLE_NAME`, `TG_TABLE_SCHEMA` | the table the trigger is on |
| `TG_ARGV[]`, `TG_NARGS` | extra arguments given in `EXECUTE FUNCTION fn('a','b')` |

## What the function must return
| Trigger kind | Return | Effect |
|---|---|---|
| BEFORE, ROW | `NEW` (maybe changed) | that row is written |
| BEFORE, ROW | `NULL` | **this row is silently skipped**, later triggers don't fire |
| BEFORE DELETE, ROW | `OLD` | delete goes ahead (`NULL` cancels it) |
| AFTER (any) / STATEMENT (any) | ignored – write `RETURN NULL` | – |

## Example: BEFORE ROW trigger that cleans and stamps data
```sql
DROP TABLE IF EXISTS members CASCADE;
CREATE TABLE members (id int PRIMARY KEY, email text, updated_at timestamptz);

DROP FUNCTION IF EXISTS members_before_write() CASCADE;
CREATE FUNCTION members_before_write() RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
  NEW.email      := lower(trim(NEW.email));     -- change the incoming row
  NEW.updated_at := '2026-01-01 10:00+00';      -- fixed value so the output is stable; normally now()
  IF TG_OP = 'UPDATE' AND NEW.email = OLD.email THEN
    RAISE NOTICE 'id %: email unchanged', NEW.id;
  END IF;
  RETURN NEW;                                   -- write the (changed) row
END;
$$;

CREATE TRIGGER members_clean
  BEFORE INSERT OR UPDATE ON members
  FOR EACH ROW EXECUTE FUNCTION members_before_write();

INSERT INTO members VALUES (1, '  Asha@Example.COM ', NULL);
UPDATE members SET email = 'ASHA@example.com' WHERE id = 1;
-- NOTICE:  id 1: email unchanged
SELECT id, email, updated_at AT TIME ZONE 'UTC' AS updated_utc FROM members;
--  id |      email       |     updated_utc
-- ----+------------------+---------------------
--   1 | asha@example.com | 2026-01-01 10:00:00
```

## Example: returning NULL skips a row, WHEN limits firing
```sql
DROP TABLE IF EXISTS marks CASCADE;
CREATE TABLE marks (student text, score int);

DROP FUNCTION IF EXISTS skip_bad_marks() CASCADE;
CREATE FUNCTION skip_bad_marks() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  RAISE NOTICE 'skipping % (score %)', NEW.student, NEW.score;
  RETURN NULL;                                  -- row is not inserted
END $$;

CREATE TRIGGER marks_range
  BEFORE INSERT ON marks
  FOR EACH ROW
  WHEN (NEW.score NOT BETWEEN 0 AND 100)        -- function is called only for bad rows
  EXECUTE FUNCTION skip_bad_marks();

INSERT INTO marks VALUES ('Asha', 88), ('Ravi', 140), ('Neha', 76), ('Karan', -3);
-- NOTICE:  skipping Ravi (score 140)
-- NOTICE:  skipping Karan (score -3)
SELECT * FROM marks;
--  student | score
-- ---------+-------
--  Asha    |    88
--  Neha    |    76
```
psql reports `INSERT 0 2`: 4 rows were sent, only 2 were written.

## Example: ROW vs STATEMENT, and TG_OP / TG_LEVEL
```sql
DROP TABLE IF EXISTS books CASCADE;
CREATE TABLE books (id int PRIMARY KEY, title text, copies int);
INSERT INTO books VALUES (1,'SQL Basics',3),(2,'PL/pgSQL Guide',5),(3,'Indexing',2);

DROP FUNCTION IF EXISTS say_fired() CASCADE;
CREATE FUNCTION say_fired() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  IF TG_LEVEL = 'ROW' THEN
    RAISE NOTICE '% % ROW: id % copies % → %', TG_WHEN, TG_OP, OLD.id, OLD.copies, NEW.copies;
  ELSE
    RAISE NOTICE '% % STATEMENT on %', TG_WHEN, TG_OP, TG_TABLE_NAME;
  END IF;
  RETURN NULL;
END $$;

CREATE TRIGGER books_row  AFTER UPDATE ON books FOR EACH ROW       EXECUTE FUNCTION say_fired();
CREATE TRIGGER books_stmt AFTER UPDATE ON books FOR EACH STATEMENT EXECUTE FUNCTION say_fired();

UPDATE books SET copies = copies + 1 WHERE id IN (1, 3);
-- NOTICE:  AFTER UPDATE ROW: id 1 copies 3 → 4
-- NOTICE:  AFTER UPDATE ROW: id 3 copies 2 → 3
-- NOTICE:  AFTER UPDATE STATEMENT on books

UPDATE books SET copies = 0 WHERE id = 99;      -- matches no row
-- NOTICE:  AFTER UPDATE STATEMENT on books
```
The statement trigger fires even when **no row** changed; the row trigger does not.

Order of firing (my addition): BEFORE STATEMENT → for each row (BEFORE ROW → write → ...) → AFTER ROW → AFTER STATEMENT. Several triggers of the same kind on one table fire in **alphabetical order of their names**.

## Useful extras
- `UPDATE OF col1, col2` – fire only when those columns appear in the `SET` list.
- `WHEN (OLD.price IS DISTINCT FROM NEW.price)` – fire only when the value really changed.
- `CREATE OR REPLACE TRIGGER` exists since PG 14.
- Disable / enable without dropping:
  `ALTER TABLE t DISABLE TRIGGER name;` / `ENABLE TRIGGER name;` / `DISABLE TRIGGER USER;` (all user triggers) / `DISABLE TRIGGER ALL;` (also FK triggers – superuser only).
- List triggers: psql `\d table` shows them at the bottom; or query `pg_trigger`.

```sql
DROP TABLE IF EXISTS books CASCADE;
CREATE TABLE books (id int PRIMARY KEY, copies int);
DROP FUNCTION IF EXISTS noop_trg() CASCADE;
CREATE FUNCTION noop_trg() RETURNS trigger LANGUAGE plpgsql AS $$ BEGIN RETURN NEW; END $$;
CREATE TRIGGER books_a BEFORE INSERT ON books FOR EACH ROW EXECUTE FUNCTION noop_trg();
CREATE TRIGGER books_b BEFORE UPDATE OF copies ON books FOR EACH ROW EXECUTE FUNCTION noop_trg();
ALTER TABLE books DISABLE TRIGGER books_b;

SELECT tgname, tgenabled, pg_get_triggerdef(oid) LIKE '%UPDATE OF copies%' AS column_trigger
FROM pg_trigger
WHERE tgrelid = 'books'::regclass AND NOT tgisinternal
ORDER BY tgname;
--  tgname  | tgenabled | column_trigger
-- ---------+-----------+----------------
--  books_a | O         | f
--  books_b | D         | t
```
`tgenabled`: `O` = enabled (origin), `D` = disabled. `tgisinternal` hides the system triggers that foreign keys create.

**In short:** trigger = trigger function (`RETURNS trigger`) + `CREATE TRIGGER ... BEFORE|AFTER ... FOR EACH ROW|STATEMENT`. Use `NEW`, `OLD`, `TG_OP` inside; return `NEW` to write, `NULL` to skip.

See also: [SQL triggers notes](../../../sql/geeksforgeeks-notes/14-miscellaneous/notes.md)

---
← [Transactions](08-transactions.md) | [Section overview](README.md) · [Quick view](notes.md) | [DROP TRIGGER](10-drop-trigger.md) →
