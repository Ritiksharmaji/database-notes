# CAST and the :: operator
> Part of **Conditionals and Control Flow** (GeeksforGeeks PostgreSQL tutorial, section 8). Notes are in my own words.

**Casting** means **converting a value from one data type to another**, for example the text `'250'` to the integer `250`.

Why you need it:
- to do **calculations** on values stored as text,
- to **format** results in the type you want (for example a whole number, a date),
- to make two values of **different types compatible** (compare, join, `UNION`, `COALESCE`).
- It also makes the query **clear**: the reader sees exactly which type you expect.

## Syntax
Two ways, same result:

```sql
-- no-run
CAST(expression AS data_type)      -- SQL standard, works in every database
expression::data_type              -- PostgreSQL shorthand
```

| Part | Meaning |
|---|---|
| `expression` | the value or column to convert |
| `data_type` | the type you want: `INTEGER`, `NUMERIC`, `TEXT`, `DATE`, `BOOLEAN` ... |

## Working: sample table
A `gadgets` table where the **price was stored as text** (a common real-world mistake).

```sql
DROP TABLE IF EXISTS gadgets CASCADE;
CREATE TABLE gadgets (
    gadget_id   INT PRIMARY KEY,
    gadget_name TEXT,
    price       TEXT
);
INSERT INTO gadgets VALUES
 (1, 'Keyboard', '1200'),
 (2, 'Webcam',   '2750'),
 (3, 'USB Hub',  '899');

-- Example 1: basic CAST -> text to integer
SELECT gadget_name, CAST(price AS INTEGER) AS price_int
FROM gadgets ORDER BY gadget_id;
--  gadget_name | price_int
-- -------------+-----------
--  Keyboard    |      1200
--  Webcam      |      2750
--  USB Hub     |       899
-- (3 rows)

-- Example 2: CAST, then do arithmetic (add 500 delivery charge)
SELECT gadget_name, CAST(price AS INTEGER) + 500 AS price_with_delivery
FROM gadgets ORDER BY gadget_id;
--  gadget_name | price_with_delivery
-- -------------+---------------------
--  Keyboard    |                1700
--  Webcam      |                3250
--  USB Hub     |                1399
-- (3 rows)

-- Example 3: the same with the :: operator
SELECT gadget_name, price::INTEGER + 500 AS price_with_delivery
FROM gadgets ORDER BY gadget_id;
--  gadget_name | price_with_delivery
-- -------------+---------------------
--  Keyboard    |                1700
--  Webcam      |                3250
--  USB Hub     |                1399
-- (3 rows)
```

In Example 2 the **cast happens first**, then `+ 500`. Without the cast, `price + 500` would mean "text + number", which Postgres refuses:

```sql
-- no-run
DROP TABLE IF EXISTS gadgets CASCADE;
CREATE TABLE gadgets (gadget_id INT PRIMARY KEY, gadget_name TEXT, price TEXT);
INSERT INTO gadgets VALUES (1, 'Keyboard', '1200');
SELECT price + 500 FROM gadgets;
-- ERROR: operator does not exist: text + integer
-- LINE 1: SELECT price + 500 FROM gadgets;
--                      ^
-- HINT: No operator matches the given name and argument types. You might need to add explicit type casts.
```

## More casts you will meet (my addition)
```sql
SELECT '2026-12-21'::date              AS a_date,
       '2026-12-21'::date + 10         AS ten_days_later,
       '19.6'::numeric::int            AS rounded,      -- numeric -> int ROUNDS
       19.6::int                       AS also_rounded,
       7 / 2                           AS int_division,
       7::numeric / 2                  AS real_division,
       'yes'::boolean                  AS a_bool,
       42::text || ' items'            AS text_join,
       pg_typeof('3.5'::numeric)       AS type_name;
--    a_date   | ten_days_later | rounded | also_rounded | int_division |   real_division    | a_bool | text_join | type_name
-- ------------+----------------+---------+--------------+--------------+--------------------+--------+-----------+-----------
--  2026-12-21 | 2026-12-31     |      20 |           20 |            3 | 3.5000000000000000 | t      | 42 items  | numeric
-- (1 row)
```

Watch out:
- `int / int` is **integer division** (`7 / 2 = 3`). Cast one side to `numeric` for `3.5`.
- Casting a decimal **number** to `int` **rounds**; but casting decimal **text** straight to `int` is an error:

```sql
-- no-run
SELECT '19.6'::int;
-- ERROR: invalid input syntax for type integer: "19.6"
-- LINE 1: SELECT '19.6'::int;
--                ^
SELECT 'abc'::int;
-- ERROR: invalid input syntax for type integer: "abc"
-- LINE 1: SELECT 'abc'::int;
--                ^
```

- `pg_typeof(x)` tells you the type of any value — handy when debugging casts.
- For **formatted** text like `'21/12/2026'`, use `to_date('21/12/2026', 'DD/MM/YYYY')` instead of a cast; `to_char(value, format)` goes the other way.

```sql
SELECT to_date('21/12/2026', 'DD/MM/YYYY') AS parsed,
       to_char(DATE '2026-12-21', 'DD Mon YYYY') AS formatted,
       to_char(1234567.5, 'FM9,999,999.00') AS money_text;
--    parsed   |  formatted  |  money_text
-- ------------+-------------+--------------
--  2026-12-21 | 21 Dec 2026 | 1,234,567.50
-- (1 row)
```

| | PostgreSQL | MySQL | SQL Server |
|---|---|---|---|
| Standard cast | `CAST(x AS INTEGER)` | `CAST(x AS SIGNED)` | `CAST(x AS INT)` |
| Shorthand | `x::integer` | — | `CONVERT(INT, x)` |
| Safe cast (NULL on failure) | none built in | — | `TRY_CAST(x AS INT)` |

## One line to remember
`CAST(x AS type)` and `x::type` do the same conversion; cast **before** doing maths on text, and cast to `numeric` to avoid integer division.

See also: [SQL notes — Data Type Conversion](../../../sql/geeksforgeeks-notes/08-sql-functions/notes.md)

---
← [NULLIF](03-nullif.md) | [Section overview](README.md) · [Quick view](notes.md) | [PL/pgSQL basics for this section (my addition)](05-pl-pgsql-basics-for-this-section.md) →
