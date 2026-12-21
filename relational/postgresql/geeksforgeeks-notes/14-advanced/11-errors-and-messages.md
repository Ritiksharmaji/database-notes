# Errors and Messages
> Part of **Advanced PostgreSQL** (GeeksforGeeks PostgreSQL tutorial, section 14). Notes are in my own words.

PL/pgSQL can **send messages** while it runs (for debugging and information) and **raise errors** that stop execution. Knowing them helps you:
- find and fix problems in SQL and PL/pgSQL code
- print useful information while code runs
- debug functions, procedures and `DO` blocks
- handle errors properly so the code is reliable

## RAISE syntax
```sql
-- no-run
RAISE [ level ] 'format string with % placeholders' [, expression, ... ]
      [ USING option = expression [, ... ] ];
RAISE [ level ] condition_name | SQLSTATE 'xxxxx' [ USING ... ];
RAISE;                                   -- inside an EXCEPTION handler: re-throw the current error
```

| Part | Meaning |
|---|---|
| **RAISE** | print a message or raise an error |
| **level** | how serious: `DEBUG`, `LOG`, `INFO`, `NOTICE`, `WARNING`, `EXCEPTION` (default is `EXCEPTION`) |
| `%` | placeholder, replaced by the next argument (`%%` prints a real `%`) |
| **SQLSTATE** | a standard 5-character code that identifies the kind of error |
| `USING` | extra fields: `MESSAGE`, `DETAIL`, `HINT`, `ERRCODE`, `COLUMN`, `CONSTRAINT`, `TABLE`, `SCHEMA` (my addition) |

## The RAISE levels
| Level | Stops the code? | Shown to the client by default? | Use |
|---|---|---|---|
| `DEBUG` | no | no (only if `client_min_messages = debug`) | detailed tracing |
| `LOG` | no | no – goes to the **server log** | things the DBA should see |
| `INFO` | no | **always** sent to the client | information you always want shown |
| **`NOTICE`** | no | yes (default `client_min_messages` is `notice`) | normal progress messages |
| **`WARNING`** | no | yes | something looks wrong but work continues |
| **`EXCEPTION`** | **yes** – raises an error, the transaction is aborted unless caught | yes, as `ERROR` | stop on bad data |

(`DEBUG`, `LOG`, `INFO` rows are my addition.)

## Example 1: a NOTICE (execution continues)
```sql
DO $$
BEGIN
  RAISE NOTICE 'Loading results for semester %', 3;
  RAISE NOTICE 'Done';
END $$;
-- NOTICE:  Loading results for semester 3
-- NOTICE:  Done
```

## Example 2: a WARNING (execution continues)
```sql
DO $$
DECLARE
  attendance numeric := 41.5;
BEGIN
  IF attendance < 75 THEN
    RAISE WARNING 'Attendance of Karan is only %', attendance || '%';
  END IF;
  RAISE NOTICE 'Report finished';
END $$;
-- WARNING:  Attendance of Karan is only 41.5%
-- NOTICE:  Report finished
```

## Example 3: an EXCEPTION (execution stops)
```sql
-- no-run   (deliberate error, output from a real run)
DO $$
DECLARE
  wanted_id int := 999;
BEGIN
  RAISE EXCEPTION 'Student with id % does not exist', wanted_id;
  RAISE NOTICE 'never printed';
END $$;
-- ERROR:  Student with id 999 does not exist
-- CONTEXT:  PL/pgSQL function inline_code_block line 5 at RAISE
```
The second `RAISE` never runs. The default SQLSTATE of `RAISE EXCEPTION` is **`P0001`** (`raise_exception`).

## RAISE with USING: DETAIL, HINT, ERRCODE (my addition)
```sql
-- no-run   (deliberate error, output from a real run with \set VERBOSITY verbose)
DO $$
BEGIN
  RAISE EXCEPTION 'Seat limit reached for course %', 'DBMS-101'
    USING DETAIL = '60 of 60 seats are taken',
          HINT   = 'Join the waiting list',
          ERRCODE = 'check_violation';
END $$;
-- ERROR:  23514: Seat limit reached for course DBMS-101
-- DETAIL:  60 of 60 seats are taken
-- HINT:  Join the waiting list
-- CONTEXT:  PL/pgSQL function inline_code_block line 3 at RAISE
-- LOCATION:  exec_stmt_raise, pl_exec.c:3911
```
With verbose output psql shows the SQLSTATE (`23514`) before the message, and the C source location at the end.
`ERRCODE` takes a condition name (`'check_violation'`) or a code (`'23514'`). You may invent your own 5-character codes; avoid ones ending in `000` and use a letter class not used by Postgres.

## Catching errors: EXCEPTION WHEN (my addition)
```sql
-- no-run
BEGIN
  ...
EXCEPTION
  WHEN unique_violation THEN ...                  -- by condition name
  WHEN SQLSTATE '23503' THEN ...                  -- by code
  WHEN division_by_zero OR numeric_value_out_of_range THEN ...
  WHEN others THEN ...                            -- anything else (not query_canceled / assert_failure)
END;
```
Rules:
1. The `WHEN` branches are checked **top to bottom**; the first match wins.
2. Inside a handler, **`SQLSTATE`** holds the error code and **`SQLERRM`** the message.
3. When an error is caught, **all changes made inside the block are rolled back** (the block uses a hidden savepoint). Changes made before the block stay.
4. No match → the error goes up to the outer block, then to the caller.
5. A block with an `EXCEPTION` section is slower to enter (it creates that savepoint), so don't add one "just in case".

```sql
DROP TABLE IF EXISTS enrolments CASCADE;
CREATE TABLE enrolments (student text, course text, PRIMARY KEY (student, course));
INSERT INTO enrolments VALUES ('Asha', 'DBMS');

DO $$
BEGIN
  INSERT INTO enrolments VALUES ('Ravi', 'DBMS');        -- before the sub-block: kept
  BEGIN
    INSERT INTO enrolments VALUES ('Neha', 'DBMS');      -- inside the sub-block: rolled back
    INSERT INTO enrolments VALUES ('Asha', 'DBMS');      -- duplicate → error
  EXCEPTION
    WHEN unique_violation THEN
      RAISE NOTICE 'caught % : %', SQLSTATE, SQLERRM;
  END;
END $$;
-- NOTICE:  caught 23505 : duplicate key value violates unique constraint "enrolments_pkey"

SELECT * FROM enrolments ORDER BY student;
--  student | course
-- ---------+--------
--  Asha    | DBMS
--  Ravi    | DBMS
```
Neha's row is gone too: the whole sub-block was undone, not just the failing line.

## Common SQLSTATE codes (my addition)
| Code | Condition name | When |
|---|---|---|
| `23505` | `unique_violation` | duplicate key |
| `23503` | `foreign_key_violation` | bad reference |
| `23502` | `not_null_violation` | NULL in a NOT NULL column |
| `23514` | `check_violation` | CHECK failed |
| `22012` | `division_by_zero` | `x / 0` |
| `22P02` | `invalid_text_representation` | `'abc'::int` |
| `40001` | `serialization_failure` | retry the transaction |
| `40P01` | `deadlock_detected` | retry the transaction |
| `42P01` | `undefined_table` | table does not exist |
| `P0001` | `raise_exception` | default of `RAISE EXCEPTION` |
| `P0002` | `no_data_found` | `SELECT INTO STRICT` found 0 rows |
| `P0003` | `too_many_rows` | `SELECT INTO STRICT` found 2+ rows |
| `P0004` | `assert_failure` | `ASSERT` failed |

The first two characters are the **class**: `23` = integrity constraint, `22` = data exception, `40` = transaction rollback, `42` = syntax/access, `P0` = PL/pgSQL.

## GET STACKED DIAGNOSTICS (my addition)
Inside a handler, `GET STACKED DIAGNOSTICS` reads **all the details** of the caught error.

| Item | Gives |
|---|---|
| `RETURNED_SQLSTATE` | the code |
| `MESSAGE_TEXT` | the main message |
| `PG_EXCEPTION_DETAIL` | the DETAIL line |
| `PG_EXCEPTION_HINT` | the HINT line |
| `CONSTRAINT_NAME`, `TABLE_NAME`, `COLUMN_NAME`, `SCHEMA_NAME` | the object involved |
| `PG_EXCEPTION_CONTEXT` | the call stack text |

```sql
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE courses (code text PRIMARY KEY, seats int CHECK (seats > 0));

DO $$
DECLARE
  v_state text; v_msg text; v_detail text; v_constraint text; v_table text;
BEGIN
  INSERT INTO courses VALUES ('DBMS-101', 0);
EXCEPTION WHEN others THEN
  GET STACKED DIAGNOSTICS
    v_state      = RETURNED_SQLSTATE,
    v_msg        = MESSAGE_TEXT,
    v_detail     = PG_EXCEPTION_DETAIL,
    v_constraint = CONSTRAINT_NAME,
    v_table      = TABLE_NAME;
  RAISE NOTICE 'state=% table=% constraint=%', v_state, v_table, v_constraint;
  RAISE NOTICE 'msg=%', v_msg;
  RAISE NOTICE 'detail=%', v_detail;
END $$;
-- NOTICE:  state=23514 table=courses constraint=courses_seats_check
-- NOTICE:  msg=new row for relation "courses" violates check constraint "courses_seats_check"
-- NOTICE:  detail=Failing row contains (DBMS-101, 0).
```

Its cousin **`GET DIAGNOSTICS`** (without STACKED) works outside handlers and reads facts about the **last statement**, mainly `ROW_COUNT`:

```sql
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE courses (code text PRIMARY KEY, seats int);
INSERT INTO courses VALUES ('A', 10), ('B', 20), ('C', 30);

DO $$
DECLARE n bigint;
BEGIN
  UPDATE courses SET seats = seats + 5 WHERE seats >= 20;
  GET DIAGNOSTICS n = ROW_COUNT;
  RAISE NOTICE '% courses got extra seats', n;
END $$;
-- NOTICE:  2 courses got extra seats
```

## Catch, log, re-raise (my addition)
`RAISE;` with nothing after it, inside a handler, **throws the same error again**. Use it to log something and still fail.

```sql
DO $$
BEGIN
  BEGIN
    PERFORM 'abc'::int;
  EXCEPTION WHEN others THEN
    RAISE NOTICE 'logging: % (%)', SQLERRM, SQLSTATE;
    RAISE;                                   -- re-throw
  END;
EXCEPTION WHEN invalid_text_representation THEN
  RAISE NOTICE 'outer block caught it again';
END $$;
-- NOTICE:  logging: invalid input syntax for type integer: "abc" (22P02)
-- NOTICE:  outer block caught it again
```

## ASSERT (my addition)
`ASSERT condition [, message];` checks something that **must** be true. If it is false (or NULL), it raises `assert_failure` (`P0004`).
- Meant for **debugging / sanity checks**, not for normal user errors (use `RAISE EXCEPTION` for those).
- Can be switched off with `SET plpgsql.check_asserts = off;` – then `ASSERT` does nothing.
- `WHEN others` does **not** catch `assert_failure`; you must name it.

```sql
DO $$
DECLARE
  total_seats int := 60;
  booked      int := 64;
BEGIN
  ASSERT booked <= total_seats, format('overbooked: %s of %s', booked, total_seats);
EXCEPTION WHEN assert_failure THEN
  RAISE NOTICE 'assert caught: %', SQLERRM;
END $$;
-- NOTICE:  assert caught: overbooked: 64 of 60

SET plpgsql.check_asserts = off;
DO $$
BEGIN
  ASSERT 1 = 2, 'you will not see this';
  RAISE NOTICE 'asserts are off, so the block finished';
END $$;
-- NOTICE:  asserts are off, so the block finished
RESET plpgsql.check_asserts;
```

Uncaught, it looks like this:
```sql
-- no-run   (deliberate error, output from a real run)
DO $$ BEGIN ASSERT 2 + 2 = 5; END $$;
-- ERROR:  assertion failed
-- CONTEXT:  PL/pgSQL function inline_code_block line 1 at ASSERT
```

## Which messages reach you: client_min_messages (my addition)
```sql
DO $$ BEGIN RAISE DEBUG 'hidden at the default level'; RAISE NOTICE 'shown'; END $$;
-- NOTICE:  shown

SET client_min_messages = warning;
DO $$ BEGIN RAISE NOTICE 'hidden now'; RAISE WARNING 'still shown'; RAISE INFO 'INFO is always shown'; END $$;
-- WARNING:  still shown
-- INFO:  INFO is always shown
RESET client_min_messages;
```

**One line to remember:** `RAISE NOTICE/WARNING` talks and continues, `RAISE EXCEPTION` stops; catch with `EXCEPTION WHEN name THEN`, read details with `SQLSTATE`, `SQLERRM` and `GET STACKED DIAGNOSTICS`; `ASSERT` is for "this can never happen" checks.

---
← [DROP TRIGGER](10-drop-trigger.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Audit-log trigger system](12-mini-project-audit-log-trigger-system.md) →
