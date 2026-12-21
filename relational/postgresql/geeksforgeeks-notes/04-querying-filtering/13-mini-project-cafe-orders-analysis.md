# Mini project: Cafe orders analysis
> Part of **Querying and Filtering Data** (GeeksforGeeks PostgreSQL tutorial, section 4). Notes are in my own words.

A small cafe stores its orders in one table. We answer ten business questions using only this section's tools: `WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`, `LIMIT`/`FETCH`, `IN`, `IS NULL`, `LIKE`/`ILIKE`, `BETWEEN` and `DISTINCT ON`.

```
cafe_orders
+----------+----------+-------------+----------+-----+------------+--------+------------+--------+
| order_id | customer | item        | category | qty | unit_price | city   | ordered_on | coupon |
+----------+----------+-------------+----------+-----+------------+--------+------------+--------+
|        1 | Asha     | Masala Dosa | Food     |   2 |      80.00 | Pune   | 2026-11-02 | NULL   |
|        2 | Ravi     | Cold Coffee | Drink    |   1 |     120.00 | Delhi  | 2026-11-02 | NEW10  |
|      ... 10 rows in total (see the INSERT below)                                                |
+----------+----------+-------------+----------+-----+------------+--------+------------+--------+
```

```sql
DROP TABLE IF EXISTS cafe_orders CASCADE;
CREATE TABLE cafe_orders (
  order_id    int PRIMARY KEY,
  customer    text NOT NULL,
  item        text NOT NULL,
  category    text NOT NULL,
  qty         int  NOT NULL,
  unit_price  numeric(6,2) NOT NULL,
  city        text NOT NULL,
  ordered_on  date NOT NULL,
  coupon      text                     -- NULL = no coupon used
);
INSERT INTO cafe_orders VALUES
  ( 1, 'Asha',  'Masala Dosa', 'Food',  2,  80, 'Pune',   '2026-11-02', NULL),
  ( 2, 'Ravi',  'Cold Coffee', 'Drink', 1, 120, 'Delhi',  '2026-11-02', 'NEW10'),
  ( 3, 'Neha',  'Paneer Wrap', 'Food',  1, 150, 'Pune',   '2026-11-05', NULL),
  ( 4, 'Asha',  'Cold Coffee', 'Drink', 2, 120, 'Pune',   '2026-11-09', 'NEW10'),
  ( 5, 'Karan', 'Veg Thali',   'Food',  2, 220, 'Mumbai', '2026-11-12', NULL),
  ( 6, 'Ravi',  'Masala Chai', 'Drink', 3,  30, 'Delhi',  '2026-11-15', NULL),
  ( 7, 'Diya',  'Paneer Wrap', 'Food',  2, 150, 'Mumbai', '2026-11-20', 'FEST20'),
  ( 8, 'Neha',  'Masala Chai', 'Drink', 2,  30, 'Pune',   '2026-11-25', NULL),
  ( 9, 'Karan', 'Veg Thali',   'Food',  2, 220, 'Mumbai', '2026-12-01', 'FEST20'),
  (10, 'Asha',  'Paneer Wrap', 'Food',  1, 150, 'Pune',   '2026-12-03', NULL);

-- Q1. Revenue per city, highest first (GROUP BY + ORDER BY)
SELECT city, SUM(qty * unit_price) AS revenue
FROM cafe_orders
GROUP BY city
ORDER BY revenue DESC;
--   city  | revenue
-- --------+---------
--  Mumbai | 1180.00
--  Pune   |  760.00
--  Delhi  |  210.00

-- Q2. Repeat customers (2+ orders) and what they spent (HAVING)
SELECT customer, COUNT(*) AS orders, SUM(qty * unit_price) AS spent
FROM cafe_orders
GROUP BY customer
HAVING COUNT(*) >= 2
ORDER BY spent DESC, customer;
--  customer | orders | spent
-- ----------+--------+--------
--  Karan    |      2 | 880.00
--  Asha     |      3 | 550.00
--  Neha     |      2 | 210.00
--  Ravi     |      2 | 210.00

-- Q3. Each customer's latest order (DISTINCT ON)
SELECT DISTINCT ON (customer) customer, ordered_on, item
FROM cafe_orders
ORDER BY customer, ordered_on DESC;
--  customer | ordered_on |    item
-- ----------+------------+-------------
--  Asha     | 2026-12-03 | Paneer Wrap
--  Diya     | 2026-11-20 | Paneer Wrap
--  Karan    | 2026-12-01 | Veg Thali
--  Neha     | 2026-11-25 | Masala Chai
--  Ravi     | 2026-11-15 | Masala Chai

-- Q4. Which items are tea or coffee? (ILIKE ANY, any case)
SELECT DISTINCT item
FROM cafe_orders
WHERE item ILIKE ANY (ARRAY['%chai%', '%coffee%'])
ORDER BY item;
--     item
-- -------------
--  Cold Coffee
--  Masala Chai

-- Q5. Orders and revenue in the first half of November (BETWEEN on dates)
SELECT COUNT(*) AS orders, SUM(qty * unit_price) AS revenue
FROM cafe_orders
WHERE ordered_on BETWEEN '2026-11-01' AND '2026-11-15';
--  orders | revenue
-- --------+---------
--       6 | 1200.00

-- Q6. Coupon usage, with "no coupon" on top (IS NULL + NULLS FIRST)
SELECT coupon, COUNT(*) AS times_used
FROM cafe_orders
GROUP BY coupon
ORDER BY coupon NULLS FIRST;
--  coupon | times_used
-- --------+------------
--  (null) |          6
--  FEST20 |          2
--  NEW10  |          2

-- Q7. The biggest order(s) - keep ties (FETCH FIRST ... WITH TIES)
SELECT order_id, customer, qty * unit_price AS total
FROM cafe_orders
ORDER BY total DESC
FETCH FIRST 1 ROWS WITH TIES;
--  order_id | customer | total
-- ----------+----------+--------
--         9 | Karan    | 440.00
--         5 | Karan    | 440.00
-- (both orders total 440, so both are kept; the order between tied rows is not promised)

-- Q8. Per category: orders, coupon orders and revenue (FILTER)
SELECT category,
       COUNT(*)                                    AS orders,
       COUNT(*) FILTER (WHERE coupon IS NOT NULL)  AS with_coupon,
       SUM(qty * unit_price)                       AS revenue
FROM cafe_orders
GROUP BY category
ORDER BY category;
--  category | orders | with_coupon | revenue
-- ----------+--------+-------------+---------
--  Drink    |      4 |           2 |  510.00
--  Food     |      6 |           2 | 1640.00

-- Q9. Pune or Mumbai customers who have never used a coupon (IN + NOT IN subquery)
SELECT DISTINCT customer
FROM cafe_orders
WHERE city IN ('Pune', 'Mumbai')
  AND customer NOT IN (SELECT customer FROM cafe_orders WHERE coupon IS NOT NULL)
ORDER BY customer;
--  customer
-- ----------
--  Neha

-- Q10. Order history, page 2 with 3 orders per page (LIMIT + OFFSET)
SELECT order_id, customer, ordered_on
FROM cafe_orders
ORDER BY ordered_on, order_id
LIMIT 3 OFFSET 3;
--  order_id | customer | ordered_on
-- ----------+----------+------------
--         4 | Asha     | 2026-11-09
--         5 | Karan    | 2026-11-12
--         6 | Ravi     | 2026-11-15
```
Note for Q9: the subquery has `WHERE coupon IS NOT NULL`, and `customer` is `NOT NULL`, so the NOT IN + NULL trap cannot happen here.

What the numbers say:
- **Mumbai** brings the most money with only 3 orders (big thali orders).
- **Asha** orders most often, **Karan** spends the most.
- Coupons were used on 4 of 10 orders, split evenly between food and drinks.

## One line to remember
SELECT reads, WHERE filters rows, GROUP BY + HAVING summarise and filter groups, ORDER BY sorts, LIMIT/FETCH cuts, and IN / IS NULL / LIKE / BETWEEN are the everyday filter tools (watch out for NULLs in all of them).

---
← [BETWEEN Operator](12-between-operator.md) | [Section overview](README.md) · [Quick view](notes.md)
