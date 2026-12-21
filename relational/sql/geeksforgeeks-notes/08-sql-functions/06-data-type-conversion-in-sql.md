# Data Type Conversion in SQL
> Part of **SQL Functions** (GeeksforGeeks SQL tutorial, section 8). Notes are in my own words.

**Data type conversion** means changing a value from one type to another (number ↔ text ↔ date) so an operation can work, or so it is shown the way you want.

Two kinds:
| Kind | Who does it | Example |
|---|---|---|
| **Implicit** | the database, automatically, when the types are compatible | `10 + 5.5` → numeric |
| **Explicit** | you, with `CAST()` (or `::` in Postgres) | `CAST('15000' AS integer)` |

## Implicit conversion
```sql
SELECT 10 + 5.5          AS result,   pg_typeof(10 + 5.5) AS result_type,
       '5' + 3           AS text_lit, pg_typeof('5' + 3)  AS lit_type;
--  result | result_type | text_lit | lit_type
-- --------+-------------+----------+---------
--    15.5 | numeric     |        8 | integer
```
The integer 10 is promoted to numeric. The **untyped literal** `'5'` is read as an integer.

Rules differ between databases. Postgres is **strict**: a real `text` value is not silently turned into a number.
```sql
-- no-run
SELECT 1 + '2'::text;
-- ERROR:  operator does not exist: integer + text
-- (MySQL would quietly return 3)
```

## Explicit conversion with CAST
Syntax: `CAST(expression AS data_type)` — `expression` is the value/column, `data_type` is the target type.
```sql
SELECT CAST('15000' AS integer)       AS salary_int,     -- string -> integer
       CAST(15000 AS varchar(20))     AS salary_text,    -- integer -> string
       CAST('2026-09-29' AS date)     AS joining_date,   -- string -> date
       '42'::int + 1                  AS pg_shortcut,    -- :: is Postgres-only (my addition)
       CAST(9.99 AS integer)          AS rounds_not_cuts,
       CAST('t' AS boolean)           AS flag;
--  salary_int | salary_text | joining_date | pg_shortcut | rounds_not_cuts | flag
-- ------------+-------------+--------------+-------------+-----------------+------
--       15000 | 15000       | 2026-09-29   |          43 |              10 | t
```
Note: casting 9.99 to integer **rounds** to 10 in Postgres (it does not cut).

A bad value fails the whole query:
```sql
-- no-run
SELECT CAST('abc' AS integer);
-- ERROR:  invalid input syntax for type integer: "abc"
```

## Conversion functions with a format (my addition)
| Need | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| text → date with pattern | `STR_TO_DATE(s, '%d/%m/%Y')` | `CONVERT(date, s, 103)` | `to_date(s, 'DD/MM/YYYY')` |
| number → formatted text | `FORMAT(n, 2)` | `FORMAT(n, 'N2')` | `to_char(n, 'FM9,999.00')` |
| text → number | `CAST(s AS DECIMAL)` | `TRY_CAST(s AS int)` | `to_number(s, '9G999D99')` |

```sql
SELECT to_date('15/03/2026', 'DD/MM/YYYY')    AS d,
       to_number('1,250.50', '9G999D99')      AS n;
--      d      |    n
-- ------------+---------
--  2026-03-15 | 1250.50
```

**In short:** implicit = automatic and rule-based (strict in Postgres); explicit = `CAST(x AS type)` or `x::type`.

---
← [Working With JSON in SQL](05-working-with-json-in-sql.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL LTRIM() Function](07-sql-ltrim-function.md) →
