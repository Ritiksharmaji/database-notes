# CONTINUE statement
> Part of **Conditionals and Control Flow** (GeeksforGeeks PostgreSQL tutorial, section 8). Notes are in my own words.

**`CONTINUE`** **skips the rest of the current pass** and jumps to the **next pass** of the loop. The loop itself keeps running. It works in `LOOP`, `WHILE`, `FOR` and `FOREACH`.

Why use it:
- to **skip** some values and **move on** to the next one,
- to run statements **only for some** passes,
- to keep loop code **readable** (no deep `IF` nesting).

## Syntax
```sql
-- no-run
CONTINUE;                     -- skip to the next pass now
CONTINUE WHEN condition;      -- skip only if condition is true
CONTINUE label [WHEN ...];    -- go to the next pass of the labelled (outer) loop
```

| | `CONTINUE` | `EXIT` |
|---|---|---|
| What it ends | only the **current pass** | the **whole loop** |
| What happens next | next pass starts (in `WHILE`/`FOR`, the condition/range is checked again) | first statement after `END LOOP` |

```
pass:     1      2      3      4      5
CONTINUE  run    run    skip   run    run     -> loop finishes normally
EXIT      run    run    stop                  -> passes 4, 5 never happen
```

## Example 1: basic CONTINUE in a LOOP (skip 3)
```sql
DO $$
DECLARE
    i INT := 0;
BEGIN
    LOOP
        i := i + 1;
        EXIT WHEN i > 5;
        IF i = 3 THEN
            CONTINUE;
        END IF;
        RAISE NOTICE 'Value: %', i;
    END LOOP;
END
$$;
-- NOTICE: Value: 1
-- NOTICE: Value: 2
-- NOTICE: Value: 4
-- NOTICE: Value: 5
```

Important: in a plain `LOOP`, **increase the counter before `CONTINUE`**. If the `i := i + 1` were after the `CONTINUE`, then at `i = 3` the increment would be skipped forever — an endless loop.

## Example 2: CONTINUE WHEN — print only odd numbers
```sql
DO $$
DECLARE
    i INT := 0;
BEGIN
    WHILE i < 9 LOOP
        i := i + 1;
        CONTINUE WHEN i % 2 = 0;     -- even -> skip
        RAISE NOTICE 'Odd: %', i;
    END LOOP;
END
$$;
-- NOTICE: Odd: 1
-- NOTICE: Odd: 3
-- NOTICE: Odd: 5
-- NOTICE: Odd: 7
-- NOTICE: Odd: 9
```

## Example 3: CONTINUE in a FOR loop (skip 5)
```sql
DO $$
BEGIN
    FOR i IN 1..7 LOOP
        CONTINUE WHEN i = 5;
        RAISE NOTICE 'Number: %', i;
    END LOOP;
END
$$;
-- NOTICE: Number: 1
-- NOTICE: Number: 2
-- NOTICE: Number: 3
-- NOTICE: Number: 4
-- NOTICE: Number: 6
-- NOTICE: Number: 7
```

A `FOR` loop moves its counter by itself, so there is no endless-loop risk here.

## Example 4: CONTINUE with a loop label (nested loops)
`CONTINUE outer_label` jumps straight to the **next pass of the outer loop**, skipping the rest of the inner loop.

```sql
DO $$
BEGIN
    <<rows_loop>>
    FOR r IN 1..3 LOOP
        FOR c IN 1..3 LOOP
            CONTINUE rows_loop WHEN c > r;   -- go to next r
            RAISE NOTICE 'r=%, c=%', r, c;
        END LOOP;
    END LOOP rows_loop;
END
$$;
-- NOTICE: r=1, c=1
-- NOTICE: r=2, c=1
-- NOTICE: r=2, c=2
-- NOTICE: r=3, c=1
-- NOTICE: r=3, c=2
-- NOTICE: r=3, c=3
```

The output is a "triangle": for each `r`, only columns `c <= r` print, because as soon as `c > r` we jump to the next row.

## One line to remember
`CONTINUE` / `CONTINUE WHEN cond` skips the rest of this pass and starts the next one; `CONTINUE label` does it for an outer loop.

---
← [EXIT statement](10-exit-statement.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: exam result processor](12-mini-project-exam-result-processor.md) →
