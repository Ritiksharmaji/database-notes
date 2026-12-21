# Stored Procedures (and Functions)
> Part of **Miscellaneous SQL Topics** (GeeksforGeeks SQL tutorial, section 14). Notes are in my own words.


A **stored procedure** is a named block of SQL + logic **saved inside the database**. You call it by name. It can:
- run **many statements in one call**,
- take **input** parameters and give **output**,
- remove repeated SQL from application code.

## Syntax

```sql
-- no-run
-- PostgreSQL template
CREATE OR REPLACE PROCEDURE proc_name(param1 type, INOUT result type DEFAULT NULL)
LANGUAGE plpgsql
AS $$
BEGIN
    -- SQL statements
END;
$$;

CALL proc_name(value1);
```

```sql
-- no-run
-- SQL Server template
CREATE PROCEDURE proc_name
    @param1 datatype
AS
BEGIN
    -- SQL statements
END;

EXEC proc_name @param1 = 'value';
```

- `CREATE PROCEDURE` — the keyword that makes it.
- **parameters** — values passed in (and out).
- **body** — the code between `BEGIN` and `END` (in Postgres wrapped in `$$ ... $$`).

## Types of stored procedures

| Type | Meaning | Examples |
|---|---|---|
| **System** | built in, for admin and settings | SQL Server: `sp_help` (show object details), `sp_rename` (rename an object) |
| **User-defined** | written by you for business logic | calculate sales totals, place an order |
| **CLR** | written in a .NET language, runs inside SQL Server | heavy string handling, special maths |

In Postgres (my addition): system helpers are built-in **functions** (e.g. `pg_size_pretty`, `pg_get_functiondef`), and the CLR idea maps to other procedural languages such as PL/Python or PL/Perl.

## Benefits

- **Performance** — the plan is prepared and reused (SQL Server precompiles; Postgres PL/pgSQL caches plans per session).
- **Security** — users can get `EXECUTE` on the procedure without direct table access.
- **Less network traffic** — many statements, one round trip.
- **Easy maintenance** — change it in one place, every caller gets the fix.

## Example: customers from a given country

```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (id int, name text, phone text, country text);
INSERT INTO customers VALUES
  (1, 'Asha',  '98100-11111', 'India'),
  (2, 'Liam',  '0412-222-333', 'Australia'),
  (3, 'Ravi',  '98100-22222', 'India');

-- A procedure cannot return rows directly; returning a SET of rows is a FUNCTION's job.
CREATE OR REPLACE FUNCTION customers_by_country(p_country text)
RETURNS TABLE (name text, phone text)
LANGUAGE sql AS $$
    SELECT c.name, c.phone FROM customers c WHERE c.country = p_country ORDER BY c.name;
$$;

SELECT * FROM customers_by_country('India');
--  name |    phone
-- ------+-------------
--  Asha | 98100-11111
--  Ravi | 98100-22222
```

```sql
-- no-run
-- SQL Server version of the same idea
CREATE PROCEDURE GetCustomersByCountry @Country varchar(50)
AS
BEGIN
    SELECT name, phone FROM customers WHERE country = @Country;
END;
EXEC GetCustomersByCountry @Country = 'India';
```

## A real procedure in Postgres: place an order (with COMMIT inside)

```sql
DROP TABLE IF EXISTS stock CASCADE;
DROP TABLE IF EXISTS shop_orders CASCADE;
CREATE TABLE stock (item text PRIMARY KEY, qty int CHECK (qty >= 0));
CREATE TABLE shop_orders (id serial PRIMARY KEY, item text, qty int);
INSERT INTO stock VALUES ('pen', 10), ('book', 2);

CREATE OR REPLACE PROCEDURE place_order(p_item text, p_qty int, INOUT p_order_id int DEFAULT NULL)
LANGUAGE plpgsql AS $$
BEGIN
    UPDATE stock SET qty = qty - p_qty WHERE item = p_item;   -- CHECK stops negative stock
    IF NOT FOUND THEN
        RAISE EXCEPTION 'unknown item %', p_item;
    END IF;
    INSERT INTO shop_orders (item, qty) VALUES (p_item, p_qty)
    RETURNING id INTO p_order_id;
END;
$$;

CALL place_order('pen', 3);
--  p_order_id
-- ------------
--           1
CALL place_order('book', 1);
--  p_order_id
-- ------------
--           2

SELECT * FROM stock ORDER BY item;
--  item | qty
-- ------+-----
--  book |   1
--  pen  |   7
```

## Procedure vs function in PostgreSQL (my addition)

| | **PROCEDURE** | **FUNCTION** |
|---|---|---|
| Called with | `CALL p(...)` | `SELECT f(...)` or inside any query |
| Returns | nothing, or values through `INOUT`/`OUT` params | a value, a row, or a set of rows (`RETURNS TABLE`) |
| Use in `SELECT`/`WHERE` | no | yes |
| `COMMIT` / `ROLLBACK` inside | **yes** (when called outside an explicit transaction block) | no |
| Typical job | multi-step work: batch jobs, order processing | calculations and queries that return data |
| Exists since | PostgreSQL 11 | always |

## Real-world uses

- **Order processing** — insert order, reduce stock, create invoice.
- **Employee management** — salary, tax deduction, payslip.
- **Data validation** — check a record exists before inserting.
- **Audit logging** — write who changed sensitive data and when.

## Best practices

1. Keep each procedure **small and readable** (one job).
2. Handle errors properly (`EXCEPTION` block in PL/pgSQL, `TRY...CATCH` in SQL Server).
3. Prefer **set-based** SQL over cursors/loops.
4. Use **parameters** instead of hard-coded values (also protects against SQL injection).

**One line to remember:** Procedure = `CALL`, does work, can commit; function = `SELECT`, returns data.

---
← [SQL Performance Tuning](04-sql-performance-tuning.md) | [Section overview](README.md) · [Quick view](notes.md) | [Transactions](06-transactions.md) →
