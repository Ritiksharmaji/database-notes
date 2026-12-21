# ALL and ANY Operators
> Part of **SQL Operators** (GeeksforGeeks SQL tutorial, section 7). Notes are in my own words.

**ALL** and **ANY** compare one value with **the set of values returned by a subquery**. They are always written after a comparison operator (`=`, `<>`, `>`, `<`, `>=`, `<=`). They can be used in `WHERE` and `HAVING` (and in expressions in `SELECT`).

## ALL
The condition is TRUE only if it holds for **every** value from the subquery.
```sql
-- no-run
column comparison_operator ALL (subquery)
```
## ANY
The condition is TRUE if it holds for **at least one** value. The subquery must return **one column**. `SOME` is another name for `ANY`.
```sql
-- no-run
column comparison_operator ANY (subquery)
```

| Expression | Means |
|---|---|
| `x > ALL (...)` | x is bigger than the **largest** value |
| `x < ALL (...)` | x is smaller than the **smallest** value |
| `x > ANY (...)` | x is bigger than the **smallest** value |
| `x < ANY (...)` | x is smaller than the **largest** value |
| `x = ANY (...)` | same as `x IN (...)` |
| `x <> ALL (...)` | same as `x NOT IN (...)` |

## Examples
```sql
DROP TABLE IF EXISTS order_details, product CASCADE;
CREATE TABLE product (product_id int PRIMARY KEY, product_name text, category_id int, price int);
CREATE TABLE order_details (order_id int, product_id int, quantity int);
INSERT INTO product VALUES
 (1,'Pen',1,10),(2,'Notebook',1,40),(3,'Bag',2,700),(4,'Bottle',2,250),(5,'Lamp',3,900);
INSERT INTO order_details VALUES
 (11,1,6),(11,2,2),(12,3,9),(12,1,6),(13,4,2),(13,5,1),(14,2,9);

-- ALL: products priced above every product that costs under 300
SELECT product_name, price FROM product
WHERE price > ALL (SELECT price FROM product WHERE price < 300)
ORDER BY price;
--  Bag  | 700
--  Lamp | 900

-- ALL 1) WHERE TRUE simply returns every row
SELECT product_name FROM product WHERE TRUE ORDER BY product_id;
--  Pen, Notebook, Bag, Bottle, Lamp   (5 rows)

-- ALL 2) "= ALL": product_id must equal EVERY id in the subquery.
--        Order lines with quantity 6 are (11,1) and (12,1): all have product 1 -> Pen
SELECT product_name FROM product
WHERE product_id = ALL (SELECT product_id FROM order_details WHERE quantity = 6);
--  Pen
--  (with quantity 6 OR 2 the ids are 1,2,1,4 -> not all equal -> 0 rows)

```

**ALL in HAVING** – compare a group's aggregate with the aggregates of all groups:

```sql
DROP TABLE IF EXISTS order_details CASCADE;
CREATE TABLE order_details (order_id int, product_id int, quantity int);
INSERT INTO order_details VALUES
 (11,1,6),(11,2,2),(12,3,9),(12,1,6),(13,4,2),(13,5,1),(14,2,9);

-- average quantity per order
SELECT order_id, AVG(quantity)::numeric(4,1) AS avg_qty, MAX(quantity) AS max_qty
FROM order_details GROUP BY order_id ORDER BY order_id;
--  11 | 4.0 | 6
--  12 | 7.5 | 9
--  13 | 1.5 | 2
--  14 | 9.0 | 9

-- ALL 3) orders whose MAX quantity is greater than EVERY order's average
SELECT order_id FROM order_details
GROUP BY order_id
HAVING MAX(quantity) > ALL (SELECT AVG(quantity) FROM order_details GROUP BY order_id);
-- (0 rows)  : the largest average is 9.0 and no MAX is above 9

-- with >= instead, orders 12 and 14 qualify (9 >= 9.0)
SELECT order_id FROM order_details
GROUP BY order_id
HAVING MAX(quantity) >= ALL (SELECT AVG(quantity) FROM order_details GROUP BY order_id)
ORDER BY order_id;
--  12
--  14
```

```sql
DROP TABLE IF EXISTS order_details, product CASCADE;
CREATE TABLE product (product_id int PRIMARY KEY, product_name text, category_id int, price int);
CREATE TABLE order_details (order_id int, product_id int, quantity int);
INSERT INTO product VALUES
 (1,'Pen',1,10),(2,'Notebook',1,40),(3,'Bag',2,700),(4,'Bottle',2,250),(5,'Lamp',3,900);
INSERT INTO order_details VALUES
 (11,1,6),(11,2,2),(12,3,9),(12,1,6),(13,4,2),(13,5,1),(14,2,9);

-- ANY: products cheaper than at least one product above 500
SELECT product_name, price FROM product
WHERE price < ANY (SELECT price FROM product WHERE price > 500)
ORDER BY price;
--  Pen      |  10
--  Notebook |  40
--  Bottle   | 250
--  Bag      | 700   (700 < 900)

-- ANY 1) distinct categories of products that were ordered at least once
SELECT DISTINCT category_id FROM product
WHERE product_id = ANY (SELECT product_id FROM order_details)
ORDER BY category_id;
--  1
--  2
--  3

-- ANY 2) products ordered with quantity 9 at least once
SELECT product_name FROM product
WHERE product_id = ANY (SELECT product_id FROM order_details WHERE quantity = 9)
ORDER BY product_id;
--  Notebook
--  Bag
```

**In short:** `ALL` = must beat every value; `ANY`/`SOME` = must beat at least one.

---
← [BETWEEN Operator](10-between-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [INTERSECT Operator](12-intersect-operator.md) →
