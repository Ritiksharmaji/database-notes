# Denormalization
> Part of **Normalization** (GeeksforGeeks DBMS tutorial, section 4). Notes are in my own words.


**Denormalization** is an **optimization**: we **deliberately add redundant or precomputed data** to an already **normalized** database so that **reads become faster**.
- Fewer expensive **joins**.
- Fewer repeated **calculations**.
- Used in **read-heavy** apps, **reporting** and **data warehouses**.
- Cost: **more storage** and the job of keeping copies **in sync**.

## How it works
You start from a normalized design and then **selectively combine or copy** data for the queries that run most often.

## Example - normalized vs denormalized

**Normalized:** customers and orders in separate tables. Showing an order with the customer's name needs a JOIN.

**Denormalized:** copy `customer_name` and `city` into the orders table. The same report is a single-table query - but if a customer's city changes, many order rows may need updating.

```sql
DROP TABLE IF EXISTS customers, orders, orders_denorm, daily_sales CASCADE;
DROP MATERIALIZED VIEW IF EXISTS mv_city_sales;

-- Normalized design
CREATE TABLE customers (customer_id INT PRIMARY KEY, name TEXT, city TEXT);
CREATE TABLE orders (order_id INT PRIMARY KEY, customer_id INT REFERENCES customers,
                     order_date DATE, amount NUMERIC(8,2));
INSERT INTO customers VALUES (1,'Asha','Pune'),(2,'Karan','Delhi');
INSERT INTO orders VALUES
 (501,1,'2026-12-01',1200.00),
 (502,2,'2026-12-01', 800.00),
 (503,1,'2026-12-02', 450.00);

-- Read needs a JOIN
SELECT o.order_id, c.name, c.city, o.amount
FROM orders o JOIN customers c USING (customer_id) ORDER BY o.order_id;
-- result:
--  order_id | name  | city  | amount
-- ----------+-------+-------+---------
--       501 | Asha  | Pune  | 1200.00
--       502 | Karan | Delhi |  800.00
--       503 | Asha  | Pune  |  450.00

-- Technique 1: duplicate fields (customer name/city copied into orders)
CREATE TABLE orders_denorm AS
SELECT o.order_id, o.customer_id, c.name AS customer_name, c.city, o.order_date, o.amount
FROM orders o JOIN customers c USING (customer_id);

SELECT order_id, customer_name, city, amount FROM orders_denorm ORDER BY order_id;  -- no JOIN
-- result: same 3 rows as above

-- The price: Asha moves to Mumbai -> every copy must be updated
UPDATE customers SET city = 'Mumbai' WHERE customer_id = 1;
UPDATE orders_denorm SET city = 'Mumbai' WHERE customer_id = 1;
-- (UPDATE 2 - two rows had to change for one real-world fact)

-- Technique 2: summary table with precomputed aggregates
CREATE TABLE daily_sales AS
SELECT order_date, COUNT(*) AS orders, SUM(amount) AS total
FROM orders GROUP BY order_date;
SELECT * FROM daily_sales ORDER BY order_date;
-- result:
--  order_date | orders |  total
-- ------------+--------+---------
--  2026-12-01 |      2 | 2000.00
--  2026-12-02 |      1 |  450.00

-- Technique 3: materialized view (stored query result, refreshed when needed)
CREATE MATERIALIZED VIEW mv_city_sales AS
SELECT c.city, SUM(o.amount) AS total
FROM orders o JOIN customers c USING (customer_id) GROUP BY c.city;
INSERT INTO orders VALUES (504,2,'2026-12-03',300.00);
REFRESH MATERIALIZED VIEW mv_city_sales;
SELECT * FROM mv_city_sales ORDER BY city;
-- result:
--   city  |  total
-- --------+---------
--  Delhi  | 1100.00
--  Mumbai | 1650.00
```

## Common techniques

| Technique | Example |
|---|---|
| **Duplicate selected fields** | Store customer name inside orders |
| **Store precomputed values** | Keep `order_total` instead of summing items every time |
| **Summary / aggregate tables** | Daily or monthly sales totals |
| **Merge frequently joined tables** | Product + product_details as one table |
| **Materialized views** | Store a query's result on disk, refresh when needed |

## When to use vs avoid

| Use denormalization when | Avoid it when |
|---|---|
| The app is **read-heavy** | The app is **write-heavy** with frequent updates |
| Joins are **expensive and frequent** | Normalized queries are **already fast enough** |
| Workload is **reporting / analytics** | **Sync cost** is more than the read gain |
| The same **aggregations repeat** often | **Strict consistency** is hard to keep |

Rule: denormalize **only after** you have measured a real bottleneck (query analysis, benchmarks).

## Limitations
- **More storage** for copies and precomputed data.
- **Inconsistency risk** - copies that are not updated together become stale.
- **Costlier updates** - one change touches many rows.
- **More maintenance** - extra code/triggers/jobs to keep copies in sync.

## Normalization vs denormalization

| Point | Normalization | Denormalization |
|---|---|---|
| Data | Each fact stored once | Facts copied / precomputed |
| Reads | Often need joins | Fewer joins, faster |
| Writes | Simple, one place | Must update every copy |
| Consistency | Easy | Harder |
| Storage | Less | More |
| Best for | Write-heavy, OLTP, consistency-critical | Read-heavy, reports, analytics, warehouses |

**One line to remember:** Denormalization = trade extra storage and harder writes for faster reads, done on purpose after measuring.

---

---
← [How to Find the Highest Normal Form of a Relation](07-how-to-find-the-highest-normal-form-of-a-relation.md) | [Section overview](README.md) · [Quick view](notes.md) | [Data Replication](09-data-replication.md) →
