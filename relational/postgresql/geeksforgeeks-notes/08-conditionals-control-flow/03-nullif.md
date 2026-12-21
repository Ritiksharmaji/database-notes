# NULLIF
> Part of **Conditionals and Control Flow** (GeeksforGeeks PostgreSQL tutorial, section 8). Notes are in my own words.

**`NULLIF(a, b)`** compares two values:
- if they are **equal**, it returns **`NULL`**;
- if they are **different**, it returns the **first value `a`**.

It is like the opposite of `COALESCE`: `COALESCE` turns `NULL` **into** a value, `NULLIF` turns a value **into** `NULL`.

Where it is useful:
- replacing a special value (like `0` or an empty string `''`) with `NULL` in the output,
- **avoiding "division by zero"** errors,
- keeping conditional logic short and readable.

## Syntax
```sql
-- no-run
NULLIF(argument_1, argument_2)
```

| Argument | Role |
|---|---|
| `argument_1` | the value that is returned when the two are **not** equal |
| `argument_2` | the value it is compared with |

It is the same as `CASE WHEN argument_1 = argument_2 THEN NULL ELSE argument_1 END`. (my addition)

## Examples 1–3: numbers and strings
```sql
SELECT NULLIF(25, 25) AS same_numbers,          -- equal     -> NULL
       NULLIF(25, 10) AS different_numbers,     -- different -> first value
       NULLIF('Asha', 'Asha') AS same_text,
       NULLIF('Asha', 'Ravi') AS different_text;
--  same_numbers | different_numbers | same_text | different_text
-- --------------+-------------------+-----------+----------------
--               |                25 |           | Asha
-- (1 row)
```

(psql shows `NULL` as an empty cell.)

## Example 4: avoid division by zero
Average price per unit = revenue / units. One product sold **0 units**, which would crash the query.

```sql
-- no-run
DROP TABLE IF EXISTS product_sales CASCADE;
CREATE TABLE product_sales (product TEXT, revenue NUMERIC(10,2), units INT);
INSERT INTO product_sales VALUES ('Pen', 500, 50), ('Ink', 0, 0), ('Bag', 3600, 4);
SELECT product, revenue / units AS per_unit FROM product_sales;
-- ERROR: division by zero
```

With `NULLIF(units, 0)`, a zero becomes `NULL`, and dividing by `NULL` just gives `NULL` (no error):

```sql
DROP TABLE IF EXISTS product_sales CASCADE;
CREATE TABLE product_sales (product TEXT, revenue NUMERIC(10,2), units INT);
INSERT INTO product_sales VALUES ('Pen', 500, 50), ('Ink', 0, 0), ('Bag', 3600, 4);

SELECT product, revenue, units,
       revenue / NULLIF(units, 0) AS per_unit
FROM product_sales ORDER BY product;
--  product | revenue | units |       per_unit
-- ---------+---------+-------+----------------------
--  Bag     | 3600.00 |     4 | 900.0000000000000000
--  Ink     |    0.00 |     0 |
--  Pen     |  500.00 |    50 |  10.0000000000000000
-- (3 rows)

-- (my addition) combine with COALESCE to show 0 instead of an empty cell
SELECT product,
       COALESCE(revenue / NULLIF(units, 0), 0) AS per_unit
FROM product_sales ORDER BY product;
--  product |       per_unit
-- ---------+----------------------
--  Bag     | 900.0000000000000000
--  Ink     |                    0
--  Pen     |  10.0000000000000000
-- (3 rows)
```

## Example 5: show zero bonuses as NULL
```sql
DROP TABLE IF EXISTS bonuses CASCADE;
CREATE TABLE bonuses (emp_name TEXT, bonus NUMERIC(8,2));
INSERT INTO bonuses VALUES ('Asha', 5000), ('Ravi', 0), ('Neha', 2500), ('Karan', 0);

SELECT emp_name, bonus, NULLIF(bonus, 0) AS bonus_or_null
FROM bonuses ORDER BY emp_name;
--  emp_name |  bonus  | bonus_or_null
-- ----------+---------+---------------
--  Asha     | 5000.00 |       5000.00
--  Karan    |    0.00 |
--  Neha     | 2500.00 |       2500.00
--  Ravi     |    0.00 |
-- (4 rows)

-- why it is useful: AVG ignores NULLs, so this is the average of REAL bonuses only
SELECT avg(bonus) AS avg_all, avg(NULLIF(bonus, 0)) AS avg_non_zero FROM bonuses;
--         avg_all        |     avg_non_zero
-- -----------------------+-----------------------
--  1875.0000000000000000 | 3750.0000000000000000
-- (1 row)
```

## Empty strings to NULL (my addition)
Forms often save `''` instead of `NULL`. `COALESCE` alone does not help because `''` is not `NULL`:

```sql
SELECT COALESCE('', 'n/a')          AS coalesce_only,
       COALESCE(NULLIF('', ''), 'n/a') AS nullif_then_coalesce;
--  coalesce_only | nullif_then_coalesce
-- ---------------+----------------------
--                | n/a
-- (1 row)
```

## One line to remember
`NULLIF(a, b)` = `NULL` if `a = b`, else `a`; the classic use is `x / NULLIF(y, 0)` to avoid division by zero.

---
← [COALESCE](02-coalesce.md) | [Section overview](README.md) · [Quick view](notes.md) | [CAST and the :: operator](04-cast-and-the-operator.md) →
