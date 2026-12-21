# SUM()
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

**`SUM(column)`** adds up all **non-NULL** values of a numeric column.

Uses:
- Total of a numeric column (total sales, total marks).
- Totals per group with `GROUP BY`.
- Summary/report queries.

## Syntax
```sql
-- no-run
SELECT SUM(column_name) FROM table_name;
```
- `SUM()` – adds the non-NULL values.
- `column_name` – the numeric column to add.
- `table_name` – where the values come from.

## Examples
```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (
  sale_id  int PRIMARY KEY,
  item     text NOT NULL,
  category text NOT NULL,
  amount   numeric(10,2)
);
INSERT INTO sales VALUES
  (1, 'Rice 5kg',   'Grocery',     450.00),
  (2, 'Dal 1kg',    'Grocery',     160.00),
  (3, 'Kettle',     'Electronics', 1299.00),
  (4, 'Bulb',       'Electronics', 99.50),
  (5, 'Notebook',   'Stationery',  60.00),
  (6, 'Pen (free)', 'Stationery',  NULL);

-- Example 1: total sales amount
SELECT SUM(amount) AS total_sales FROM sales;
--  total_sales
-- -------------
--      2068.50

-- Example 2: total per category
SELECT category, SUM(amount) AS total_sales
FROM sales
GROUP BY category
ORDER BY category;
--   category   | total_sales
-- -------------+-------------
--  Electronics |     1398.50
--  Grocery     |      610.00
--  Stationery  |       60.00
```

## SUM and NULL (my addition)
- NULL values are **skipped** (Pen above adds nothing).
- If **every** value is NULL, or there are **no rows**, `SUM` returns **NULL**, not 0. Wrap it: **`COALESCE(SUM(x), 0)`**.
- `SUM` of `int` returns `bigint`; of `bigint` returns `numeric` (so it doesn't overflow).
```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (sale_id int, category text, amount numeric(10,2));
INSERT INTO sales VALUES (1, 'Grocery', 450), (2, 'Toys', NULL);

SELECT SUM(amount)              AS toys_raw,
       COALESCE(SUM(amount), 0) AS toys_safe
FROM sales WHERE category = 'Toys';
--  toys_raw | toys_safe
-- ----------+-----------
--           |         0

SELECT pg_typeof(SUM(1::int)) AS sum_int_type, pg_typeof(SUM(1::bigint)) AS sum_bigint_type;
--  sum_int_type | sum_bigint_type
-- --------------+-----------------
--  bigint       | numeric
```

**One line to remember:** `SUM` adds non-NULL values; use `COALESCE(SUM(x), 0)` when "nothing" should mean 0.

---
← [MIN()](05-min.md) | [Section overview](README.md) · [Quick view](notes.md) | [ROW_NUMBER()](07-row-number.md) →
