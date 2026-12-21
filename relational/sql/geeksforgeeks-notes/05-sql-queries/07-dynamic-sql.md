# Dynamic SQL
> Part of **SQL Queries** (GeeksforGeeks SQL tutorial, section 5). Notes are in my own words.

**Static SQL** is written in full before the program runs. **Dynamic SQL** is a query that is **built as a text string while the program runs**, and then executed.

When you need it:
- the **table or column name** is only known at run time,
- the **filters** depend on what the user chose,
- the query shape changes with **conditions or program logic**.

## SQL Server form (the one usually taught)
```sql
-- no-run
-- SQL Server (T-SQL)
EXEC sp_executesql N'SELECT * FROM employees';
```
- `EXEC` – runs something.
- `sp_executesql` – a built-in **system stored procedure** that runs a SQL string.
- `N'...'` – the `N` makes the string **Unicode** (`NVARCHAR`).

Steps to build and run it in SQL Server:
1. **Declare** variables: one for the table name, one for the SQL text (both `NVARCHAR`).
2. **Assign** the table name.
3. **Build** the statement by joining text; wrap the name with `QUOTENAME()` so it is safely quoted.
4. **Execute** the text with `sp_executesql`.
```sql
-- no-run
-- SQL Server (T-SQL)
DECLARE @table_name NVARCHAR(128) = N'employees';
DECLARE @sql        NVARCHAR(MAX);

SET @sql = N'SELECT * FROM ' + QUOTENAME(@table_name);
EXEC sp_executesql @sql;

-- with a parameter (safe for user values)
SET @sql = N'SELECT * FROM employees WHERE department = @dept';
EXEC sp_executesql @sql, N'@dept NVARCHAR(30)', @dept = N'Sales';
```

## PostgreSQL form
PostgreSQL has no `sp_executesql`. Inside **PL/pgSQL** (a `DO` block or a function) you use:
- `EXECUTE <text>` – run a SQL string,
- `format()` – build the string safely:
  - `%I` = **identifier** (table/column name), quoted if needed (like `QUOTENAME`),
  - `%L` = **literal** (a value), put in single quotes with escaping,
  - `%s` = plain text, **no quoting** (dangerous with user input),
- `EXECUTE ... USING` – pass values as **parameters** `$1, $2` (like `sp_executesql` parameters).

| Job | SQL Server | PostgreSQL |
|---|---|---|
| Run a string | `EXEC sp_executesql @sql` | `EXECUTE sql_text` |
| Quote a name | `QUOTENAME(@t)` | `format('%I', t)` or `quote_ident(t)` |
| Quote a value | (use parameters) | `format('%L', v)` or `quote_literal(v)` |
| Parameters | `@p` + type list | `$1` + `USING v` |

### Example 1: table name chosen at run time
```sql
DROP TABLE IF EXISTS staff_2025, staff_2026 CASCADE;
CREATE TABLE staff_2025 (id INT, name VARCHAR(30));
CREATE TABLE staff_2026 (id INT, name VARCHAR(30));
INSERT INTO staff_2025 VALUES (1, 'Asha'), (2, 'Ravi');
INSERT INTO staff_2026 VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha');

DO $$
DECLARE
    yr        INT := 2026;
    tbl       TEXT;
    sql_text  TEXT;
    total     INT;
BEGIN
    tbl      := 'staff_' || yr;                              -- 1-2. decide the name
    sql_text := format('SELECT count(*) FROM %I', tbl);      -- 3. build safely
    RAISE NOTICE 'Running: %', sql_text;
    EXECUTE sql_text INTO total;                             -- 4. execute
    RAISE NOTICE '% has % rows', tbl, total;
END $$;
-- NOTICE:  Running: SELECT count(*) FROM staff_2026
-- NOTICE:  staff_2026 has 3 rows
```

### Example 2: a function that returns rows for any filter column
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(30), department VARCHAR(30), city VARCHAR(30));
INSERT INTO employees VALUES
    (1, 'Asha',  'Sales', 'Pune'),
    (2, 'Ravi',  'IT',    'Delhi'),
    (3, 'Neha',  'Sales', 'Delhi'),
    (4, 'Karan', 'IT',    'Pune');

CREATE OR REPLACE FUNCTION find_employees(col TEXT, val TEXT)
RETURNS TABLE (id INT, name VARCHAR) AS $$
BEGIN
    RETURN QUERY EXECUTE
        format('SELECT id, name FROM employees WHERE %I = $1 ORDER BY id', col)
        USING val;                      -- value passed as a parameter
END;
$$ LANGUAGE plpgsql;

SELECT * FROM find_employees('department', 'Sales');
--  id | name
-- ----+------
--   1 | Asha
--   3 | Neha

SELECT * FROM find_employees('city', 'Pune');
--  id | name
-- ----+-------
--   1 | Asha
--   4 | Karan
```

### Example 3: why `%s` (plain concatenation) is dangerous
A "name" typed by an attacker can change the meaning of the query. This is **SQL injection**.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(30));
INSERT INTO employees VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha');

DO $$
DECLARE
    user_input TEXT := $q$x' OR '1'='1$q$;     -- evil input
    n INT;
BEGIN
    -- UNSAFE: value pasted in as plain text
    EXECUTE format('SELECT count(*) FROM employees WHERE name = ''%s''', user_input) INTO n;
    RAISE NOTICE 'unsafe %%s matched % rows', n;

    -- SAFE: %L quotes and escapes the value
    EXECUTE format('SELECT count(*) FROM employees WHERE name = %L', user_input) INTO n;
    RAISE NOTICE 'safe %%L matched % rows', n;

    -- SAFE: parameter with USING
    EXECUTE 'SELECT count(*) FROM employees WHERE name = $1' INTO n USING user_input;
    RAISE NOTICE 'safe USING matched % rows', n;
END $$;
-- NOTICE:  unsafe %s matched 3 rows
-- NOTICE:  safe %L matched 0 rows
-- NOTICE:  safe USING matched 0 rows
```
The unsafe query became `... WHERE name = 'x' OR '1'='1'`, which is true for **every** row.

## Best practices
- **Use parameters** for values (`sp_executesql` parameters / `EXECUTE ... USING`).
- **Use dynamic SQL only when needed** – static SQL is faster and easier to read and maintain.
- **Validate and clean all user input**; quote names with `QUOTENAME` / `%I`.

## Advantages
- **Flexible** – one piece of code handles many situations.
- **Driven by user input** – filters and sorting chosen by the user.
- **Works with a changing schema** – tables/columns that are created or renamed at run time.

## Limitations
- **Performance** – building and planning the query every time can be slower than static SQL.
- **Security** – careless string building opens the door to **SQL injection**.
- **Debugging** – the final query text only exists at run time, so errors are harder to trace (tip: print it first, as in Example 1).

## In short
Dynamic SQL = build the query as text, then run it. Quote names with `%I`/`QUOTENAME`, pass values as parameters, never paste raw user input.

---
← [Delete Duplicate Rows](06-delete-duplicate-rows.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Employee Data Analysis](08-mini-project-employee-data-analysis.md) →
