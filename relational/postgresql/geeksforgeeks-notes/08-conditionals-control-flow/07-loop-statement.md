# LOOP statement
> Part of **Conditionals and Control Flow** (GeeksforGeeks PostgreSQL tutorial, section 8). Notes are in my own words.

**`LOOP`** repeats a group of statements **forever, until an `EXIT` stops it**. It is the most basic loop in PL/pgSQL; you build your own stop rule.

Why use it:
- to do **repetitive work** without copy-pasting statements,
- to write **custom loop logic** (stop in the middle, stop on any condition),
- to end the loop with a **Boolean condition** using `EXIT WHEN`.

## Syntax
```sql
-- no-run
LOOP
    statements;
    EXIT WHEN condition;    -- or: IF condition THEN EXIT; END IF;
END LOOP;
```

| Part | Meaning |
|---|---|
| `statements` | the SQL / PL/pgSQL statements run on every pass |
| `condition` | a Boolean expression; when it becomes true, the loop stops |

If there is **no** `EXIT` (or it is never true), the loop **never ends** — you must cancel it (Ctrl+C in psql). (my addition)

```
   +-----------------+
   |   statements    |<----+
   +-----------------+     |
            |              |
     EXIT WHEN cond? --no--+
            |
           yes
            v
       after END LOOP
```

## Example 1: basic counter 1 to 5
```sql
DO $$
DECLARE
    i INT := 1;
BEGIN
    LOOP
        RAISE NOTICE 'Count: %', i;
        i := i + 1;
        EXIT WHEN i > 5;
    END LOOP;
END
$$;
-- NOTICE: Count: 1
-- NOTICE: Count: 2
-- NOTICE: Count: 3
-- NOTICE: Count: 4
-- NOTICE: Count: 5
```

## Example 2: LOOP with EXIT WHEN — ticket numbers
Start at ticket 201, add 1 each pass, stop **after** printing 204.

```sql
DO $$
DECLARE
    ticket INT := 201;
BEGIN
    LOOP
        RAISE NOTICE 'Ticket number: %', ticket;
        EXIT WHEN ticket = 204;
        ticket := ticket + 1;
    END LOOP;
END
$$;
-- NOTICE: Ticket number: 201
-- NOTICE: Ticket number: 202
-- NOTICE: Ticket number: 203
-- NOTICE: Ticket number: 204
```

Step by step:
1. `ticket` starts at **201** (start value).
2. Each pass prints it, then checks `EXIT WHEN ticket = 204`.
3. If not yet 204, it adds **1** (the increment) and goes round again.
4. When 204 is printed, the condition is true and the loop ends (stop point).

## Example 3: LOOP with IF and a plain EXIT
Print years from 2021; an `IF` decides when to leave.

```sql
DO $$
DECLARE
    yr INT := 2021;
BEGIN
    LOOP
        IF yr > 2024 THEN
            EXIT;               -- plain EXIT, no WHEN
        END IF;
        RAISE NOTICE 'Batch year: %', yr;
        yr := yr + 1;
    END LOOP;
END
$$;
-- NOTICE: Batch year: 2021
-- NOTICE: Batch year: 2022
-- NOTICE: Batch year: 2023
-- NOTICE: Batch year: 2024
```

`IF cond THEN EXIT; END IF;` and `EXIT WHEN cond;` mean the same thing; `EXIT WHEN` is shorter.

## One line to remember
`LOOP ... END LOOP` runs until an `EXIT` fires — always make sure the exit condition can become true.

---
← [IF statement](06-if-statement.md) | [Section overview](README.md) · [Quick view](notes.md) | [WHILE loop](08-while-loop.md) →
