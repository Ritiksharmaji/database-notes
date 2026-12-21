# EXIT statement
> Part of **Conditionals and Control Flow** (GeeksforGeeks PostgreSQL tutorial, section 8). Notes are in my own words.

**`EXIT`** ends a loop **early**, before all passes are done. Control jumps to the first statement **after** `END LOOP`. It works in **every loop type**: `LOOP`, `WHILE`, `FOR` and `FOREACH`.

Why use it:
- to **stop when a condition is met** (found what you were looking for),
- to get **better control** over loops in PL/pgSQL blocks,
- to **skip useless passes** and save work.

## Syntax
```sql
-- no-run
EXIT;                    -- leave the loop now
EXIT WHEN condition;     -- leave the loop only if condition is true
EXIT label [WHEN condition];   -- (my addition) leave an OUTER loop by its label
```

| Part | Meaning |
|---|---|
| `condition` | a Boolean expression; when true, the loop ends |

## Working: sample table
```sql
DROP TABLE IF EXISTS trains CASCADE;
CREATE TABLE trains (train_id INT PRIMARY KEY, route TEXT);
INSERT INTO trains VALUES
 (12001, 'Pune - Mumbai'),
 (12002, 'Delhi - Agra'),
 (12003, 'Indore - Bhopal'),
 (12004, 'Chennai - Madurai');

-- Example 1: plain EXIT inside IF, stop once the counter reaches 5
DO $$
DECLARE
    i INT := 1;
BEGIN
    LOOP
        RAISE NOTICE 'Counter: %', i;
        IF i >= 5 THEN
            EXIT;
        END IF;
        i := i + 1;
    END LOOP;
    RAISE NOTICE 'Left the loop at %', i;
END
$$;
-- NOTICE: Counter: 1
-- NOTICE: Counter: 2
-- NOTICE: Counter: 3
-- NOTICE: Counter: 4
-- NOTICE: Counter: 5
-- NOTICE: Left the loop at 5

-- Example 2: EXIT WHEN, checked on every pass, stop at 4
DO $$
DECLARE
    i INT := 1;
BEGIN
    LOOP
        RAISE NOTICE 'Counter: %', i;
        EXIT WHEN i = 4;
        i := i + 1;
    END LOOP;
END
$$;
-- NOTICE: Counter: 1
-- NOTICE: Counter: 2
-- NOTICE: Counter: 3
-- NOTICE: Counter: 4

-- Example 3: EXIT from a FOR loop over table rows, stop at train 12003
DO $$
DECLARE
    t RECORD;
BEGIN
    FOR t IN SELECT train_id, route FROM trains ORDER BY train_id LOOP
        RAISE NOTICE 'Checking train % (%)', t.train_id, t.route;
        EXIT WHEN t.train_id = 12003;
    END LOOP;
    RAISE NOTICE 'Search finished';
END
$$;
-- NOTICE: Checking train 12001 (Pune - Mumbai)
-- NOTICE: Checking train 12002 (Delhi - Agra)
-- NOTICE: Checking train 12003 (Indore - Bhopal)
-- NOTICE: Search finished
```

In Example 3 the row for 12004 is **never processed**: the loop ended as soon as 12003 was reached.

## EXIT with a label (my addition)
In nested loops, a plain `EXIT` leaves only the **innermost** loop. Put a label `<<name>>` on the outer loop and `EXIT name` to leave both.

```sql
DO $$
BEGIN
    <<outer_loop>>
    FOR r IN 1..3 LOOP
        FOR c IN 1..3 LOOP
            EXIT outer_loop WHEN r * c = 4;
            RAISE NOTICE 'r=% c=%', r, c;
        END LOOP;
    END LOOP outer_loop;
    RAISE NOTICE 'done';
END
$$;
-- NOTICE: r=1 c=1
-- NOTICE: r=1 c=2
-- NOTICE: r=1 c=3
-- NOTICE: r=2 c=1
-- NOTICE: done
```

## One line to remember
`EXIT` (or `EXIT WHEN cond`) leaves the current loop immediately; `EXIT label` leaves an outer loop.

---
← [FOR loop](09-for-loop.md) | [Section overview](README.md) · [Quick view](notes.md) | [CONTINUE statement](11-continue-statement.md) →
