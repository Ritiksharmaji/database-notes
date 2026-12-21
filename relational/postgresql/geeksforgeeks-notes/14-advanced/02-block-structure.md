# Block Structure
> Part of **Advanced PostgreSQL** (GeeksforGeeks PostgreSQL tutorial, section 14). Notes are in my own words.

A **block** is the basic unit of every PL/pgSQL program. It groups **declarations**, **statements** and (optionally) **error handling**. Blocks appear in anonymous `DO` blocks, functions, procedures and triggers.

What blocks help with:
- splitting code into clear, logical sections
- declaring variables and constants that live only inside the block
- running many statements together as one unit of code
- catching run-time errors in an exception section

## Syntax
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

## Example 1: The smallest useful block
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

## Example 2: Block with variables and a calculation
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

## Example 3: Block with an exception section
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

## Sub-blocks (my addition)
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

---
← [PL/pgSQL and the DO Block (my addition)](01-pl-pgsql-and-the-do-block.md) | [Section overview](README.md) · [Quick view](notes.md) | [Variables](03-variables.md) →
