# FOR loop
> Part of **Conditionals and Control Flow** (GeeksforGeeks PostgreSQL tutorial, section 8). Notes are in my own words.

The **`FOR`** loop is the most used loop in PL/pgSQL. It comes in two main kinds:
1. **Numeric FOR** — runs over a **range of integers**.
2. **Query FOR** — runs **once for every row** a query returns.

Typical uses: processing records one by one, walking through a number range, automating repeated work.

## Syntax
```sql
-- no-run
-- 1. numeric range
FOR counter IN [REVERSE] start_value .. end_value [BY step] LOOP
    statements;
END LOOP;

-- 2. rows of a query
FOR record_var IN query LOOP
    statements;
END LOOP;
```

| Part | Meaning |
|---|---|
| `counter` | the loop variable; it is **declared automatically** as an integer and exists only inside the loop |
| `start_value .. end_value` | the range, both ends **included** |
| `REVERSE` | count **downwards**; then write the **bigger** number first (`5 .. 1`) |
| `BY step` | jump size (default 1) (my addition) |
| `record_var` | a `RECORD` (or row-type) variable that holds the current row |
| `query` | any `SELECT`; its rows are handled one at a time |
| `statements` | what runs on each pass |

The loop **ends by itself** when the range or the rows run out — no `EXIT` needed.

## Working: sample table
```sql
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE courses (course_id INT PRIMARY KEY, course_name TEXT, instructor TEXT);
INSERT INTO courses VALUES
 (1, 'Database Systems', 'Asha'),
 (2, 'Operating Systems', 'Ravi'),
 (3, 'Computer Networks', 'Neha');

-- Example 1: basic numeric FOR, 1 to 5
DO $$
BEGIN
    FOR i IN 1..5 LOOP
        RAISE NOTICE 'Step %', i;
    END LOOP;
END
$$;
-- NOTICE: Step 1
-- NOTICE: Step 2
-- NOTICE: Step 3
-- NOTICE: Step 4
-- NOTICE: Step 5

-- Example 2: REVERSE, 5 down to 1
DO $$
BEGIN
    FOR i IN REVERSE 5..1 LOOP
        RAISE NOTICE 'Countdown %', i;
    END LOOP;
END
$$;
-- NOTICE: Countdown 5
-- NOTICE: Countdown 4
-- NOTICE: Countdown 3
-- NOTICE: Countdown 2
-- NOTICE: Countdown 1

-- Example 3: FOR over a SELECT, using a RECORD variable
DO $$
DECLARE
    c RECORD;
BEGIN
    FOR c IN SELECT course_name, instructor FROM courses ORDER BY course_id LOOP
        RAISE NOTICE '% is taught by %', c.course_name, c.instructor;
    END LOOP;
END
$$;
-- NOTICE: Database Systems is taught by Asha
-- NOTICE: Operating Systems is taught by Ravi
-- NOTICE: Computer Networks is taught by Neha
```

Notes:
- In Example 1 the variable `i` was **not declared** — the numeric `FOR` creates it.
- In Example 2, `REVERSE 1..5` would run **zero** times. With `REVERSE`, write the high number first.
- In Example 3 the rows come in the order of the query's `ORDER BY`; without `ORDER BY` the order is not guaranteed.

## BY step and FOREACH over an array (my addition)
```sql
DO $$
DECLARE
    names TEXT[] := ARRAY['Asha', 'Ravi', 'Neha'];
    n TEXT;
BEGIN
    FOR i IN 0..20 BY 5 LOOP
        RAISE NOTICE 'every 5th: %', i;
    END LOOP;

    FOREACH n IN ARRAY names LOOP       -- loop over array elements
        RAISE NOTICE 'hello %', n;
    END LOOP;
END
$$;
-- NOTICE: every 5th: 0
-- NOTICE: every 5th: 5
-- NOTICE: every 5th: 10
-- NOTICE: every 5th: 15
-- NOTICE: every 5th: 20
-- NOTICE: hello Asha
-- NOTICE: hello Ravi
-- NOTICE: hello Neha
```

**Performance tip (my addition):** a `FOR ... IN SELECT` loop that runs one `UPDATE` per row is much slower than **one** set-based `UPDATE` statement. Use loops for logic that SQL cannot express easily, not for bulk changes.

## One line to remember
`FOR i IN 1..n LOOP` for numbers (add `REVERSE` for countdown), `FOR r IN SELECT ... LOOP` for rows — both stop on their own.

---
← [WHILE loop](08-while-loop.md) | [Section overview](README.md) · [Quick view](notes.md) | [EXIT statement](10-exit-statement.md) →
