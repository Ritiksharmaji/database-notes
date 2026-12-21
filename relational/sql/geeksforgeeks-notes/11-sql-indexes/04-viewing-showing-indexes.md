# Viewing / Showing Indexes
> Part of **SQL Indexes** (GeeksforGeeks SQL tutorial, section 11). Notes are in my own words.

Why list indexes:
- See **which indexes exist** and on which columns.
- Find **unused or duplicate** indexes to remove (better speed for writes).
- Remember: every index **speeds up reads** but **slows down writes**.

## Same thing in MySQL / SQL Server / PostgreSQL
| Database | Command |
|---|---|
| MySQL | `SHOW INDEXES FROM table_name;` (also `SHOW INDEX` / `SHOW KEYS`) |
| SQL Server | `EXEC sp_helpindex 'table_name';` |
| PostgreSQL (SQL) | `SELECT * FROM pg_indexes WHERE tablename = 'table_name';` |
| PostgreSQL (psql) | `\d table_name` (lists indexes at the bottom) or `\di` (all indexes) |

```sql
-- no-run
-- MySQL
SHOW INDEXES FROM orders;
-- columns include: Table, Non_unique, Key_name, Seq_in_index, Column_name,
--                  Cardinality, Index_type, Visible ...

-- SQL Server
EXEC sp_helpindex 'orders';
-- columns: index_name, index_description, index_keys
```

The MySQL output tells you, for each index: its **name**, which **column(s)** and in what position, whether it is **unique** (`Non_unique = 0`), the **cardinality** (estimated number of different values) and the **type** (e.g. BTREE).

## Example: an orders table with several indexes
MySQL would write `order_id INT PRIMARY KEY AUTO_INCREMENT`. In PostgreSQL we use an **identity column**.

```sql
DROP TABLE IF EXISTS shop_orders CASCADE;
CREATE TABLE shop_orders (
    order_id     INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id  INT NOT NULL,
    order_date   DATE NOT NULL,
    total_amount NUMERIC(10, 2)
);

CREATE INDEX idx_shop_orders_customer   ON shop_orders (customer_id);
CREATE UNIQUE INDEX uq_shop_orders_date ON shop_orders (order_date);
CREATE INDEX idx_shop_orders_amount     ON shop_orders (total_amount);
CREATE INDEX idx_shop_orders_cust_date  ON shop_orders (customer_id, order_date);

-- PostgreSQL way to "show indexes", with uniqueness and columns
SELECT i.relname AS index_name,
       ix.indisunique AS is_unique,
       pg_get_indexdef(ix.indexrelid) AS definition
FROM pg_index ix
JOIN pg_class i ON i.oid = ix.indexrelid
JOIN pg_class t ON t.oid = ix.indrelid
WHERE t.relname = 'shop_orders'
ORDER BY index_name;
-- result:
--         index_name         | is_unique |                                             definition
-- ---------------------------+-----------+----------------------------------------------------------------------------------------------------
--  idx_shop_orders_amount    | f         | CREATE INDEX idx_shop_orders_amount ON public.shop_orders USING btree (total_amount)
--  idx_shop_orders_cust_date | f         | CREATE INDEX idx_shop_orders_cust_date ON public.shop_orders USING btree (customer_id, order_date)
--  idx_shop_orders_customer  | f         | CREATE INDEX idx_shop_orders_customer ON public.shop_orders USING btree (customer_id)
--  shop_orders_pkey          | t         | CREATE UNIQUE INDEX shop_orders_pkey ON public.shop_orders USING btree (order_id)
--  uq_shop_orders_date       | t         | CREATE UNIQUE INDEX uq_shop_orders_date ON public.shop_orders USING btree (order_date)
```

**Invisible indexes:** MySQL 8 can mark an index `INVISIBLE`: it is still kept up to date, but the optimizer ignores it. This lets you test "what if I drop this index?" safely. PostgreSQL has **no invisible indexes**; the usual trick is to drop it inside a transaction and roll back. (my addition)

```sql
-- no-run
-- MySQL 8 only
CREATE INDEX idx_amount ON orders (total_amount) INVISIBLE;
ALTER TABLE orders ALTER INDEX idx_amount VISIBLE;
```

(my addition) To find **unused** indexes in PostgreSQL: `SELECT indexrelname, idx_scan FROM pg_stat_user_indexes WHERE idx_scan = 0;`

---
← [Seeing an index at work: EXPLAIN](03-seeing-an-index-at-work-explain.md) | [Section overview](README.md) · [Quick view](notes.md) | [Unique Index](05-unique-index.md) →
