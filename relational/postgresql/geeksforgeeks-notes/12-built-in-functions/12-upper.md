# UPPER()
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

**`UPPER(string)`** returns the string with every lowercase letter turned into **uppercase**.

Uses:
- **Standardise** text so it looks consistent (codes, brand names).
- **Case-insensitive** comparisons: compare `UPPER(col)` with an uppercase value.

## Syntax
```sql
-- no-run
UPPER(string)      -- string = text literal or column
```

## Example table and examples
```sql
DROP TABLE IF EXISTS product CASCADE;
CREATE TABLE product (
  product_id   int PRIMARY KEY,
  product_name text NOT NULL,
  brand        text NOT NULL
);
INSERT INTO product VALUES
  (1, 'inspiron 15',   'Dell'),
  (2, 'ThinkPad e14',  'lenovo'),
  (3, 'latitude 7440', 'DELL'),
  (4, 'Pavilion x360', 'hp'),
  (5, 'vostro 3520',   'dell');

-- Example 1: product names in capitals
SELECT UPPER(product_name) AS upper_product_name
FROM product ORDER BY product_name;
--  upper_product_name
-- --------------------
--  INSPIRON 15
--  LATITUDE 7440
--  PAVILION X360
--  THINKPAD E14
--  VOSTRO 3520

-- Example 2: brand names in capitals
SELECT UPPER(brand) AS upper_brand
FROM product ORDER BY brand, product_id;
--  upper_brand
-- -------------
--  DELL
--  DELL
--  DELL
--  HP
--  LENOVO

-- Example 3: UPPER in WHERE -> finds Dell however it was typed
SELECT product_name, brand
FROM product
WHERE UPPER(brand) = 'DELL'
ORDER BY product_id;
--  product_name  | brand
-- ---------------+-------
--  inspiron 15   | Dell
--  latitude 7440 | DELL
--  vostro 3520   | dell
```
Without `UPPER`, `WHERE brand = 'DELL'` would find only one row.

## Related (my addition)
```sql
SELECT INITCAP('pavilion x360 by hp') AS title_case,       -- first letter of each word capital
       'Dell' ILIKE 'dell'               AS ilike_match;     -- Postgres-only case-insensitive LIKE
--      title_case      | ilike_match
-- ---------------------+-------------
--  Pavilion X360 By Hp | t
```
Speed tip: `WHERE UPPER(brand) = 'DELL'` cannot use a normal index on `brand`. Create an **expression index** `CREATE INDEX ON product (UPPER(brand));` (see section 13).

**One line to remember:** `UPPER` turns letters into capitals; `UPPER(col) = 'X'` gives a case-insensitive match.

---
← [FORMAT()](11-format.md) | [Section overview](README.md) · [Quick view](notes.md) | [LOWER()](13-lower.md) →
