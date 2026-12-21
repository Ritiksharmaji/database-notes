# COALESCE
> Part of **Conditionals and Control Flow** (GeeksforGeeks PostgreSQL tutorial, section 8). Notes are in my own words.

**`COALESCE`** takes a list of values and returns the **first one that is not `NULL`**. It is the standard way to **replace `NULL` with a fallback value**.

Why it helps:
- Query results become **cleaner** (no surprise `NULL`s).
- Queries are **easier to read and maintain** than long `CASE ... IS NULL` checks.
- Working with **nullable columns** (columns that may be empty) becomes simple.

## Syntax
```sql
-- no-run
COALESCE(expression_1, expression_2, ..., expression_n)
```

| Argument | Role |
|---|---|
| `expression_1` | checked first; if it is not `NULL`, it is the answer |
| `expression_2` ... | checked **only if** everything before it was `NULL` |
| `expression_n` | the last fallback; returned only if all earlier ones are `NULL` (if it is `NULL` too, the result is `NULL`) |

Postgres stops at the first non-`NULL` argument and **does not evaluate the rest** (short-circuit). (my addition)

## Working: sample table
A `bills` table. Some items have a discount, one has **no discount recorded** (`NULL`).

```sql
DROP TABLE IF EXISTS bills CASCADE;
CREATE TABLE bills (
    bill_id  INT PRIMARY KEY,
    item     TEXT,
    amount   NUMERIC(8,2),
    discount NUMERIC(8,2)
);
INSERT INTO bills VALUES
 (1, 'Laptop bag', 1500, 200),
 (2, 'Headphones', 2400, 300),
 (3, 'Tea',          80, NULL),
 (4, 'Mouse',       650,  50);

-- Example 1: final bill WITHOUT COALESCE -> the NULL discount ruins one row
SELECT item, amount, discount, amount - discount AS final_bill
FROM bills ORDER BY bill_id;
--     item    | amount  | discount | final_bill
-- ------------+---------+----------+------------
--  Laptop bag | 1500.00 |   200.00 |    1300.00
--  Headphones | 2400.00 |   300.00 |    2100.00
--  Tea        |   80.00 |          |
--  Mouse      |  650.00 |    50.00 |     600.00
-- (4 rows)

-- Example 2: final bill WITH COALESCE -> treat a missing discount as 0
SELECT item, amount, discount, amount - COALESCE(discount, 0) AS final_bill
FROM bills ORDER BY bill_id;
--     item    | amount  | discount | final_bill
-- ------------+---------+----------+------------
--  Laptop bag | 1500.00 |   200.00 |    1300.00
--  Headphones | 2400.00 |   300.00 |    2100.00
--  Tea        |   80.00 |          |      80.00
--  Mouse      |  650.00 |    50.00 |     600.00
-- (4 rows)

-- Example 3: the same result written with CASE
SELECT item,
       amount - CASE WHEN discount IS NULL THEN 0 ELSE discount END AS final_bill
FROM bills ORDER BY bill_id;
--     item    | final_bill
-- ------------+------------
--  Laptop bag |    1300.00
--  Headphones |    2100.00
--  Tea        |      80.00
--  Mouse      |     600.00
-- (4 rows)
```

What we learn:
1. **Any arithmetic with `NULL` gives `NULL`** — `80 - NULL` is `NULL`, so "Tea" had no final bill in Example 1.
2. `COALESCE(discount, 0)` swaps the `NULL` for `0`, so every row has a bill.
3. `CASE WHEN discount IS NULL THEN 0 ELSE discount END` does exactly the same; `COALESCE` is just **shorter and easier to read**. In fact Postgres treats `COALESCE(a, b)` like that `CASE`.

## More COALESCE patterns (my addition)
```sql
DROP TABLE IF EXISTS contacts CASCADE;
CREATE TABLE contacts (name TEXT, mobile TEXT, office_phone TEXT, email TEXT);
INSERT INTO contacts VALUES
 ('Asha',  '98100-11111', NULL,          'asha@mail.com'),
 ('Ravi',  NULL,          '0120-555123', NULL),
 ('Neha',  NULL,          NULL,          'neha@mail.com'),
 ('Karan', NULL,          NULL,          NULL);

-- first available way to reach each person (more than two arguments)
SELECT name, COALESCE(mobile, office_phone, email, 'no contact') AS reach_by
FROM contacts ORDER BY name;
--  name  |   reach_by
-- -------+---------------
--  Asha  | 98100-11111
--  Karan | no contact
--  Neha  | neha@mail.com
--  Ravi  | 0120-555123
-- (4 rows)
```

All arguments must be of **one common type**. `COALESCE(some_int, 'none')` fails because `'none'` is not a number — cast the number to text first:

```sql
-- no-run
SELECT COALESCE(NULL::int, 'none');
-- ERROR: invalid input syntax for type integer: "none"
-- LINE 1: SELECT COALESCE(NULL::int, 'none');
--                                    ^
```
```sql
SELECT COALESCE(NULL::int::text, 'none') AS fixed;
--  fixed
-- -------
--  none
-- (1 row)
```

| Database | "first non-NULL" function |
|---|---|
| PostgreSQL | `COALESCE` (standard) |
| MySQL | `COALESCE`, `IFNULL(a, b)` |
| SQL Server | `COALESCE`, `ISNULL(a, b)` |
| Oracle | `COALESCE`, `NVL(a, b)` |

## One line to remember
`COALESCE(a, b, c)` returns the first non-`NULL` argument — use it to give `NULL`s a sensible default before doing maths or display.

---
← [CASE](01-case.md) | [Section overview](README.md) · [Quick view](notes.md) | [NULLIF](03-nullif.md) →
