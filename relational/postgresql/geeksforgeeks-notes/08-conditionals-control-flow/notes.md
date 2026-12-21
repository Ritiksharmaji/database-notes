# Conditionals and Control Flow — quick view
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 8. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [CASE](01-case.md) | The if/else of SQL: returns the value of the first true branch, or NULL with no ELSE. |
| 02 | [COALESCE](02-coalesce.md) | Returns the first non-NULL argument; gives NULLs a default. |
| 03 | [NULLIF](03-nullif.md) | NULL if the two values are equal, else the first; `x / NULLIF(y, 0)` avoids division by zero. |
| 04 | [CAST and the :: operator](04-cast-and-the-operator.md) | Convert a value to another type with `CAST(x AS t)` or `x::t`. |
| 05 | [PL/pgSQL basics for this section (my addition)](05-pl-pgsql-basics-for-this-section.md) | IF and loops live in PL/pgSQL: `DO $$ ... $$`, functions, procedures, triggers. |
| 06 | [IF statement](06-if-statement.md) | Chooses which statements to run: `IF ... ELSIF ... ELSE ... END IF`. |
| 07 | [LOOP statement](07-loop-statement.md) | Repeats forever until an `EXIT` fires. |
| 08 | [WHILE loop](08-while-loop.md) | Checks the condition before each pass, so it can run zero times. |
| 09 | [FOR loop](09-for-loop.md) | Loops over an integer range or over the rows of a query; stops by itself. |
| 10 | [EXIT statement](10-exit-statement.md) | Leaves the loop now (or a labelled outer loop). |
| 11 | [CONTINUE statement](11-continue-statement.md) | Skips the rest of this pass and starts the next one. |
| 12 | [Mini project: exam result processor](12-mini-project-exam-result-processor.md) | A marks report with CASE/COALESCE/NULLIF/CAST plus a scholarship function with loops. |

## Two worlds

```
 SQL expressions (any query)          PL/pgSQL statements (DO block, function, trigger)
 ───────────────────────────          ────────────────────────────────────────────────
 CASE ... END      -> a value         IF / ELSIF / ELSE        -> which statements run
 COALESCE(a, b)    -> a value         LOOP / WHILE / FOR       -> repeat statements
 NULLIF(a, b)      -> a value         EXIT / CONTINUE          -> leave / skip a pass
 CAST(x AS t), ::  -> a value         RAISE NOTICE             -> print a message
```

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
CASE WHEN salary < 40000 THEN 'Low'
     WHEN salary < 70000 THEN 'Mid'
     ELSE 'High' END                                  -- searched CASE
CASE dept WHEN 'IT' THEN 'Tech' ELSE 'Other' END      -- simple CASE (only = checks)
SUM(CASE WHEN dept = 'IT' THEN salary ELSE 0 END)     -- pivot / conditional sum
COUNT(*) FILTER (WHERE dept = 'IT')                   -- Postgres shortcut

COALESCE(discount, 0)                                 -- NULL -> 0
COALESCE(NULLIF(phone, ''), 'n/a')                    -- '' -> NULL -> 'n/a'
revenue / NULLIF(units, 0)                            -- no division-by-zero error
CAST(price AS numeric)   price::numeric   7::numeric / 2
to_date('21/12/2026', 'DD/MM/YYYY')   to_char(value, 'FM9,999.00')
```

```
-- PL/pgSQL templates (no-run)
DO $$
DECLARE
    i INT := 1;
    r RECORD;
BEGIN
    IF i > 0 THEN ... ELSIF i = 0 THEN ... ELSE ... END IF;

    LOOP  ...; EXIT WHEN i > 5; i := i + 1; END LOOP;
    WHILE i <= 5 LOOP ...; i := i + 1; END LOOP;
    FOR n IN 1..10 BY 2 LOOP ... END LOOP;          -- n declared automatically
    FOR n IN REVERSE 5..1 LOOP ... END LOOP;        -- high number first
    FOR r IN SELECT * FROM t ORDER BY id LOOP ... END LOOP;
    FOREACH name IN ARRAY names LOOP ... END LOOP;

    <<outer>> FOR a IN 1..3 LOOP
        FOR b IN 1..3 LOOP
            CONTINUE outer WHEN b > a;              -- next pass of the outer loop
            EXIT outer WHEN a = 3;                  -- leave both loops
        END LOOP;
    END LOOP;
    RAISE NOTICE 'value is %', i;
END $$;
```

## Which tool when

| Need | Use |
|---|---|
| Value depends on a condition, inside a query | `CASE` |
| Replace NULL with a default | `COALESCE` |
| Turn a special value (0, `''`) into NULL | `NULLIF` |
| Change type before maths / compare / UNION | `CAST` or `::` |
| Run different statements | PL/pgSQL `IF` (or the `CASE` statement) |
| Loop with your own stop rule | `LOOP` + `EXIT WHEN` (runs at least once if EXIT is at the end) |
| Loop while a condition holds | `WHILE` (may run zero times) |
| Loop over numbers or rows | `FOR` |

| | `CONTINUE` | `EXIT` |
|---|---|---|
| Ends | only the current pass | the whole loop |
| Next | the next pass | first statement after `END LOOP` |

| Task | PostgreSQL | MySQL | SQL Server | Oracle |
|---|---|---|---|---|
| First non-NULL | `COALESCE` | `IFNULL` | `ISNULL` | `NVL` |
| Cast | `CAST`, `::` | `CAST(x AS SIGNED)` | `CAST`, `CONVERT`, `TRY_CAST` | `CAST` |

## Traps to remember

- **No ELSE in CASE gives NULL.** All THEN/ELSE results need compatible types.
- **`CASE x WHEN NULL`** never matches (it uses `=`). Use `CASE WHEN x IS NULL`.
- **Anything + NULL is NULL:** `80 - NULL` is NULL — wrap the column in `COALESCE`.
- **COALESCE needs one common type:** `COALESCE(int_col, 'none')` fails; cast the number to text.
- **`''` is not NULL,** so COALESCE alone skips it; use `NULLIF(col, '')` first.
- **`int / int` is integer division** (`7 / 2 = 3`); cast one side to numeric.
- **`19.6::int` rounds, but `'19.6'::int` is an error;** use `to_date` / `to_char` for formatted text.
- **IF and loops only work in PL/pgSQL**, not in a plain SELECT.
- **A LOOP with no reachable EXIT never ends;** in a plain LOOP, increment the counter **before** `CONTINUE`.
- **`FOR i IN REVERSE 1..5`** runs zero times — write `5..1`.
- **Row-by-row loops are slow** for bulk changes; one set-based UPDATE is better.
- **Unmatched PL/pgSQL CASE statement** with no ELSE raises `CASE_NOT_FOUND`.

### One line to remember
In SQL use `CASE`, `COALESCE`, `NULLIF` and `CAST` to shape values; in PL/pgSQL use `IF` to choose, `LOOP`/`WHILE`/`FOR` to repeat, `EXIT` to stop and `CONTINUE` to skip.

## Practice questions

**Practice question 1:** What does this return? `SELECT COALESCE(NULLIF(0, 0), NULLIF(5, 0), 9);`
<details><summary>Answer</summary>

```sql
SELECT COALESCE(NULLIF(0, 0), NULLIF(5, 0), 9) AS answer;
--  answer
-- --------
--       5
-- (1 row)
```
`NULLIF(0, 0)` is `NULL` (equal), `NULLIF(5, 0)` is `5` (different), so `COALESCE` returns the first non-NULL: **5**.
</details>

**Practice question 2:** Why does `SELECT CASE NULL WHEN NULL THEN 'yes' ELSE 'no' END;` return `no`?
<details><summary>Answer</summary>

Simple `CASE` compares with `=`, and `NULL = NULL` is `NULL` (unknown), not true. So the `WHEN` does not match and `ELSE` is used. Write `CASE WHEN x IS NULL THEN ...` instead.
</details>

**Practice question 3:** This block never finishes. Why, and how do you fix it?
```sql
-- no-run
DO $$
DECLARE i INT := 0;
BEGIN
    LOOP
        EXIT WHEN i >= 5;
        CONTINUE WHEN i = 2;
        RAISE NOTICE '%', i;
        i := i + 1;
    END LOOP;
END $$;
```
<details><summary>Answer</summary>

When `i` reaches 2, `CONTINUE` jumps back to the top **before** `i := i + 1` runs, so `i` stays 2 forever. Move the increment before the `CONTINUE` (or use `FOR i IN 0..4 LOOP`, which increments by itself):

```sql
DO $$
DECLARE i INT := 0;
BEGIN
    LOOP
        i := i + 1;
        EXIT WHEN i > 5;
        CONTINUE WHEN i = 3;
        RAISE NOTICE '%', i - 1;
    END LOOP;
END $$;
-- NOTICE: 0
-- NOTICE: 1
-- NOTICE: 3
-- NOTICE: 4
```
</details>

**Practice question 4:** `SELECT 7 / 2, CAST(7 AS NUMERIC) / 2;` — what are the two results and why are they different?
<details><summary>Answer</summary>

```sql
SELECT 7 / 2 AS int_div, CAST(7 AS NUMERIC) / 2 AS num_div;
--  int_div |      num_div
-- ---------+--------------------
--        3 | 3.5000000000000000
-- (1 row)
```
`7 / 2` is integer division, so the fraction is dropped (**3**). Casting one side to `NUMERIC` gives exact decimal division (**3.5000000000000000**).
</details>
