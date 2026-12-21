# WHILE loop
> Part of **Conditionals and Control Flow** (GeeksforGeeks PostgreSQL tutorial, section 8). Notes are in my own words.

A **`WHILE`** loop repeats its body **as long as a condition is true**. The condition is checked **before every pass**, so if it is false at the start, the body runs **zero times**.

Why use it:
- the loop is **controlled by a Boolean expression** you can read at the top,
- it **automates repetitive tasks** in PL/pgSQL,
- it keeps code **short and readable** (no repeated statements, no separate `EXIT`).

## Syntax
```sql
-- no-run
WHILE condition LOOP
    statements;
END LOOP;
```

| Part | Meaning |
|---|---|
| `condition` | Boolean expression, tested **before** each pass; loop stops when it is false (or `NULL`) |
| `statements` | the SQL / PL/pgSQL statements run on each pass |

## Example 1: count 1 to 5
```sql
DO $$
DECLARE
    i INT := 1;
BEGIN
    WHILE i <= 5 LOOP
        RAISE NOTICE 'i = %', i;
        i := i + 1;
    END LOOP;
END
$$;
-- NOTICE: i = 1
-- NOTICE: i = 2
-- NOTICE: i = 3
-- NOTICE: i = 4
-- NOTICE: i = 5
```

## Example 2: multiplication table of 7
```sql
DO $$
DECLARE
    n INT := 1;
BEGIN
    WHILE n <= 10 LOOP
        RAISE NOTICE '7 x % = %', n, 7 * n;
        n := n + 1;
    END LOOP;
END
$$;
-- NOTICE: 7 x 1 = 7
-- NOTICE: 7 x 2 = 14
-- NOTICE: 7 x 3 = 21
-- NOTICE: 7 x 4 = 28
-- NOTICE: 7 x 5 = 35
-- NOTICE: 7 x 6 = 42
-- NOTICE: 7 x 7 = 49
-- NOTICE: 7 x 8 = 56
-- NOTICE: 7 x 9 = 63
-- NOTICE: 7 x 10 = 70
```

## Example 3: room numbers 301 to 304
```sql
DO $$
DECLARE
    room INT := 301;
BEGIN
    WHILE room <= 304 LOOP
        RAISE NOTICE 'Room: %', room;
        room := room + 1;
    END LOOP;
END
$$;
-- NOTICE: Room: 301
-- NOTICE: Room: 302
-- NOTICE: Room: 303
-- NOTICE: Room: 304
```

## Zero passes when the condition starts false
```sql
DO $$
DECLARE
    i INT := 10;
BEGIN
    WHILE i <= 5 LOOP
        RAISE NOTICE 'this never prints';
    END LOOP;
    RAISE NOTICE 'loop body ran 0 times';
END
$$;
-- NOTICE: loop body ran 0 times
```

| | `LOOP` + `EXIT WHEN` at the end | `WHILE` |
|---|---|---|
| When is the condition checked | wherever you put `EXIT` (often after the body) | **before** each pass |
| Minimum passes | 1 (if `EXIT` is after the body) | 0 |
| Condition meaning | "stop when true" | "continue while true" |

## One line to remember
`WHILE cond LOOP ... END LOOP;` checks first, so it may run zero times; do not forget to change the variable inside the loop.

---
← [LOOP statement](07-loop-statement.md) | [Section overview](README.md) · [Quick view](notes.md) | [FOR loop](09-for-loop.md) →
