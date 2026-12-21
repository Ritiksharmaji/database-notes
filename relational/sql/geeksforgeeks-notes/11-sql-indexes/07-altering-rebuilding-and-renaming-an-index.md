# Altering, Rebuilding and Renaming an Index
> Part of **SQL Indexes** (GeeksforGeeks SQL tutorial, section 11). Notes are in my own words.

## Rebuild
Over time (many updates and deletes) an index can get **bloated / fragmented**. Rebuilding makes a fresh, compact copy. Table data is not changed.

| Database | Rebuild |
|---|---|
| SQL Server | `ALTER INDEX index_name ON table_name REBUILD;` (or `REORGANIZE`, lighter) |
| MySQL | `OPTIMIZE TABLE table_name;` (rebuilds table and its indexes) |
| PostgreSQL | `REINDEX INDEX index_name;` / `REINDEX TABLE table_name;` |

## Rename
The source says plain SQL has no standard rename for indexes, so SQL Server uses `sp_rename`. Other databases do have commands:

| Database | Rename |
|---|---|
| SQL Server | `EXEC sp_rename 'table.old_index', 'new_index', 'INDEX';` |
| MySQL | `ALTER TABLE t RENAME INDEX old_index TO new_index;` |
| PostgreSQL | `ALTER INDEX old_index RENAME TO new_index;` |

```sql
-- no-run
-- SQL Server only
ALTER INDEX idx_sales_product ON sales REBUILD;
EXEC sp_rename 'sales.idx_sales_product_qty', 'idx_prod_qty', 'INDEX';
```

```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (sale_id INT PRIMARY KEY, product_id INT, quantity INT);
INSERT INTO sales VALUES (1, 101, 2), (2, 102, 1);
CREATE INDEX idx_sales_product_qty ON sales (product_id, quantity);

REINDEX INDEX idx_sales_product_qty;                       -- rebuild
ALTER INDEX idx_sales_product_qty RENAME TO idx_prod_qty;  -- rename

SELECT indexname FROM pg_indexes WHERE tablename = 'sales' ORDER BY indexname;
-- result:
--   indexname
-- --------------
--  idx_prod_qty
--  sales_pkey
```

---
← [Dropping an Index (DROP INDEX)](06-dropping-an-index.md) | [Section overview](README.md) · [Quick view](notes.md) | [Clustered and Non-Clustered Indexes](08-clustered-and-non-clustered-indexes.md) →
