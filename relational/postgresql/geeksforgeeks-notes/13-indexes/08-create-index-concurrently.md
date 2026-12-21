# CREATE INDEX CONCURRENTLY (my addition)
> Part of **Indexes** (GeeksforGeeks PostgreSQL tutorial, section 13). Notes are in my own words.

A normal `CREATE INDEX` takes a **SHARE lock**: reads still work, but **all `INSERT`/`UPDATE`/`DELETE` wait** until the build ends. On a big, busy table that can mean minutes of blocked writes.

**`CREATE INDEX CONCURRENTLY`** builds the index **without blocking writes**.

| | `CREATE INDEX` | `CREATE INDEX CONCURRENTLY` |
|---|---|---|
| Blocks writes during build | Yes | **No** |
| Speed | Faster (one pass) | Slower (two table scans + waits) |
| Inside `BEGIN ... COMMIT` | Allowed | **Not allowed** |
| If it fails | Rolled back, nothing left | Leaves an **INVALID** index you must drop |

Steps Postgres follows:
1. Registers the index as **not ready / invalid** in `pg_index`.
2. Waits for running transactions, then scans the table and **builds** the index (writes keep happening).
3. Waits again, scans a second time to **add rows** that changed during step 2.
4. Marks the index **valid**; now the planner can use it.

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, amount numeric(10,2));
INSERT INTO orders SELECT g, (g % 900) + 100 FROM generate_series(1, 100000) AS g;

CREATE INDEX CONCURRENTLY idx_orders_amount ON orders (amount);

SELECT indexrelid::regclass AS index_name, indisvalid
FROM pg_index WHERE indrelid = 'orders'::regclass ORDER BY indexrelid::regclass::text;
--     index_name     | indisvalid
-- -------------------+------------
--  idx_orders_amount | t
--  orders_pkey       | t
```
Inside a transaction it is refused:
```sql
-- no-run
BEGIN;
CREATE INDEX CONCURRENTLY idx_orders_amount ON orders (amount);
-- ERROR:  CREATE INDEX CONCURRENTLY cannot run inside a transaction block
```
If a concurrent build fails (for example a duplicate in a `UNIQUE` build), find invalid indexes and drop them, then try again:
```sql
-- no-run
SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;
DROP INDEX CONCURRENTLY idx_broken;
-- or rebuild it:  REINDEX INDEX CONCURRENTLY idx_broken;
```

**One line to remember:** on a live table, use `CREATE INDEX CONCURRENTLY` (outside a transaction) and check `indisvalid` afterwards.

---
← [Partial, expression and covering indexes (my addition)](07-partial-expression-and-covering-indexes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Finding unused indexes with pg_stat_user_indexes (my addition)](09-finding-unused-indexes-with-pg-stat-user-indexes.md) →
