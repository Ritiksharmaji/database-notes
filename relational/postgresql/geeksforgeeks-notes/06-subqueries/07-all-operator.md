# ALL Operator
> Part of **Subqueries** (GeeksforGeeks PostgreSQL tutorial, section 6). Notes are in my own words.

**ALL** compares one value with **every value** in a set (subquery or array). The result is TRUE only if the comparison is TRUE for **all** of them.

Key points:
- Works with `=`, `>`, `<`, `>=`, `<=`, `<>`.
- Most often used with a **subquery**; Postgres also accepts an **array**.

## Syntax
```sql
-- no-run
SELECT columns
FROM   table_name
WHERE  expression comparison_operator ALL (subquery);    -- or ALL (array)
```
- `expression` - the value being compared.
- `comparison_operator` - one of `=`, `>`, `<`, `>=`, `<=`, `<>`.
- `ALL` - TRUE only if **every** comparison is TRUE.
- `subquery` - must return **exactly one column**.

## What each form means
| Condition | Same as | Plain words |
|---|---|---|
| `x > ALL (set)` | `x > MAX(set)` | bigger than the biggest |
| `x < ALL (set)` | `x < MIN(set)` | smaller than the smallest |
| `x <> ALL (set)` | `x NOT IN (set)` | different from every value |
| `x = ALL (set)` | - | true only if every value in the set equals x |

## Examples
```sql
DROP TABLE IF EXISTS products CASCADE;
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE products (product_id int PRIMARY KEY, product_name text, price int);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_name text, order_amount int);
INSERT INTO products VALUES (1, 'Pen', 20), (2, 'Notebook', 60), (3, 'Backpack', 1500), (4, 'Lamp', 900);
INSERT INTO orders VALUES
  (101, 'Asha',   2500),
  (102, 'Ravi',    900),
  (103, 'Neha',  12000),
  (104, 'Karan',  1600),
  (105, 'Diya',   1800),
  (106, 'Om',      700);

-- Example 1: ALL with an array - order bigger than both 2000 and 10000
SELECT * FROM orders WHERE order_amount > ALL (ARRAY[2000, 10000]);
--  order_id | customer_name | order_amount
-- ----------+---------------+--------------
--       103 | Neha          |        12000

-- Example 2: ALL with a subquery - order bigger than every product price (> 1500)
SELECT customer_name, order_amount
FROM orders
WHERE order_amount > ALL (SELECT price FROM products)
ORDER BY order_id;
--  customer_name | order_amount
-- ---------------+--------------
--  Asha          |         2500
--  Neha          |        12000
--  Karan         |         1600
--  Diya          |         1800

-- Example 3: NOT with ALL. Careful - these two look alike but ask different things.
-- (a) NOT (amount <> ALL prices)  =  amount equals SOME price  =  amount IN prices
SELECT customer_name, order_amount
FROM orders
WHERE NOT (order_amount <> ALL (SELECT price FROM products));
--  customer_name | order_amount
-- ---------------+--------------
--  Ravi          |          900

-- (b) NOT (amount > ALL prices)  =  amount is NOT bigger than every price (<= 1500)
SELECT customer_name, order_amount
FROM orders
WHERE NOT (order_amount > ALL (SELECT price FROM products))
ORDER BY order_id;
--  customer_name | order_amount
-- ---------------+--------------
--  Ravi          |          900
--  Om            |          700

-- Example 4: ALL combined with another condition
SELECT customer_name, order_amount
FROM orders
WHERE order_amount >= ALL (SELECT price FROM products)
  AND order_id > 102
ORDER BY order_id;
--  customer_name | order_amount
-- ---------------+--------------
--  Neha          |        12000
--  Karan         |         1600
--  Diya          |         1800
```
About Example 3: the idea "orders that are **not greater than all** product prices" is query (b). Query (a), with `<>`, is a different question ("does the amount match some price?"). Pick the operator inside `NOT (...)` carefully.

## The empty-set trap (my addition)
If the subquery returns **no rows**, `x op ALL (...)` is **TRUE** for every x ("all of nothing" is vacuously true). This can return rows you did not expect.
```sql
DROP TABLE IF EXISTS products CASCADE;
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE products (product_id int PRIMARY KEY, category text, price int);
CREATE TABLE orders (order_id int PRIMARY KEY, order_amount int);
INSERT INTO products VALUES (1, 'Books', 500), (2, 'Books', 800);
INSERT INTO orders VALUES (101, 100), (102, 1000);

-- no product is in 'Toys', so the subquery is empty and EVERY order passes
SELECT order_id FROM orders
WHERE order_amount > ALL (SELECT price FROM products WHERE category = 'Toys')
ORDER BY order_id;
--  order_id
-- ----------
--       101
--       102

-- MAX() of an empty set is NULL, and "> NULL" is never true - the opposite behaviour
SELECT order_id FROM orders
WHERE order_amount > (SELECT MAX(price) FROM products WHERE category = 'Toys');
--  order_id
-- ----------
-- (0 rows)
```

| Set is... | `x > ANY (set)` | `x > ALL (set)` |
|---|---|---|
| empty | FALSE | TRUE |
| has values, no NULL | x > min | x > max |
| contains a NULL | TRUE if some value is beaten, else NULL | FALSE if some value is not beaten, else NULL |

One line to remember: ALL = "true for every value"; `> ALL` is "bigger than the maximum", and ALL over an empty set is always TRUE.

---
← [ANY Operator](06-any-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [ANY and ALL with arrays (my addition)](08-any-and-all-with-arrays.md) →
