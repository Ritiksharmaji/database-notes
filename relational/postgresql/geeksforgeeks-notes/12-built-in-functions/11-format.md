# FORMAT()
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

**`FORMAT(format_string, value_1, value_2, ...)`** builds a string from a **template** with **placeholders**, a bit like `printf` in C. Useful for messages, custom output and **building dynamic SQL safely**.

## Syntax
```sql
-- no-run
SELECT FORMAT(format_string, value_1, value_2, ...);
```
- `format_string` – the template text containing specifiers like `%s`.
- `value_1, value_2, ...` – values that fill the placeholders, in order.

## Common format specifiers
| Specifier | Inserts the value as | Example output for `O'Brien` |
|---|---|---|
| `%s` | plain **string** (NULL → empty string) | `O'Brien` |
| `%I` | SQL **identifier** (table/column name), double-quoted **only if needed** | `"O'Brien"` |
| `%L` | SQL **literal**, single-quoted and escaped (NULL → `NULL` without quotes) | `'O''Brien'` |
| `%%` | a literal `%` sign (my addition) | `%` |

### Example: format a simple string
```sql
SELECT FORMAT('Welcome to %s!', 'PostgreSQL') AS msg;
--          msg
-- ----------------------
--  Welcome to PostgreSQL!
```

## Working: FORMAT with table data
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (
  customer_id int PRIMARY KEY,
  first_name  text NOT NULL,
  last_name   text NOT NULL,
  city        text
);
INSERT INTO customers VALUES
  (101, 'Asha',  'Rao',   'Pune'),
  (102, 'Ravi',  'Kumar', 'Delhi'),
  (103, 'Neha',  'Singh', NULL);

-- each %s is replaced by the next argument
SELECT FORMAT('%s %s', first_name, last_name) AS full_name
FROM customers ORDER BY customer_id;
--  full_name
-- ------------
--  Asha Rao
--  Ravi Kumar
--  Neha Singh

-- NULL with %s becomes an empty string (my addition)
SELECT FORMAT('%s lives in [%s]', first_name, city) AS line
FROM customers ORDER BY customer_id;
--          line
-- ----------------------
--  Asha lives in [Pune]
--  Ravi lives in [Delhi]
--  Neha lives in []
```

## Position specifiers (`%1$s`, `%2$s`)
`%n$s` means "use argument number **n**". This lets you **reuse** an argument or change the order.
```sql
SELECT FORMAT('%1$s bought a %2$s. %1$s gave it 5 stars.', 'Karan', 'tablet') AS review;
--                      review
-- -------------------------------------------------
--  Karan bought a tablet. Karan gave it 5 stars.
```

## Building a dynamic SQL statement
```sql
SELECT FORMAT('SELECT * FROM %I WHERE customer_id = %L;', 'customers', 101)    AS q1,
       FORMAT('SELECT * FROM %I WHERE name = %L;', 'Order Items', 'O''Brien') AS q2;
--                         q1                         |                          q2
-- ----------------------------------------------------+------------------------------------------------------
--  SELECT * FROM customers WHERE customer_id = '101'; | SELECT * FROM "Order Items" WHERE name = 'O''Brien';
```
- `%I` left `customers` alone (a normal name) but **double-quoted** `"Order Items"` (it has a space).
- `%L` wrapped the value in single quotes and **doubled** the inner quote. This is what protects you from **SQL injection** when building SQL text.

Running the built SQL with `EXECUTE` in PL/pgSQL (my addition):
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, first_name text);
INSERT INTO customers VALUES (101, 'Asha'), (102, 'Ravi');

DO $$
DECLARE
  tbl  text := 'customers';
  n    bigint;
BEGIN
  EXECUTE FORMAT('SELECT COUNT(*) FROM %I WHERE customer_id >= %L', tbl, 102) INTO n;
  RAISE NOTICE 'rows found: %', n;
END $$;
-- NOTICE:  rows found: 1
```

## Width and flags (my addition)
`%[position][flags][width]type`. Width pads the value with spaces; the `-` flag makes it **left-aligned**.
```sql
SELECT FORMAT('|%10s|', 'Asha')  AS right_aligned,
       FORMAT('|%-10s|', 'Asha') AS left_aligned,
       FORMAT('%s%% done', 75)   AS percent;
--  right_aligned | left_aligned | percent
-- ---------------+--------------+----------
--  |      Asha|  | |Asha      | | 75% done
```

**One line to remember:** `FORMAT` fills `%s` (text), `%I` (identifier) and `%L` (literal) placeholders; `%I`/`%L` make dynamic SQL safe.

---
← [CONCAT()](10-concat.md) | [Section overview](README.md) · [Quick view](notes.md) | [UPPER()](12-upper.md) →
