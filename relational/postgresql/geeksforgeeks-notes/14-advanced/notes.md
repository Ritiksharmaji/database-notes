# Advanced PostgreSQL
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 14. Notes are in my own words.

Topics in this file:
1. PL/pgSQL and the `DO` block (my addition, needed for everything below)
2. Block structure
3. Variables
4. Constants
5. Stored procedures
6. Functions vs procedures, `RETURNS TABLE`, volatility (my addition)
7. Common Table Expressions (CTE)
8. Transactions
9. Triggers: creating them (my addition) and `DROP TRIGGER`
10. Errors and messages: `RAISE`, `EXCEPTION WHEN`, SQLSTATE, `GET STACKED DIAGNOSTICS`, `ASSERT`
11. Mini project: audit-log trigger system

How to read the outputs: when a block uses `RAISE NOTICE`, psql prints a line like `psql:file.sql:7: NOTICE:  hello`. In these notes I write only the part after the file name, as a comment: `-- NOTICE:  hello`. Every output was checked against a real run on PostgreSQL 17.

## ===== PL/pgSQL and the DO Block (my addition) =====
Plain SQL has no variables, no `IF`, no loops. **PL/pgSQL** is PostgreSQL's built-in **procedural language** that adds them. You use it inside:
- **anonymous blocks** (`DO $$ ... $$;`) – run once, not saved, cannot return a value
- **functions** (`CREATE FUNCTION`)
- **procedures** (`CREATE PROCEDURE`)
- **trigger functions**

The body is a **string**. Writing it with single quotes is painful (every `'` inside must be doubled), so we use **dollar quoting**: `$$ ... $$` (or with a tag, `$body$ ... $body$`). Everything between the two markers is taken as-is.

```sql
DO $$
BEGIN
  RAISE NOTICE 'It''s easy with dollar quotes';
END
$$;
-- NOTICE:  It's easy with dollar quotes
```

`DO` uses `LANGUAGE plpgsql` by default, so you don't need to write it.

**In short:** PL/pgSQL = SQL + variables + control flow. `DO $$ ... $$` runs a block once.

## ===== Block Structure =====
A **block** is the basic unit of every PL/pgSQL program. It groups **declarations**, **statements** and (optionally) **error handling**. Blocks appear in anonymous `DO` blocks, functions, procedures and triggers.

What blocks help with:
- splitting code into clear, logical sections
- declaring variables and constants that live only inside the block
- running many statements together as one unit of code
- catching run-time errors in an exception section

### Syntax
```sql
-- no-run
[ <<label>> ]
[ DECLARE
    declarations; ]
BEGIN
    statements;
[ EXCEPTION
    WHEN condition THEN
        handler_statements; ]
END [ label ];
```

| Part | Required? | What it does |
|---|---|---|
| `<<label>>` | optional | a name for the block; used to reach its variables from an inner block, or with `EXIT label` |
| `DECLARE` | optional | declares **variables**, **constants** and **cursors** |
| `BEGIN` | **yes** | starts the **executable** part |
| `EXCEPTION` | optional | handles **run-time errors** raised in the `BEGIN` part |
| `END` | **yes** | closes the block (followed by `;`) |

```
<<outer>>                 ┐
DECLARE ...               │  outer block
BEGIN                     │
   statements             │
   DECLARE ...  ┐         │
   BEGIN        │ sub-    │
     ...        │ block   │
   END;         ┘         │
EXCEPTION ...             │
END outer;                ┘
```

Note (my addition): the `BEGIN` / `END` of a block are **not** the same as the SQL `BEGIN` / `COMMIT` that start and end a transaction. A block only groups code.

### Example 1: The smallest useful block
```sql
DO $$
DECLARE
  greeting text := 'Welcome to the PostgreSQL course, Asha';
BEGIN
  RAISE NOTICE '%', greeting;
END
$$;
-- NOTICE:  Welcome to the PostgreSQL course, Asha
```
The `%` in the message is a placeholder; the next argument fills it.

### Example 2: Block with variables and a calculation
```sql
DO $$
DECLARE
  theory_marks   integer := 62;
  practical_marks integer := 27;
  total_marks    integer;
BEGIN
  total_marks := theory_marks + practical_marks;
  RAISE NOTICE 'Ravi scored % + % = %', theory_marks, practical_marks, total_marks;
END
$$;
-- NOTICE:  Ravi scored 62 + 27 = 89
```

### Example 3: Block with an exception section
```sql
DO $$
DECLARE
  total_fee   integer := 45000;
  instalments integer := 0;
BEGIN
  RAISE NOTICE 'Per instalment: %', total_fee / instalments;
EXCEPTION
  WHEN division_by_zero THEN
    RAISE NOTICE 'Cannot split the fee into 0 instalments';
END
$$;
-- NOTICE:  Cannot split the fee into 0 instalments
```
The division fails, control jumps to the `EXCEPTION` part, the matching `WHEN` runs, and the block ends **without an error**.

### Sub-blocks (my addition)
You can put a whole block inside the `BEGIN` part of another block. The inner block can have its own `DECLARE` and its own `EXCEPTION`. If the inner block catches an error, the outer block continues normally.

```sql
DO $$
BEGIN
  RAISE NOTICE 'step 1';
  BEGIN                                   -- sub-block
    PERFORM 1 / 0;
  EXCEPTION WHEN division_by_zero THEN
    RAISE NOTICE 'step 2 failed, but it was caught';
  END;
  RAISE NOTICE 'step 3 still runs';
END
$$;
-- NOTICE:  step 1
-- NOTICE:  step 2 failed, but it was caught
-- NOTICE:  step 3 still runs
```
`PERFORM` runs a query and throws away its result (in PL/pgSQL you can't write a bare `SELECT` whose result goes nowhere).

**One line to remember:** a block is `[DECLARE] BEGIN ... [EXCEPTION] END;` – only `BEGIN ... END` is required.

## ===== Variables =====
A **variable** is a named, temporary storage place inside a block. It has a **data type** and holds one value at a time. Variables let you:
- declare values and give them a start value
- keep the result of a query for later steps
- do calculations and change data step by step
- write cleaner code (a name instead of a repeated expression)

### Syntax
```sql
-- no-run
DECLARE
  variable_name [ CONSTANT ] data_type [ NOT NULL ] [ { := | = | DEFAULT } initial_value ];
```
- **variable_name** – the name you will use in the block
- **data_type** – any Postgres type: `integer`, `varchar(50)`, `numeric(10,2)`, `date`, `jsonb`, `text[]` ...
- **initial_value** – optional. If you leave it out, the variable starts as **NULL** (my addition)
- `NOT NULL` – the variable must always have a value, so you must give an initial value (my addition)
- `:=`, `=` and `DEFAULT` all mean the same in a declaration (my addition)

### Example 1: Declare and initialise
```sql
DO $$
DECLARE
  roll_no     integer       := 101;
  full_name   text          := 'Neha Sharma';
  cgpa        numeric(3,1)  := 8.7;
  joined_on   date          DEFAULT DATE '2025-07-15';
  nickname    text;                          -- no start value → NULL
BEGIN
  RAISE NOTICE 'Roll %: %, CGPA %, joined %, nickname %',
               roll_no, full_name, cgpa, joined_on, nickname;
END
$$;
-- NOTICE:  Roll 101: Neha Sharma, CGPA 8.7, joined 2025-07-15, nickname <NULL>
```
Note: a NULL argument prints as `<NULL>` in a `RAISE` message.

### Example 2: Assign a value later
Two ways to put a value into a variable after the declaration:
1. **`:=`** (or `=`) with an expression
2. **`SELECT ... INTO var`** with a query (my addition)

```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (id int PRIMARY KEY, name text, city text, marks int);
INSERT INTO students VALUES (1,'Asha','Pune',88),(2,'Ravi','Delhi',72),(3,'Karan','Pune',91);

DO $$
DECLARE
  campus_city text;
  top_marks   int;
  top_name    text;
BEGIN
  campus_city := 'Pune';                                   -- way 1
  SELECT name, marks INTO top_name, top_marks              -- way 2
  FROM students WHERE city = campus_city
  ORDER BY marks DESC LIMIT 1;
  RAISE NOTICE 'Topper in %: % (%)', campus_city, top_name, top_marks;
END
$$;
-- NOTICE:  Topper in Pune: Karan (91)
```
If the query returns **no rows**, the target variables become NULL. If it returns **more than one row**, only the first is kept. Add `STRICT` (`SELECT ... INTO STRICT`) to raise an error in both cases instead (my addition).

### Example 3: Copy a column's type with `%TYPE`
`variable table.column%TYPE` gives the variable **the same type as that column**. If the column type changes later, the code still works.

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, emp_name varchar(40), salary numeric(10,2));
INSERT INTO employees VALUES (7,'Asha',65000),(8,'Ravi',52000);

DO $$
DECLARE
  who  employees.emp_name%TYPE;      -- varchar(40)
  pay  employees.salary%TYPE;        -- numeric(10,2)
BEGIN
  SELECT emp_name, salary INTO who, pay FROM employees WHERE emp_id = 8;
  RAISE NOTICE '% earns %', who, pay;
END
$$;
-- NOTICE:  Ravi earns 52000.00
```

### `%ROWTYPE` and `RECORD` (my addition)
| Declaration | Holds | Shape known when? |
|---|---|---|
| `v employees%ROWTYPE` | one whole row of `employees` | at declare time (fixed columns) |
| `v record` | one row of **any** query | when you assign to it |

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, emp_name varchar(40), salary numeric(10,2));
INSERT INTO employees VALUES (7,'Asha',65000),(8,'Ravi',52000);

DO $$
DECLARE
  e   employees%ROWTYPE;
  r   record;
BEGIN
  SELECT * INTO e FROM employees WHERE emp_id = 7;
  RAISE NOTICE 'rowtype: % / %', e.emp_name, e.salary;

  FOR r IN SELECT emp_name, salary * 12 AS yearly FROM employees ORDER BY emp_id LOOP
    RAISE NOTICE 'record: % → %', r.emp_name, r.yearly;
  END LOOP;
END
$$;
-- NOTICE:  rowtype: Asha / 65000.00
-- NOTICE:  record: Asha → 780000.00
-- NOTICE:  record: Ravi → 624000.00
```

### Example 4: Variables in nested blocks (scope)
- A variable is visible in its own block **and all inner blocks**.
- If an inner block declares a variable with the **same name**, the inner one **hides** (shadows) the outer one.
- To reach the hidden outer one, give the outer block a **label** and write `label.variable`.

```sql
DO $$
<<outer_blk>>
DECLARE
  batch text := '2025-A';
BEGIN
  RAISE NOTICE 'outer sees: %', batch;
  DECLARE
    batch text := '2025-B';               -- same name, hides the outer one
  BEGIN
    RAISE NOTICE 'inner sees: %', batch;
    RAISE NOTICE 'inner reaches outer: %', outer_blk.batch;
  END;
  RAISE NOTICE 'back in outer: %', batch;
END outer_blk
$$;
-- NOTICE:  outer sees: 2025-A
-- NOTICE:  inner sees: 2025-B
-- NOTICE:  inner reaches outer: 2025-A
-- NOTICE:  back in outer: 2025-A
```

```
outer_blk scope:  batch = '2025-A'
  └─ inner scope:  batch = '2025-B'   (outer_blk.batch still = '2025-A')
```

**One line to remember:** declare with `name type := value`; use `%TYPE` / `%ROWTYPE` to follow the table's types; use labels to reach a shadowed outer variable.

## ===== Constants =====
A **constant** is a variable whose value is **fixed once** at declaration and **cannot be changed** later in the block. Why use one:
- the value must stay the same for the whole run
- a meaningful name (`gst_rate`) replaces a "magic number" (`0.18`)
- code is easier to read and maintain
- if the value changes in future, you edit **one place**

### Syntax
```sql
-- no-run
DECLARE
  constant_name CONSTANT data_type := value;
```
- **constant_name** – its name
- **CONSTANT** – the keyword that makes it read-only
- **data_type** – its type
- **value** – the fixed value; it is **required** (a constant without a value is an error)

### Example 1: Use a constant in a calculation
```sql
DO $$
DECLARE
  gst_rate   CONSTANT numeric := 0.18;
  course_fee numeric := 12000;
BEGIN
  RAISE NOTICE 'Fee with GST: %', course_fee * (1 + gst_rate);
END
$$;
-- NOTICE:  Fee with GST: 14160.00
```

### Example 2: Trying to change a constant
The error is found when the block is **compiled**, before any line runs.

```sql
-- no-run   (deliberate error)
DO $$
DECLARE
  gst_rate CONSTANT numeric := 0.18;
BEGIN
  gst_rate := 0.12;
END
$$;
-- ERROR:  variable "gst_rate" is declared CONSTANT
-- LINE 5:   gst_rate := 0.12;
--           ^
```

### Example 3: A constant set from the clock
The value of a constant is fixed **when the block starts** (when the declaration runs), even if it comes from a function. Below, `started_at` keeps the start time while the real clock moves on by 2 seconds.

```sql
DO $$
DECLARE
  started_at CONSTANT timestamptz := clock_timestamp();
BEGIN
  PERFORM pg_sleep(2);
  RAISE NOTICE 'clock now - started_at = % seconds',
               round(extract(epoch FROM clock_timestamp() - started_at));
END
$$;
-- NOTICE:  clock now - started_at = 2 seconds
```
If you print both timestamps, the "now" value is 2 seconds after `started_at` (exact values depend on when you run it).

`now()` vs `clock_timestamp()` (my addition):

| Function | Returns |
|---|---|
| `now()` / `CURRENT_TIMESTAMP` | the start time of the **current transaction** – the same value for every call in it |
| `clock_timestamp()` | the **real** time at the moment of the call – changes even inside one statement |

So if the example used `now()` instead of `clock_timestamp()` in the `RAISE`, the difference would be 0, because `now()` does not move inside one transaction.

**One line to remember:** `name CONSTANT type := value;` – set once, assignment later is a compile error.

## ===== Stored Procedures =====
A **stored procedure** is a named database object that holds SQL and procedural (PL/pgSQL) statements. You run it with **`CALL`**. It can take parameters, calculate values and run SQL statements. Benefits:
- reuse the same SQL logic from many places
- automate repeated tasks (month-end jobs, clean-ups)
- keep complex logic in one well-named unit inside the database

Procedures were added in **PostgreSQL 11** (my addition). Before that, only functions existed.

### Syntax
```sql
-- no-run
CREATE [ OR REPLACE ] PROCEDURE procedure_name ( [ param_name param_type, ... ] )
LANGUAGE plpgsql
AS $$
BEGIN
  -- statements
END;
$$;

CALL procedure_name( arguments );
```
- **procedure_name** – the name
- **parameters** – optional inputs (`IN` by default; `INOUT` and, since PG 14, `OUT` are allowed too – my addition)
- **LANGUAGE plpgsql** – the language of the body (`sql` also works)
- **CALL** – the statement that executes it
- **OR REPLACE** – change the body of an existing procedure without dropping it

### Example 1 and 2: A procedure with no parameters, then CALL it
```sql
DROP PROCEDURE IF EXISTS greet_batch();
CREATE OR REPLACE PROCEDURE greet_batch()
LANGUAGE plpgsql
AS $$
BEGIN
  RAISE NOTICE 'Hello, batch 2025! Classes start Monday.';
END;
$$;

CALL greet_batch();
-- NOTICE:  Hello, batch 2025! Classes start Monday.
```

### Example 3: A procedure with parameters
```sql
DROP PROCEDURE IF EXISTS add_marks(int, int);
CREATE PROCEDURE add_marks(theory int, practical int)
LANGUAGE plpgsql
AS $$
BEGIN
  RAISE NOTICE 'Total = %', theory + practical;
END;
$$;

CALL add_marks(58, 30);
-- NOTICE:  Total = 88
```

### A procedure that changes data, with INOUT (my addition)
A procedure does not "return" a value, but an `INOUT` parameter is sent back to the caller as a one-row result.

```sql
DROP TABLE IF EXISTS accounts CASCADE;
CREATE TABLE accounts (id int PRIMARY KEY, holder text, balance numeric(10,2) CHECK (balance >= 0));
INSERT INTO accounts VALUES (1,'Asha',5000),(2,'Ravi',1200);

DROP PROCEDURE IF EXISTS transfer(int, int, numeric, numeric);
CREATE PROCEDURE transfer(from_id int, to_id int, amount numeric, INOUT new_from_balance numeric DEFAULT NULL)
LANGUAGE plpgsql
AS $$
BEGIN
  UPDATE accounts SET balance = balance - amount WHERE id = from_id
  RETURNING balance INTO new_from_balance;
  UPDATE accounts SET balance = balance + amount WHERE id = to_id;
END;
$$;

CALL transfer(1, 2, 750);
--  new_from_balance
-- ------------------
--           4250.00

SELECT * FROM accounts ORDER BY id;
--  id | holder | balance
-- ----+--------+---------
--   1 | Asha   | 4250.00
--   2 | Ravi   | 1950.00
```

### COMMIT inside a procedure (my addition)
The big thing a procedure can do and a function cannot: **`COMMIT` / `ROLLBACK` inside its body** (when it is called with `CALL` outside an explicit transaction block). Good for long batch jobs that should save progress in pieces.

```sql
DROP TABLE IF EXISTS batch_log CASCADE;
CREATE TABLE batch_log (step int, note text);

DROP PROCEDURE IF EXISTS load_in_steps();
CREATE PROCEDURE load_in_steps()
LANGUAGE plpgsql
AS $$
BEGIN
  FOR i IN 1..3 LOOP
    INSERT INTO batch_log VALUES (i, 'saved');
    IF i = 3 THEN
      ROLLBACK;            -- undo only the last step
    ELSE
      COMMIT;              -- make steps 1 and 2 permanent
    END IF;
  END LOOP;
END;
$$;

CALL load_in_steps();
SELECT * FROM batch_log ORDER BY step;
--  step | note
-- ------+-------
--     1 | saved
--     2 | saved
```

### Managing procedures (my addition)
```sql
DROP PROCEDURE IF EXISTS say_hi(text);
CREATE PROCEDURE say_hi(who text) LANGUAGE plpgsql AS $$ BEGIN RAISE NOTICE 'hi %', who; END $$;

SELECT p.proname, p.prokind, pg_get_function_identity_arguments(p.oid) AS args
FROM pg_proc p WHERE p.proname = 'say_hi';
--  proname | prokind |    args
-- ---------+---------+-------------
--  say_hi  | p       | IN who text

DROP PROCEDURE say_hi(text);
```
- In psql, `\df` lists functions **and** procedures; the "Type" column says `func` or `proc`. `\sf name` shows the source.
- `prokind` in `pg_proc`: `f` = function, `p` = procedure, `a` = aggregate, `w` = window function.
- Because names can be overloaded, `DROP` needs the **argument types** when there is more than one version.

**One line to remember:** `CREATE PROCEDURE ... LANGUAGE plpgsql AS $$ ... $$;` then `CALL name(args);` – procedures can COMMIT, functions cannot.

## ===== Functions vs Procedures, RETURNS TABLE and Volatility (my addition) =====
This whole topic is (my addition); the procedure page above only covers procedures.

### A simple function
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

### Function vs procedure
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

### Returning many rows: RETURNS TABLE and RETURNS SETOF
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

### OUT parameters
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

### Volatility: IMMUTABLE, STABLE, VOLATILE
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

## ===== Common Table Expressions (CTE) =====
A **CTE** is a **named, temporary result set** written with the **`WITH`** clause in front of a query. It lives **only while that one query runs**. You can think of it as a "view that exists for one statement". Benefits:
- breaks a big query into small, readable, named steps
- the same intermediate result can be used more than once in the main query
- organises several steps of work in a clear order

### Syntax
```sql
-- no-run
WITH cte_name [ (column1, column2, ...) ] AS (
    SELECT ...                 -- the CTE query
)
SELECT ... FROM cte_name ...;  -- the main query uses it like a table
```
- **WITH** – starts the CTE list
- **cte_name** – the name of the temporary result
- **(column list)** – optional new names for its columns
- **AS ( ... )** – the query that fills it
- **main query** – reads the CTE as if it were a normal table

### Example table
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, name text, dept text, salary int);
INSERT INTO staff VALUES
 (1,'Asha','Finance',72000),(2,'Ravi','IT',85000),(3,'Neha','Finance',64000),
 (4,'Karan','IT',91000),(5,'Meera','Sales',48000),(6,'Arjun','Sales',53000);
SELECT * FROM staff ORDER BY id;
--  id | name  |  dept   | salary
-- ----+-------+---------+--------
--   1 | Asha  | Finance |  72000
--   2 | Ravi  | IT      |  85000
--   3 | Neha  | Finance |  64000
--   4 | Karan | IT      |  91000
--   5 | Meera | Sales   |  48000
--   6 | Arjun | Sales   |  53000
```

### Example 1: Basic CTE
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, name text, dept text, salary int);
INSERT INTO staff VALUES
 (1,'Asha','Finance',72000),(2,'Ravi','IT',85000),(3,'Neha','Finance',64000),
 (4,'Karan','IT',91000),(5,'Meera','Sales',48000),(6,'Arjun','Sales',53000);

WITH it_team AS (
  SELECT name, salary FROM staff WHERE dept = 'IT'
)
SELECT * FROM it_team ORDER BY salary DESC;
--  name  | salary
-- -------+--------
--  Karan |  91000
--  Ravi  |  85000
```

### Example 2: CTE with aggregation
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, name text, dept text, salary int);
INSERT INTO staff VALUES
 (1,'Asha','Finance',72000),(2,'Ravi','IT',85000),(3,'Neha','Finance',64000),
 (4,'Karan','IT',91000),(5,'Meera','Sales',48000),(6,'Arjun','Sales',53000);

WITH dept_avg (dept, avg_salary) AS (
  SELECT dept, round(avg(salary)) FROM staff GROUP BY dept
)
SELECT s.name, s.dept, s.salary, d.avg_salary
FROM staff s JOIN dept_avg d USING (dept)
WHERE s.salary > d.avg_salary
ORDER BY s.dept;
--  name  |  dept   | salary | avg_salary
-- -------+---------+--------+------------
--  Asha  | Finance |  72000 |      68000
--  Karan | IT      |  91000 |      88000
--  Arjun | Sales   |  53000 |      50500
```
The CTE computes each department's average once; the main query finds people above their own department's average.

### Example 3: Several CTEs in one query
Separate CTEs with **commas**. A later CTE may read an earlier one.

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, name text, dept text, salary int);
INSERT INTO staff VALUES
 (1,'Asha','Finance',72000),(2,'Ravi','IT',85000),(3,'Neha','Finance',64000),
 (4,'Karan','IT',91000),(5,'Meera','Sales',48000),(6,'Arjun','Sales',53000);

WITH highest AS (SELECT max(salary) AS top FROM staff),
     lowest  AS (SELECT min(salary) AS bottom FROM staff),
     spread  AS (SELECT top - bottom AS gap FROM highest, lowest)
SELECT (SELECT top FROM highest)    AS max_salary,
       (SELECT bottom FROM lowest)  AS min_salary,
       (SELECT gap FROM spread)     AS gap;
--  max_salary | min_salary |  gap
-- ------------+------------+-------
--       91000 |      48000 | 43000
```

### Recursive CTE (my addition)
`WITH RECURSIVE` lets a CTE **refer to itself**. It has two parts joined by `UNION ALL`:
1. **anchor** – the starting rows
2. **recursive part** – reads the rows produced in the last round and makes new ones; it stops when a round gives no rows

```sql
DROP TABLE IF EXISTS org CASCADE;
CREATE TABLE org (id int PRIMARY KEY, name text, manager_id int REFERENCES org);
INSERT INTO org VALUES (1,'Asha',NULL),(2,'Ravi',1),(3,'Neha',1),(4,'Karan',2),(5,'Meera',4);

WITH RECURSIVE chain AS (
  SELECT id, name, 1 AS level, name::text AS path FROM org WHERE manager_id IS NULL   -- anchor
  UNION ALL
  SELECT o.id, o.name, c.level + 1, c.path || ' > ' || o.name                          -- recursive part
  FROM org o JOIN chain c ON o.manager_id = c.id
)
SELECT level, path FROM chain ORDER BY path;
--  level |           path
-- -------+---------------------------
--      1 | Asha
--      2 | Asha > Neha
--      2 | Asha > Ravi
--      3 | Asha > Ravi > Karan
--      4 | Asha > Ravi > Karan > Meera
```

### Data-modifying CTE (my addition)
In Postgres a CTE can hold an `INSERT`, `UPDATE` or `DELETE` with `RETURNING`. Example: move old rows to an archive in **one statement**.

```sql
DROP TABLE IF EXISTS orders, orders_archive CASCADE;
CREATE TABLE orders (id int PRIMARY KEY, customer text, placed date);
CREATE TABLE orders_archive (LIKE orders);
INSERT INTO orders VALUES (1,'Asha','2024-01-10'),(2,'Ravi','2025-06-01'),(3,'Neha','2023-11-20');

WITH moved AS (
  DELETE FROM orders WHERE placed < DATE '2025-01-01' RETURNING *
)
INSERT INTO orders_archive SELECT * FROM moved;

SELECT 'live' AS t, id FROM orders UNION ALL SELECT 'archive', id FROM orders_archive ORDER BY 1, 2;
--     t    | id
-- ---------+----
--  archive |  1
--  archive |  3
--  live    |  2
```

### MATERIALIZED / NOT MATERIALIZED (my addition)
Since PG 12, a simple CTE that is used **once** is **inlined** into the main query (the planner can push filters into it). A CTE used **twice or more** is computed once and stored (**materialized**). You can force either way:

```sql
-- no-run
WITH big AS MATERIALIZED     (SELECT ...)  -- compute once, keep the result (an "optimisation fence")
WITH big AS NOT MATERIALIZED (SELECT ...)  -- always inline it
```

**One line to remember:** `WITH name AS (query) SELECT ... FROM name;` – a CTE is a temporary named result for one statement; `RECURSIVE` walks trees.

See also: [SQL WITH clause notes](../../../sql/geeksforgeeks-notes/06-sql-clauses/notes.md)

## ===== Transactions =====
A **transaction** groups one or more SQL statements into **one unit of work**: either **all** of them take effect, or **none** do.
- several statements run as one unit
- changes are saved only when everything succeeds; on an error they are rolled back
- this keeps the data reliable and consistent

### ACID properties
| Property | Meaning | Bank example (₹500 from Asha to Ravi) |
|---|---|---|
| **Atomicity** | all steps happen, or none | never "Asha debited but Ravi not credited" |
| **Consistency** | the data moves from one valid state to another; all rules (constraints) hold | `balance >= 0` is never broken |
| **Isolation** | running transactions don't disturb each other | another session doesn't see the half-done transfer |
| **Durability** | once committed, the change survives a crash | it's written to the WAL on disk before `COMMIT` returns |

### Transaction control commands
| Command | Job |
|---|---|
| `BEGIN` / `BEGIN TRANSACTION` / `START TRANSACTION` | start a transaction |
| `COMMIT` (or `END`) | save all changes permanently |
| `ROLLBACK` | cancel all changes of the transaction |
| `SAVEPOINT name` | set a checkpoint inside the transaction |
| `ROLLBACK TO SAVEPOINT name` | undo only the work after that checkpoint |
| `RELEASE SAVEPOINT name` | forget the checkpoint (its work stays) |

```
BEGIN ── stmt ── stmt ── SAVEPOINT s1 ── stmt ── stmt ──┬── COMMIT   → all saved
                                                        ├── ROLLBACK TO s1 → work after s1 undone, still in txn
                                                        └── ROLLBACK → everything undone
```

### BEGIN
`BEGIN` opens a transaction. Every statement after it belongs to it until `COMMIT` or `ROLLBACK`. `BEGIN` and `BEGIN TRANSACTION` are the same.

```sql
DROP TABLE IF EXISTS wallet CASCADE;
CREATE TABLE wallet (owner text PRIMARY KEY, balance int CHECK (balance >= 0));
INSERT INTO wallet VALUES ('Asha',1000),('Ravi',300);

BEGIN TRANSACTION;
UPDATE wallet SET balance = balance - 500 WHERE owner = 'Asha';
UPDATE wallet SET balance = balance + 500 WHERE owner = 'Ravi';
COMMIT;

SELECT * FROM wallet ORDER BY owner;
--  owner | balance
-- -------+---------
--  Asha  |     500
--  Ravi  |     800
```

### COMMIT
`COMMIT` makes the transaction's changes **permanent** and **visible to other sessions**. Before `COMMIT`, other sessions cannot see them.

```sql
DROP TABLE IF EXISTS wallet CASCADE;
CREATE TABLE wallet (owner text PRIMARY KEY, balance int CHECK (balance >= 0));

BEGIN;
INSERT INTO wallet VALUES ('Neha', 2000);
COMMIT;

SELECT * FROM wallet;
--  owner | balance
-- -------+---------
--  Neha  |    2000
```

```
Session A                          Session B
BEGIN;
INSERT ('Neha',2000);
                                   SELECT * FROM wallet;   → 0 rows (not committed yet)
COMMIT;
                                   SELECT * FROM wallet;   → Neha | 2000
```

### ROLLBACK
`ROLLBACK` throws away everything done since `BEGIN`.

```sql
DROP TABLE IF EXISTS wallet CASCADE;
CREATE TABLE wallet (owner text PRIMARY KEY, balance int CHECK (balance >= 0));
INSERT INTO wallet VALUES ('Karan',900);

BEGIN;
UPDATE wallet SET balance = 0 WHERE owner = 'Karan';
ROLLBACK;

SELECT * FROM wallet;
--  owner | balance
-- -------+---------
--  Karan |     900
```

### SAVEPOINT, ROLLBACK TO SAVEPOINT, RELEASE SAVEPOINT
- `SAVEPOINT name` – mark a point you may come back to.
- `ROLLBACK TO SAVEPOINT name` – undo work **after** that point. Work **before** it stays, and the transaction is **still open**.
- `RELEASE SAVEPOINT name` – remove the mark. You can no longer roll back to it, but its work is kept (it is saved when the transaction commits).

```sql
DROP TABLE IF EXISTS wallet CASCADE;
CREATE TABLE wallet (owner text PRIMARY KEY, balance int CHECK (balance >= 0));
INSERT INTO wallet VALUES ('Asha',1000),('Ravi',300),('Meera',100);

BEGIN;
UPDATE wallet SET balance = balance + 100 WHERE owner = 'Asha';    -- kept
SAVEPOINT bonus_done;
UPDATE wallet SET balance = balance - 300 WHERE owner = 'Ravi';    -- will be undone
ROLLBACK TO SAVEPOINT bonus_done;
UPDATE wallet SET balance = balance + 50 WHERE owner = 'Meera';    -- kept
SAVEPOINT meera_done;
RELEASE SAVEPOINT meera_done;                                      -- mark removed, work stays
COMMIT;

SELECT * FROM wallet ORDER BY owner;
--  owner | balance
-- -------+---------
--  Asha  |    1100
--  Meera |     150
--  Ravi  |     300
```

### Types of transactions
| Type | What it is |
|---|---|
| **Read** transaction | only reads data (`SELECT`) |
| **Write** transaction | changes data (`INSERT`, `UPDATE`, `DELETE`) |
| **Implicit** (autocommit) | no `BEGIN` given → every single statement is its own transaction and commits by itself. This is psql's default. |
| **Explicit** | you control it with `BEGIN` ... `COMMIT` / `ROLLBACK` |

You can also say what kind you want: `BEGIN READ ONLY;` refuses any write inside it (my addition).

### An error aborts the transaction (my addition)
In Postgres, after **any** error inside a transaction block, the whole transaction is **aborted**: every next statement fails until you `ROLLBACK` (or roll back to a savepoint made before the error).

```sql
-- no-run   (session log typed by hand)
BEGIN;
INSERT INTO wallet VALUES ('Asha', -5);
-- ERROR:  new row for relation "wallet" violates check constraint "wallet_balance_check"
-- DETAIL:  Failing row contains (Asha, -5).
SELECT 1;
-- ERROR:  current transaction is aborted, commands ignored until end of transaction block
ROLLBACK;
```
Savepoints save you here: roll back to a savepoint taken before the bad statement and continue.

### Isolation levels (my addition)
Set them with `BEGIN ISOLATION LEVEL ...;` or `SET TRANSACTION ISOLATION LEVEL ...;` as the first statement.

| Level | Dirty read | Non-repeatable read | Phantom read | Serialization anomaly |
|---|---|---|---|---|
| Read Uncommitted (acts as Read Committed in PG) | no | possible | possible | possible |
| **Read Committed** (default) | no | possible | possible | possible |
| Repeatable Read | no | no | no (in PG) | possible |
| Serializable | no | no | no | no |

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SHOW transaction_isolation;
--  transaction_isolation
-- -----------------------
--  repeatable read
COMMIT;
```
Under Repeatable Read and Serializable, a conflicting transaction can fail with SQLSTATE `40001` (serialization failure). The app should then **retry** the whole transaction.

### Best practices
1. Keep transactions **short**: locks are held until the end.
2. Check every step worked before `COMMIT`.
3. On an error, `ROLLBACK` and start again (or retry).
4. Use `SAVEPOINT` when only a part may need undoing.
5. Avoid long-running and idle-in-transaction sessions; they block `VACUUM` and other users (my addition: set `idle_in_transaction_session_timeout`).

**One line to remember:** `BEGIN; ... COMMIT;` – all or nothing; savepoints let you undo just a part; any error aborts the whole block until `ROLLBACK`.

See also: [SQL transactions notes](../../../sql/geeksforgeeks-notes/14-miscellaneous/notes.md)

## ===== Triggers: Creating Them (my addition) =====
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

### CREATE TRIGGER syntax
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

### BEFORE / AFTER / INSTEAD OF
| Timing | Fires | Typical use |
|---|---|---|
| **BEFORE** | before the row is written | validate or **change** `NEW` (fill `updated_at`, lower-case email), or **skip** the row |
| **AFTER** | after the row is written (constraints already checked) | audit logs, update other tables – you see the final row |
| **INSTEAD OF** | instead of the action; **only on views**, row-level only | make a complex view "updatable" |

### ROW vs STATEMENT
| Level | Fires | Number of calls for `UPDATE ... ` touching 1000 rows |
|---|---|---|
| `FOR EACH ROW` | once **per affected row** | 1000 |
| `FOR EACH STATEMENT` (default) | once **per statement**, even if 0 rows changed | 1 |

### Special variables inside a trigger function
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

### What the function must return
| Trigger kind | Return | Effect |
|---|---|---|
| BEFORE, ROW | `NEW` (maybe changed) | that row is written |
| BEFORE, ROW | `NULL` | **this row is silently skipped**, later triggers don't fire |
| BEFORE DELETE, ROW | `OLD` | delete goes ahead (`NULL` cancels it) |
| AFTER (any) / STATEMENT (any) | ignored – write `RETURN NULL` | – |

### Example: BEFORE ROW trigger that cleans and stamps data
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

### Example: returning NULL skips a row, WHEN limits firing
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

### Example: ROW vs STATEMENT, and TG_OP / TG_LEVEL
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

### Useful extras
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

## ===== DROP TRIGGER =====
Triggers are callbacks that run a function automatically on `INSERT`, `UPDATE` or `DELETE`. When you no longer want that behaviour, **`DROP TRIGGER`** removes the trigger from its table, so the function stops being called automatically. (The **function itself is not dropped** – my addition; drop it separately with `DROP FUNCTION`.)

### Syntax
```sql
-- no-run
DROP TRIGGER [ IF EXISTS ] trigger_name ON table_name [ CASCADE | RESTRICT ];
```
| Part | Meaning |
|---|---|
| **trigger_name** | name of the trigger to remove |
| **IF EXISTS** | if the trigger is not there, give a **NOTICE** instead of an **ERROR** |
| **ON table_name** | the table it belongs to (add the schema if needed: `hr.staff`). Required, because trigger names are unique only **per table** (my addition) |
| **CASCADE** | also drop objects that depend on the trigger, and objects depending on those |
| **RESTRICT** | refuse to drop if anything depends on it. **This is the default.** |

### Worked example
**Step 1 – create the trigger function.** It checks that a new member's username is present and at least 8 characters long.

**Step 2 – create the trigger** on the table: `BEFORE INSERT OR UPDATE`, `FOR EACH ROW`.

**Step 3 – drop the trigger.** After that, short usernames are accepted again.

```sql
DROP TABLE IF EXISTS club_members CASCADE;
CREATE TABLE club_members (id int PRIMARY KEY, username text);

-- Step 1: trigger function
DROP FUNCTION IF EXISTS check_username() CASCADE;
CREATE FUNCTION check_username() RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
  IF NEW.username IS NULL THEN
    RAISE EXCEPTION 'username cannot be empty';
  END IF;
  IF length(NEW.username) < 8 THEN
    RAISE EXCEPTION 'username "%" is shorter than 8 characters', NEW.username;
  END IF;
  RETURN NEW;
END;
$$;

-- Step 2: trigger
CREATE TRIGGER username_check
  BEFORE INSERT OR UPDATE ON club_members
  FOR EACH ROW EXECUTE FUNCTION check_username();

INSERT INTO club_members VALUES (1, 'asha_iyer');            -- 9 chars: OK
DO $$
BEGIN
  INSERT INTO club_members VALUES (2, 'ravi');
EXCEPTION WHEN raise_exception THEN
  RAISE NOTICE 'blocked: %', SQLERRM;
END $$;
-- NOTICE:  blocked: username "ravi" is shorter than 8 characters

-- Step 3: drop the trigger
DROP TRIGGER IF EXISTS username_check ON club_members;
INSERT INTO club_members VALUES (2, 'ravi');                  -- now allowed

DROP TRIGGER IF EXISTS username_check ON club_members;        -- already gone
-- NOTICE:  trigger "username_check" for relation "club_members" does not exist, skipping

SELECT * FROM club_members ORDER BY id;
--  id | username
-- ----+-----------
--   1 | asha_iyer
--   2 | ravi
```

Without `IF EXISTS`, dropping a missing trigger is an error:
```sql
-- no-run   (deliberate error, output from a real run)
DROP TRIGGER username_check ON club_members;
-- ERROR:  trigger "username_check" for table "club_members" does not exist
```

### Important points
- `DROP TRIGGER` removes **one trigger from one table**.
- Be careful with **`CASCADE`** – it can remove more objects than you expect.
- **`IF EXISTS`** makes deployment and clean-up scripts safe to run twice.
- It is common during **development and testing**: drop and re-create a trigger to change its behaviour, before the change goes to production.
- To stop a trigger only for a while (e.g. during a bulk load), prefer `ALTER TABLE ... DISABLE TRIGGER` – the definition stays (my addition).
- Dropping the **table** also drops all its triggers (my addition).

**One line to remember:** `DROP TRIGGER IF EXISTS name ON table;` – the table name is required, the function stays, `RESTRICT` is the default.

## ===== Errors and Messages =====
PL/pgSQL can **send messages** while it runs (for debugging and information) and **raise errors** that stop execution. Knowing them helps you:
- find and fix problems in SQL and PL/pgSQL code
- print useful information while code runs
- debug functions, procedures and `DO` blocks
- handle errors properly so the code is reliable

### RAISE syntax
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

### The RAISE levels
| Level | Stops the code? | Shown to the client by default? | Use |
|---|---|---|---|
| `DEBUG` | no | no (only if `client_min_messages = debug`) | detailed tracing |
| `LOG` | no | no – goes to the **server log** | things the DBA should see |
| `INFO` | no | **always** sent to the client | information you always want shown |
| **`NOTICE`** | no | yes (default `client_min_messages` is `notice`) | normal progress messages |
| **`WARNING`** | no | yes | something looks wrong but work continues |
| **`EXCEPTION`** | **yes** – raises an error, the transaction is aborted unless caught | yes, as `ERROR` | stop on bad data |

(`DEBUG`, `LOG`, `INFO` rows are my addition.)

### Example 1: a NOTICE (execution continues)
```sql
DO $$
BEGIN
  RAISE NOTICE 'Loading results for semester %', 3;
  RAISE NOTICE 'Done';
END $$;
-- NOTICE:  Loading results for semester 3
-- NOTICE:  Done
```

### Example 2: a WARNING (execution continues)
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

### Example 3: an EXCEPTION (execution stops)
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

### RAISE with USING: DETAIL, HINT, ERRCODE (my addition)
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

### Catching errors: EXCEPTION WHEN (my addition)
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

### Common SQLSTATE codes (my addition)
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

### GET STACKED DIAGNOSTICS (my addition)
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

### Catch, log, re-raise (my addition)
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

### ASSERT (my addition)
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

### Which messages reach you: client_min_messages (my addition)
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

## ===== Mini project: Audit-log trigger system =====
This whole project is (my addition). Goal: **one generic trigger function** that records every `INSERT`, `UPDATE` and `DELETE` on any table it is attached to, with who did it, the old and new row as `jsonb`, and the list of changed columns.

```
 students ─┐                     ┌──────────────────────────────┐
           ├─ AFTER ROW trigger ─►  audit.log                   │
 fees    ──┘   audit.capture()   │  id, table_name, op,         │
                                 │  row_pk, old_row, new_row,   │
                                 │  changed_cols, changed_by,   │
                                 │  changed_at                  │
                                 └──────────────────────────────┘
```

Design choices:
1. `AFTER ... FOR EACH ROW` – we log the **final** row, after constraints passed.
2. `to_jsonb(OLD)` / `to_jsonb(NEW)` – works for any table shape.
3. The primary-key column name is passed as a **trigger argument** (`TG_ARGV[0]`).
4. Updates that change nothing are **not** logged (`WHEN (OLD IS DISTINCT FROM NEW)`).
5. A `SECURITY DEFINER` function would let normal users write to the log without direct rights – noted, but kept simple here.

```sql
DROP SCHEMA IF EXISTS audit CASCADE;
DROP TABLE IF EXISTS students, fees CASCADE;
CREATE SCHEMA audit;

CREATE TABLE audit.log (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  table_name   text        NOT NULL,
  op           text        NOT NULL CHECK (op IN ('INSERT','UPDATE','DELETE')),
  row_pk       text,
  old_row      jsonb,
  new_row      jsonb,
  changed_cols text[],
  changed_by   text        NOT NULL DEFAULT current_user,
  changed_at   timestamptz NOT NULL DEFAULT now()
);

CREATE FUNCTION audit.capture() RETURNS trigger
LANGUAGE plpgsql
AS $$
DECLARE
  pk_col  text  := TG_ARGV[0];
  o       jsonb := CASE WHEN TG_OP <> 'INSERT' THEN to_jsonb(OLD) END;
  n       jsonb := CASE WHEN TG_OP <> 'DELETE' THEN to_jsonb(NEW) END;
  diff    text[];
BEGIN
  IF TG_OP = 'UPDATE' THEN
    SELECT array_agg(k ORDER BY k) INTO diff
    FROM jsonb_object_keys(n) AS k
    WHERE n -> k IS DISTINCT FROM o -> k;
  END IF;

  INSERT INTO audit.log (table_name, op, row_pk, old_row, new_row, changed_cols)
  VALUES (TG_TABLE_SCHEMA || '.' || TG_TABLE_NAME, TG_OP,
          coalesce(n, o) ->> pk_col, o, n, diff);
  RETURN NULL;                                   -- AFTER trigger: value ignored
END;
$$;

CREATE TABLE students (roll int PRIMARY KEY, name text, city text, cgpa numeric(3,1));
CREATE TABLE fees     (receipt int PRIMARY KEY, roll int REFERENCES students, amount int, paid boolean);

CREATE TRIGGER students_audit_iud
  AFTER INSERT OR DELETE ON students
  FOR EACH ROW EXECUTE FUNCTION audit.capture('roll');
CREATE TRIGGER students_audit_u
  AFTER UPDATE ON students
  FOR EACH ROW WHEN (OLD IS DISTINCT FROM NEW) EXECUTE FUNCTION audit.capture('roll');
CREATE TRIGGER fees_audit
  AFTER INSERT OR UPDATE OR DELETE ON fees
  FOR EACH ROW EXECUTE FUNCTION audit.capture('receipt');

-- Some activity
INSERT INTO students VALUES (1,'Asha','Pune',8.4),(2,'Ravi','Delhi',7.1),(3,'Neha','Pune',9.0);
INSERT INTO fees VALUES (501,1,45000,false),(502,2,45000,true);
UPDATE students SET cgpa = 8.6 WHERE roll = 1;
UPDATE students SET city = 'Mumbai', cgpa = 7.4 WHERE roll = 2;
UPDATE students SET city = 'Pune' WHERE roll = 3;          -- no real change → not logged
UPDATE fees SET paid = true WHERE receipt = 501;
DELETE FROM students WHERE roll = 3;

-- Q1: full trail, oldest first
SELECT id, table_name, op, row_pk, changed_cols FROM audit.log ORDER BY id;
--  id |   table_name    |   op   | row_pk | changed_cols
-- ----+-----------------+--------+--------+--------------
--   1 | public.students | INSERT | 1      |
--   2 | public.students | INSERT | 2      |
--   3 | public.students | INSERT | 3      |
--   4 | public.fees     | INSERT | 501    |
--   5 | public.fees     | INSERT | 502    |
--   6 | public.students | UPDATE | 1      | {cgpa}
--   7 | public.students | UPDATE | 2      | {cgpa,city}
--   8 | public.fees     | UPDATE | 501    | {paid}
--   9 | public.students | DELETE | 3      |

-- Q2: count of changes per table and operation
SELECT table_name, op, count(*) FROM audit.log GROUP BY 1, 2 ORDER BY 1, 2;
--    table_name    |   op   | count
-- -----------------+--------+-------
--  public.fees     | INSERT |     2
--  public.fees     | UPDATE |     1
--  public.students | DELETE |     1
--  public.students | INSERT |     3
--  public.students | UPDATE |     2

-- Q3: old → new value for every changed column (one row per column)
SELECT l.row_pk, c AS col, l.old_row ->> c AS old_value, l.new_row ->> c AS new_value
FROM audit.log l CROSS JOIN LATERAL unnest(l.changed_cols) AS c
WHERE l.op = 'UPDATE'
ORDER BY l.id, c;
--  row_pk | col  | old_value | new_value
-- --------+------+-----------+-----------
--  1      | cgpa | 8.4       | 8.6
--  2      | cgpa | 7.1       | 7.4
--  2      | city | Delhi     | Mumbai
--  501    | paid | false     | true

-- Q4: history of one student (roll 2) in order
SELECT op, new_row ->> 'city' AS city, new_row ->> 'cgpa' AS cgpa
FROM audit.log WHERE table_name = 'public.students' AND row_pk = '2' ORDER BY id;
--    op   |  city  | cgpa
-- --------+--------+------
--  INSERT | Delhi  | 7.1
--  UPDATE | Mumbai | 7.4

-- Q5: "undelete" – rebuild a deleted row from the log
INSERT INTO students
SELECT (jsonb_populate_record(NULL::students, old_row)).*
FROM audit.log WHERE table_name = 'public.students' AND op = 'DELETE' AND row_pk = '3';
SELECT * FROM students ORDER BY roll;
--  roll | name |  city  | cgpa
-- ------+------+--------+------
--     1 | Asha | Pune   |  8.6
--     2 | Ravi | Mumbai |  7.4
--     3 | Neha | Pune   |  9.0

-- Q6: the undelete itself was audited
SELECT op, row_pk FROM audit.log ORDER BY id DESC LIMIT 1;
--    op   | row_pk
-- --------+--------
--  INSERT | 3

-- Q7: which columns change most often
SELECT c AS col, count(*) AS times_changed
FROM audit.log, unnest(changed_cols) AS c
GROUP BY c ORDER BY times_changed DESC, c;
--  col  | times_changed
-- ------+---------------
--  cgpa |             2
--  city |             1
--  paid |             1

-- Q8: who made changes (all done by one login here)
SELECT changed_by = current_user AS by_me, count(*) FROM audit.log GROUP BY 1;
--  by_me | count
-- -------+-------
--  t     |    10

-- Q9: pause auditing for a bulk load, then turn it back on
ALTER TABLE fees DISABLE TRIGGER fees_audit;
INSERT INTO fees SELECT 600 + g, 1, 1000, true FROM generate_series(1, 50) g;
ALTER TABLE fees ENABLE TRIGGER fees_audit;
SELECT count(*) AS fee_rows, (SELECT count(*) FROM audit.log WHERE table_name = 'public.fees') AS fee_log_rows FROM fees;
--  fee_rows | fee_log_rows
-- ----------+--------------
--        52 |            3

-- Q10: remove auditing from students cleanly
DROP TRIGGER IF EXISTS students_audit_iud ON students;
DROP TRIGGER IF EXISTS students_audit_u   ON students;
SELECT tgrelid::regclass AS on_table, tgname FROM pg_trigger WHERE NOT tgisinternal AND tgname LIKE '%audit%' ORDER BY 1, 2;
--  on_table |   tgname
-- ----------+------------
--  fees     | fees_audit
```

Ideas to extend it:
- add `txid_current()` (or `pg_current_xact_id()`) to group rows changed by the same transaction
- store `current_setting('app.user_id', true)` so the app user (not just the DB role) is recorded
- partition `audit.log` by month and drop old partitions instead of deleting rows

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
