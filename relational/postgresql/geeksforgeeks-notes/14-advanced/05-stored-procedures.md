# Stored Procedures
> Part of **Advanced PostgreSQL** (GeeksforGeeks PostgreSQL tutorial, section 14). Notes are in my own words.

A **stored procedure** is a named database object that holds SQL and procedural (PL/pgSQL) statements. You run it with **`CALL`**. It can take parameters, calculate values and run SQL statements. Benefits:
- reuse the same SQL logic from many places
- automate repeated tasks (month-end jobs, clean-ups)
- keep complex logic in one well-named unit inside the database

Procedures were added in **PostgreSQL 11** (my addition). Before that, only functions existed.

## Syntax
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

## Example 1 and 2: A procedure with no parameters, then CALL it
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

## Example 3: A procedure with parameters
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

## A procedure that changes data, with INOUT (my addition)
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

## COMMIT inside a procedure (my addition)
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

## Managing procedures (my addition)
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

---
← [Constants](04-constants.md) | [Section overview](README.md) · [Quick view](notes.md) | [Functions vs Procedures, RETURNS TABLE and Volatility (my addition)](06-functions-vs-procedures-returns-table-and.md) →
