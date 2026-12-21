# Renaming a View
> Part of **SQL Views** (GeeksforGeeks SQL tutorial, section 10). Notes are in my own words.

Renaming changes **only the name**. The query, the columns and the data stay the same.

## SQL Server form
SQL Server has no `RENAME` statement for views; it uses the system procedure `sp_rename`.

```sql
-- no-run
-- SQL Server only
EXEC sp_rename 'old_view_name', 'new_view_name';
```

| Part | Meaning |
|---|---|
| `sp_rename` | built-in procedure that renames an object |
| `'old_view_name'` | the current name |
| `'new_view_name'` | the name you want |

## Same thing in MySQL / SQL Server / PostgreSQL
| Database | Rename a view |
|---|---|
| PostgreSQL | `ALTER VIEW old_name RENAME TO new_name;` |
| MySQL | `RENAME TABLE old_name TO new_name;` |
| SQL Server | `EXEC sp_rename 'old_name', 'new_name';` |
| Oracle (my addition) | `RENAME old_name TO new_name;` |

## Example: rename a report view (PostgreSQL)
A view that totals units sold per product, then gets a clearer name.

```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (
    product_id INT,
    quantity   INT
);
INSERT INTO sales VALUES (101, 5), (102, 3), (101, 7), (103, 2), (102, 4);

CREATE VIEW sales_summary AS
SELECT product_id, SUM(quantity) AS total_quantity
FROM sales
GROUP BY product_id;

ALTER VIEW sales_summary RENAME TO product_sales_summary;

SELECT * FROM product_sales_summary ORDER BY product_id;
-- result:
--  product_id | total_quantity
-- ------------+----------------
--         101 |             12
--         102 |              7
--         103 |              2

-- the old name is gone:
SELECT count(*) FROM information_schema.views WHERE table_name = 'sales_summary';
-- result: 0
```

(my addition) In PostgreSQL you can also rename one **column** of a view: `ALTER VIEW v RENAME COLUMN old_col TO new_col;`

## Why rename a view
- **Adaptability:** the name can follow changes in business rules.
- **Consistency:** names can follow the team's naming standard.
- **Clarity:** a good name makes the schema easier to read.
- **Safe for dependents:** permissions (and in SQL Server, stored procedures that use it) stay in place. In PostgreSQL, other views that use it keep working, because they point to the view's internal id, not its name. (my addition)
- **Faster than drop + create:** no need to rebuild the view and re-grant rights.

**In short:** rename = new name, same view. PostgreSQL: `ALTER VIEW ... RENAME TO ...`.

---
← [Updating a View](02-updating-a-view.md) | [Section overview](README.md) · [Quick view](notes.md) | [Dropping a View](04-dropping-a-view.md) →
