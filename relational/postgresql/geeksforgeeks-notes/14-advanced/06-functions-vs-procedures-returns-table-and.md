# Functions vs Procedures, RETURNS TABLE and Volatility (my addition)
> Part of **Advanced PostgreSQL** (GeeksforGeeks PostgreSQL tutorial, section 14). Notes are in my own words.

This whole topic is (my addition); the procedure page above only covers procedures.

## A simple function
```sql
DROP FUNCTION IF EXISTS grade_of(int);
CREATE FUNCTION grade_of(marks int) RETURNS text
LANGUAGE plpgsql
AS $$
BEGIN
  IF marks >= 90 THEN RETURN 'A';
  ELSIF marks >= 75 THEN RETURN 'B';
  ELSIF marks >= 50 THEN RETURN 'C';
  ELSE RETURN 'F';
  END IF;
END;
$$;

SELECT m AS marks, grade_of(m) FROM unnest(ARRAY[95, 80, 50, 31]) AS m;
--  marks | grade_of
-- -------+----------
--     95 | A
--     80 | B
--     50 | C
--     31 | F
```

A one-line function can be written in plain SQL (`LANGUAGE sql`). Since PG 14 you can even skip the quotes with `RETURN expr` (SQL-standard body):

```sql
DROP FUNCTION IF EXISTS with_gst(numeric);
CREATE FUNCTION with_gst(price numeric) RETURNS numeric
LANGUAGE sql IMMUTABLE
RETURN round(price * 1.18, 2);

SELECT with_gst(999);
--  with_gst
-- ----------
--   1178.82
```

## Function vs procedure
| Point | FUNCTION | PROCEDURE |
|---|---|---|
| Run with | `SELECT f(...)` (or inside any expression) | `CALL p(...)` |
| Returns a value | **yes** – a scalar, a row, or a set of rows | no (only `INOUT`/`OUT` params, as one row) |
| Use inside `SELECT`, `WHERE`, index, `CHECK` | yes | **no** |
| `COMMIT` / `ROLLBACK` inside | **no** – always runs inside the caller's transaction | **yes** (when called outside a transaction block) |
| Can be a trigger function | yes (`RETURNS trigger`) | no |
| Volatility labels (IMMUTABLE/STABLE/VOLATILE) | yes | no |
| Added in | always there | PostgreSQL 11 |

Rule of thumb: **need a value → function. Need to control transactions or "just do a job" → procedure.**

## Returning many rows: RETURNS TABLE and RETURNS SETOF
- `RETURNS TABLE (col type, ...)` – the function returns **rows with those columns**. You call it in `FROM` like a table.
- `RETURNS SETOF some_table` – returns rows shaped like an existing table.
- Inside PL/pgSQL, add rows with **`RETURN QUERY select...`** or **`RETURN NEXT`**.
- Careful: the `RETURNS TABLE` column names are also variables inside the body, so qualify table columns (`s.name`) to avoid "ambiguous" errors.

```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (id int PRIMARY KEY, name text, city text, marks int);
INSERT INTO students VALUES (1,'Asha','Pune',88),(2,'Ravi','Delhi',72),(3,'Karan','Pune',91),(4,'Neha','Delhi',95);

DROP FUNCTION IF EXISTS toppers(text, int);
CREATE FUNCTION toppers(p_city text, p_min int)
RETURNS TABLE (student text, score int, rank_in_city bigint)
LANGUAGE plpgsql STABLE
AS $$
BEGIN
  RETURN QUERY
  SELECT s.name, s.marks, rank() OVER (ORDER BY s.marks DESC)
  FROM students s
  WHERE s.city = p_city AND s.marks >= p_min;
END;
$$;

SELECT * FROM toppers('Pune', 80);
--  student | score | rank_in_city
-- ---------+-------+--------------
--  Karan   |    91 |            1
--  Asha    |    88 |            2

DROP FUNCTION IF EXISTS pune_students();
CREATE FUNCTION pune_students() RETURNS SETOF students
LANGUAGE sql STABLE
AS $$ SELECT * FROM students WHERE city = 'Pune' ORDER BY id $$;

SELECT name, marks FROM pune_students();
--  name  | marks
-- -------+-------
--  Asha  |    88
--  Karan |    91
```

## OUT parameters
A function with `OUT` parameters returns one row with those columns – a light alternative to `RETURNS TABLE` when there is only one row.

```sql
DROP FUNCTION IF EXISTS mark_stats(int[]);
CREATE FUNCTION mark_stats(m int[], OUT lowest int, OUT highest int, OUT average numeric)
LANGUAGE sql IMMUTABLE
AS $$ SELECT min(x), max(x), round(avg(x), 1) FROM unnest(m) AS x $$;

SELECT * FROM mark_stats(ARRAY[72, 88, 91, 95]);
--  lowest | highest | average
-- --------+---------+---------
--      72 |      95 |    86.5
```

## Volatility: IMMUTABLE, STABLE, VOLATILE
Every function has a **volatility label**. It is a **promise to the planner** about how the result may change. The planner uses it to decide whether it can cache, pre-compute or index the call.

| Label | Promise | Can be used in an index? | Examples |
|---|---|---|---|
| **IMMUTABLE** | same inputs → **always** same output, forever. No table reads. | **yes** | `lower()`, `abs()`, `with_gst()` above |
| **STABLE** | same inputs → same output **within one statement**. May read tables, must not change them. | no | `now()`, `current_setting()`, `toppers()` above |
| **VOLATILE** (default) | can change on **every call**, or has side effects | no | `random()`, `clock_timestamp()`, `nextval()`, any function that does `INSERT`/`UPDATE` |

What happens in practice:
1. A **VOLATILE** function in `WHERE` is called **again for every row**.
2. A **STABLE** function can be evaluated once and then used for an index scan (e.g. `WHERE created_at > now() - interval '1 day'`).
3. An **IMMUTABLE** function with constant arguments is computed **at plan time**, and only IMMUTABLE functions are allowed in **expression indexes** and generated columns.
4. Wrong labels give wrong results: if you mark a function IMMUTABLE but it reads a table, cached plans and indexes can show old data. **Never lie** in the label.

```sql
SELECT count(DISTINCT random()) AS volatile_calls,
       count(DISTINCT now())    AS stable_calls
FROM generate_series(1, 5);
--  volatile_calls | stable_calls
-- ----------------+--------------
--               5 |            1
```
`random()` (VOLATILE) gave 5 different values; `now()` (STABLE) gave the same value 5 times.

Only IMMUTABLE functions are allowed in an index:
```sql
DROP TABLE IF EXISTS users_demo CASCADE;
CREATE TABLE users_demo (id int, email text);
DROP FUNCTION IF EXISTS clean_email(text);
CREATE FUNCTION clean_email(e text) RETURNS text
LANGUAGE plpgsql VOLATILE                                -- wrong label on purpose
AS $$ BEGIN RETURN lower(trim(e)); END $$;

DO $$
BEGIN
  CREATE INDEX ON users_demo (clean_email(email));
EXCEPTION WHEN others THEN
  RAISE NOTICE 'index failed: %', SQLERRM;
END
$$;
-- NOTICE:  index failed: functions in index expression must be marked IMMUTABLE

ALTER FUNCTION clean_email(text) IMMUTABLE;             -- correct label
CREATE INDEX users_demo_email_idx ON users_demo (clean_email(email));
SELECT provolatile FROM pg_proc WHERE proname = 'clean_email';
--  provolatile
-- -------------
--  i
```
`pg_proc.provolatile` stores `i` (immutable), `s` (stable) or `v` (volatile).

Small trap (found while testing): a one-line **`LANGUAGE sql`** function can be **inlined** – Postgres replaces the call with its body (`lower(trim(email))`) before checking, so the index is accepted even with the wrong label. A PL/pgSQL function is never inlined, so the label is what counts.

Two other useful labels:
- **`STRICT`** (= `RETURNS NULL ON NULL INPUT`) – if any argument is NULL, the function is not run and the result is NULL.
- **`PARALLEL SAFE`** – the function may run in parallel workers.

**In short:** functions return values and live inside queries; procedures do jobs and can commit. Label every function honestly: IMMUTABLE ⊂ STABLE ⊂ VOLATILE.

---
← [Stored Procedures](05-stored-procedures.md) | [Section overview](README.md) · [Quick view](notes.md) | [Common Table Expressions (CTE)](07-common-table-expressions.md) →
