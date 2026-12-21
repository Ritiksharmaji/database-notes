# MIN()
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

**`MIN(column)`** returns the **smallest** value in a column. Same rules as `MAX`, in reverse: ignores NULLs, works on numbers, dates and text, often used with `GROUP BY`.

Common uses:
- Find the **earliest** date (first order, first login).
- Find the minimum value **per group**.
- Build summary reports with other aggregates.

## Syntax
```sql
-- no-run
SELECT MIN(column_name) FROM table_name [GROUP BY column];
```
- `MIN()` – returns the smallest value.
- `column_name` – the column to look at.
- `GROUP BY` – optional; makes groups first, then `MIN` runs per group.

## Working
```
products                         MIN(price) per category
+-----------+-------------+-------+        +-------------+-------+
| name      | category    | price |        | category    | min   |
+-----------+-------------+-------+        +-------------+-------+
| Keyboard  | Accessories |  1200 | --+    | Accessories |   450 |
| Mouse     | Accessories |   450 | --+--> | Laptops     | 42000 |
| Notebook  | Laptops     | 55000 | --+    +-------------+-------+
| Ultrabook | Laptops     | 42000 | --+
+-----------+-------------+-------+
```

## Examples
```sql
DROP TABLE IF EXISTS products CASCADE;
CREATE TABLE products (
  product_id   int PRIMARY KEY,
  product_name text NOT NULL,
  category     text NOT NULL,
  price        numeric(10,2) NOT NULL
);
INSERT INTO products VALUES
  (1, 'Keyboard',  'Accessories',  1200),
  (2, 'Mouse',     'Accessories',   450),
  (3, 'Notebook',  'Laptops',     55000),
  (4, 'Ultrabook', 'Laptops',     42000),
  (5, 'Earbuds',   'Audio',        1800),
  (6, 'Speaker',   'Audio',        3500);

-- Example 1: lowest price overall
SELECT MIN(price) AS minimum_price FROM products;
--  minimum_price
-- ---------------
--         450.00

-- Example 2: lowest price in each category
SELECT category, MIN(price) AS minimum_price
FROM products
GROUP BY category
ORDER BY category;
--   category   | minimum_price
-- -------------+---------------
--  Accessories |        450.00
--  Audio       |       1800.00
--  Laptops     |      42000.00

-- Example 3: alphabetically first product name
SELECT MIN(product_name) AS first_product FROM products;
--  first_product
-- ---------------
--  Earbuds
```
Note (my addition): text comparison follows the column's **collation**. With most collations `'apple'` and `'Apple'` sort close together; with the `"C"` collation all capitals come before all small letters. Compare `MIN(x COLLATE "C")` if you need byte order.

**One line to remember:** `MIN` gives the smallest value — lowest number, earliest date, first text.

---
← [MAX()](04-max.md) | [Section overview](README.md) · [Quick view](notes.md) | [SUM()](06-sum.md) →
