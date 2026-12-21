# PL/pgSQL basics for this section (my addition)
> Part of **Conditionals and Control Flow** (GeeksforGeeks PostgreSQL tutorial, section 8). Notes are in my own words.

`IF`, `LOOP`, `WHILE`, `FOR`, `EXIT` and `CONTINUE` are **not plain SQL**. They belong to **PL/pgSQL**, Postgres's built-in procedural language. You can run PL/pgSQL in:
- an **anonymous block**: `DO $$ ... $$;` (runs once, returns nothing),
- a **function** (`CREATE FUNCTION ... LANGUAGE plpgsql`), a **procedure**, or a **trigger** function.

Block structure. The code body is written between `$$` and `$$`: this is a **dollar-quoted string**, so you do not need to double every single quote inside the body.
```sql
DO $$                       -- the body between the two dollar-dollar marks is a dollar-quoted string
DECLARE                     -- optional: declare variables here
    counter INT := 1;       -- := assigns a value
    r       RECORD;         -- RECORD holds one row of any shape
BEGIN
    -- statements; every statement ends with ;
    RAISE NOTICE 'counter is %', counter;   -- % is replaced by the value
END
$$;
-- NOTICE: counter is 1
```

`RAISE NOTICE` prints a message. **psql prints notices on stderr**, like this:

```
psql:file.sql:7: NOTICE:  counter is 1
```

In these notes I write them as `-- NOTICE: ...` comments under each block.

To read a value from a table into a variable, use `SELECT ... INTO variable`.

---
← [CAST and the :: operator](04-cast-and-the-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [IF statement](06-if-statement.md) →
