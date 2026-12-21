# Advanced PostgreSQL — quick view
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 14. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [PL/pgSQL and the DO block](01-pl-pgsql-and-the-do-block.md) | Postgres's procedural language; `DO $$ ... $$;` runs a one-off block that is not saved. |
| 02 | [Block structure](02-block-structure.md) | `[<<label>>] [DECLARE] BEGIN ... [EXCEPTION] END;` — only `BEGIN ... END` is required. |
| 03 | [Variables](03-variables.md) | `name type := value`; `%TYPE` / `%ROWTYPE` copy a table's types; inner names shadow outer ones. |
| 04 | [Constants](04-constants.md) | `name CONSTANT type := value;` — value required, assigning later is an error. |
| 05 | [Stored procedures](05-stored-procedures.md) | `CREATE PROCEDURE` + `CALL`; can `COMMIT` inside; no return value except `INOUT`/`OUT`. |
| 06 | [Functions vs procedures, RETURNS TABLE, volatility](06-functions-vs-procedures-returns-table-and.md) | Functions return values and work inside queries; label them IMMUTABLE / STABLE / VOLATILE. |
| 07 | [Common Table Expressions](07-common-table-expressions.md) | `WITH name AS (query)` — named steps for one statement; `RECURSIVE` walks trees. |
| 08 | [Transactions](08-transactions.md) | All-or-nothing units (ACID) with `BEGIN`, `COMMIT`, `ROLLBACK` and savepoints. |
| 09 | [Triggers: creating them](09-triggers-creating-them.md) | Run a trigger function BEFORE / AFTER / INSTEAD OF a table event, per row or per statement. |
| 10 | [DROP TRIGGER](10-drop-trigger.md) | `DROP TRIGGER IF EXISTS name ON table;` — the function stays, `RESTRICT` is the default. |
| 11 | [Errors and messages](11-errors-and-messages.md) | `RAISE` levels for messages, `EXCEPTION WHEN` to catch errors, `ASSERT` for must-be-true checks. |
| 12 | [Mini project: audit-log trigger system](12-mini-project-audit-log-trigger-system.md) | One generic AFTER ROW trigger that logs every change as `jsonb` into `audit.log`. |

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
DO $$
<<outer>>
DECLARE
  v_count  integer := 0;
  v_name   employees.name%TYPE;
  v_row    employees%ROWTYPE;
  gst_rate CONSTANT numeric := 0.18;
BEGIN
  SELECT count(*) INTO v_count FROM employees;
  RAISE NOTICE 'rows: %', v_count;
EXCEPTION
  WHEN unique_violation THEN RAISE WARNING 'duplicate';
  WHEN others THEN RAISE;
END $$;

CREATE OR REPLACE FUNCTION f(p numeric) RETURNS numeric
LANGUAGE plpgsql IMMUTABLE AS $$ BEGIN RETURN p * 1.18; END $$;

CREATE FUNCTION toppers(p_city text) RETURNS TABLE (name text, marks int)
LANGUAGE plpgsql STABLE AS $$
BEGIN RETURN QUERY SELECT s.name, s.marks FROM students s WHERE s.city = p_city; END $$;

CREATE OR REPLACE PROCEDURE p(IN a int, INOUT b int) LANGUAGE plpgsql AS $$ ... $$;
CALL p(1, NULL);

WITH step1 AS (SELECT ...), step2 AS (SELECT ... FROM step1)
SELECT * FROM step2;

BEGIN;  ...;  SAVEPOINT s1;  ...;  ROLLBACK TO SAVEPOINT s1;  COMMIT;

CREATE TRIGGER trg BEFORE INSERT OR UPDATE ON t
FOR EACH ROW WHEN (...) EXECUTE FUNCTION trg_fn();
DROP TRIGGER IF EXISTS trg ON t;
ALTER TABLE t DISABLE TRIGGER trg;

RAISE EXCEPTION 'bad value %', v USING ERRCODE = '22023', HINT = '...';
ASSERT booked <= total_seats, 'overbooked';
```

## Function vs procedure

| Point | FUNCTION | PROCEDURE |
|---|---|---|
| Run with | `SELECT f(...)` or any expression | `CALL p(...)` |
| Returns a value | yes — scalar, row or set of rows | no (only `INOUT`/`OUT` params) |
| Usable in `SELECT`, `WHERE`, index, `CHECK` | yes | no |
| `COMMIT` / `ROLLBACK` inside | no | yes (when not called inside a transaction block) |
| Trigger function / volatility labels | yes | no |

| Volatility | Promise | Index? |
|---|---|---|
| **IMMUTABLE** | same input → same output forever, no table reads | yes |
| **STABLE** | same output within one statement, may read tables | no |
| **VOLATILE** (default) | can change every call, or has side effects | no |

## Triggers in one table

| Choice | Options |
|---|---|
| Timing | **BEFORE** (change or skip `NEW`), **AFTER** (audit, other tables), **INSTEAD OF** (views only) |
| Level | `FOR EACH ROW` (once per row) or `FOR EACH STATEMENT` (default, once per statement) |
| Variables | `NEW`, `OLD`, `TG_OP`, `TG_WHEN`, `TG_LEVEL`, `TG_TABLE_NAME`, `TG_ARGV[]` |
| Return | BEFORE ROW: `NEW` = write, `NULL` = skip the row; AFTER / STATEMENT: ignored, write `RETURN NULL` |

**RAISE levels:** `DEBUG`, `LOG`, `INFO`, `NOTICE`, `WARNING` continue; **`EXCEPTION`** stops and aborts the transaction unless caught.

## Traps to remember

- **One error aborts the whole transaction block** — every next statement fails until `ROLLBACK` (or roll back to an earlier savepoint).
- **A caught exception rolls back its own block** (hidden savepoint); work before the block stays. Entering such a block costs extra, so don't add one "just in case".
- **`WHEN others` does not catch `assert_failure`** — name it.
- **Functions can't `COMMIT`**; use a procedure called outside a transaction block for batch jobs.
- **Marking a function IMMUTABLE** when it reads tables or settings gives stale index values and wrong results.
- **`RETURNS TABLE` column names are variables** in the body — qualify table columns (`s.name`) to avoid "ambiguous" errors.
- **`now()` is the transaction start time**; `clock_timestamp()` is the real clock.
- **CTEs:** since PG 12 a CTE used once is inlined; force with `MATERIALIZED` / `NOT MATERIALIZED`.
- **`DROP TRIGGER` needs `ON table`** (names are unique per table); for a pause use `DISABLE TRIGGER`.

## Practice questions

1. In a `BEFORE INSERT ... FOR EACH ROW` trigger, what happens if the function returns `NULL`? And in an `AFTER` trigger?
<details><summary>Answer</summary>

In a BEFORE ROW trigger, returning `NULL` **skips that row**: it is not inserted, no error is raised, and later triggers for that row don't fire. In an AFTER trigger the return value is **ignored**, because the row is already written; you write `RETURN NULL` just to finish the function.
</details>

2. A block inserts row A, then has a sub-block that inserts row B and then fails with `unique_violation`, which the sub-block catches. Which rows exist after the block ends?
<details><summary>Answer</summary>

Only **A**. A sub-block with an `EXCEPTION` section runs inside a hidden savepoint. When the error is caught, everything done inside that sub-block (including B) is rolled back. Work done before the sub-block stays.
</details>

3. You want an expression index on `normalize_phone(phone)`. Creating it fails with "functions in index expression must be marked IMMUTABLE". The function only uses `regexp_replace`. What do you do, and when would doing that be wrong?
<details><summary>Answer</summary>

Mark it `IMMUTABLE` (`ALTER FUNCTION normalize_phone(text) IMMUTABLE;`), since its result depends only on its input. It would be **wrong** if the function read a table, a setting (like a time zone) or anything else that can change – then the index would hold stale values and give wrong results. Such a function is STABLE or VOLATILE.
</details>

4. Function or procedure? (a) compute a student's grade inside a `SELECT`; (b) archive last year's rows 10,000 at a time, committing after each batch; (c) return all toppers of a city as rows.
<details><summary>Answer</summary>

(a) **Function** – it returns a value used inside a query.
(b) **Procedure** – only procedures can `COMMIT` inside their body.
(c) **Function** with `RETURNS TABLE (...)` or `RETURNS SETOF`, called in `FROM`.
</details>

### One line to remember
PL/pgSQL code lives in blocks (`DECLARE / BEGIN / EXCEPTION / END`) with variables and constants; functions return values while procedures can commit; CTEs name steps of a query; transactions are all-or-nothing; triggers call a function on table events (`NEW`, `OLD`, `TG_OP`); `RAISE`, `EXCEPTION WHEN` and `ASSERT` handle messages and errors.
