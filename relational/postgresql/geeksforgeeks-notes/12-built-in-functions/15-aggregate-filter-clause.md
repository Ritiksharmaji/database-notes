# Aggregate FILTER clause (my addition)
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

`aggregate(...) FILTER (WHERE condition)` makes **one** aggregate look only at the rows that pass the condition. Many conditional counts/sums in **one pass**, without `CASE` tricks. (Standard SQL; supported in Postgres, not in MySQL.)
```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, city text, status text, amount numeric(8,2));
INSERT INTO orders VALUES
  (1, 'Pune',  'delivered', 500), (2, 'Pune',  'cancelled', 300),
  (3, 'Delhi', 'delivered', 800), (4, 'Delhi', 'delivered', 200),
  (5, 'Pune',  'delivered', 450), (6, 'Delhi', 'cancelled', 900);

SELECT city,
       COUNT(*)                                            AS all_orders,
       COUNT(*)    FILTER (WHERE status = 'cancelled')     AS cancelled,
       SUM(amount) FILTER (WHERE status = 'delivered')     AS delivered_revenue
FROM orders
GROUP BY city ORDER BY city;
--  city  | all_orders | cancelled | delivered_revenue
-- -------+------------+-----------+-------------------
--  Delhi |          3 |         1 |           1000.00
--  Pune  |          3 |         1 |            950.00
```
The same with `CASE` (works everywhere, but longer): `SUM(CASE WHEN status = 'delivered' THEN amount END)`.

---
← [REPLACE()](14-replace.md) | [Section overview](README.md) · [Quick view](notes.md) | [string_agg and array_agg (my addition)](16-string-agg-and-array-agg.md) →
