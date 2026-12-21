# Materialized Views (my addition)
> Part of **SQL Views** (GeeksforGeeks SQL tutorial, section 10). Notes are in my own words.

A **materialized view** runs its query **once** and **stores the result** on disk, like a table. Reading it is fast, but the data is a **snapshot**: it does not change until you **refresh** it.

```
 normal view:        read -> run query on base tables -> result   (always fresh, can be slow)
 materialized view:  read -> stored snapshot                       (fast, may be stale)
                     REFRESH -> run query again -> replace snapshot
```

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (
    order_id    INT PRIMARY KEY,
    customer    TEXT,
    amount      INT
);
INSERT INTO orders VALUES (1, 'Asha', 500), (2, 'Ravi', 300), (3, 'Asha', 200);

CREATE MATERIALIZED VIEW customer_totals AS
SELECT customer, SUM(amount) AS total
FROM orders
GROUP BY customer;

SELECT * FROM customer_totals ORDER BY customer;
-- result:
--  customer | total
-- ----------+-------
--  Asha     |   700
--  Ravi     |   300

INSERT INTO orders VALUES (4, 'Ravi', 1000);
SELECT total FROM customer_totals WHERE customer = 'Ravi';
-- result: 300      <- still the old snapshot!

REFRESH MATERIALIZED VIEW customer_totals;
SELECT total FROM customer_totals WHERE customer = 'Ravi';
-- result: 1300     <- fresh after refresh
```

Useful facts:
1. You can put **indexes** on a materialized view (you cannot on a normal view).
2. `REFRESH MATERIALIZED VIEW name` **locks** it so nobody can read it during the refresh.
3. `REFRESH MATERIALIZED VIEW CONCURRENTLY name` lets readers keep reading, but the view must have a **UNIQUE index** on plain columns.
4. You cannot `INSERT`/`UPDATE` a materialized view directly.
5. Drop it with `DROP MATERIALIZED VIEW name;` and list them with `\dm` in psql.

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id INT PRIMARY KEY, customer TEXT, amount INT);
INSERT INTO orders VALUES (1, 'Asha', 500), (2, 'Ravi', 300);
CREATE MATERIALIZED VIEW customer_totals AS
SELECT customer, SUM(amount) AS total FROM orders GROUP BY customer;

CREATE UNIQUE INDEX customer_totals_uq ON customer_totals (customer);  -- needed for CONCURRENTLY
INSERT INTO orders VALUES (3, 'Neha', 900);
REFRESH MATERIALIZED VIEW CONCURRENTLY customer_totals;

SELECT * FROM customer_totals ORDER BY customer;
-- result:
--  customer | total
-- ----------+-------
--  Asha     |   500
--  Neha     |   900
--  Ravi     |   300
```

| | Normal view | Materialized view |
|---|---|---|
| Stores data? | No, only the query | Yes, the result rows |
| Data freshness | Always current | Only as fresh as the last `REFRESH` |
| Read speed | Same as running the query | Fast (like reading a table) |
| Indexes | Not possible | Possible |
| Writes through it | Yes, if simple | No |
| Good for | Hiding complexity, security | Heavy reports, dashboards |

MySQL has no materialized views; SQL Server has a similar thing called an **indexed view**; Oracle has materialized views with auto-refresh options.

**One line to remember:** a materialized view is a cached query result that you refresh yourself.

---
← [Dropping a View](04-dropping-a-view.md) | [Section overview](README.md) · [Quick view](notes.md)
