# SQL Views — quick view
> Source topics: GeeksforGeeks SQL tutorial, section 10. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [What is a view](01-what-is-a-view.md) | A named, saved SELECT: no data stored, always shows current rows. |
| 02 | [Updating a view](02-updating-a-view.md) | `UPDATE` through a simple view changes the base table; `CREATE OR REPLACE` changes the query. |
| 03 | [Renaming a view](03-renaming-a-view.md) | Only the name changes; Postgres uses `ALTER VIEW ... RENAME TO`. |
| 04 | [Dropping a view](04-dropping-a-view.md) | `DROP VIEW` removes the definition only; table data is safe. |
| 05 | [Materialized views](05-materialized-views.md) | A stored snapshot of the query result, fast to read, refreshed by you (my addition). |

## How a view works

```
 base table(s) --saved SELECT runs on every read--> view        (no rows stored)
 base table(s) --runs once, result stored---------> mat. view   (REFRESH to update)
```

Why use a view: **simpler queries** (write the join once), **access control** (grant the view, not the table), and a **stable interface** for apps.

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
CREATE VIEW v AS
SELECT col1, col2 FROM t WHERE cond;                 -- WHERE is optional

CREATE VIEW v AS
SELECT ... FROM t WHERE fee > 5000
WITH CHECK OPTION;                                   -- writes must still match WHERE

UPDATE v SET col1 = val WHERE cond;                  -- simple views only

CREATE OR REPLACE VIEW v AS SELECT ...;              -- change the query
ALTER VIEW v RENAME TO v_new;                        -- rename the view
ALTER VIEW v RENAME COLUMN old_col TO new_col;       -- rename one column
DROP VIEW IF EXISTS v CASCADE;                       -- also drops views built on it

CREATE MATERIALIZED VIEW mv AS SELECT ... GROUP BY ...;
CREATE UNIQUE INDEX mv_uq ON mv (key_col);           -- needed for CONCURRENTLY
REFRESH MATERIALIZED VIEW CONCURRENTLY mv;           -- readers not blocked
DROP MATERIALIZED VIEW mv;
```

## Normal view vs materialized view

| | Normal view | Materialized view |
|---|---|---|
| Stores data? | no, only the query | yes, the result rows |
| Freshness | always current | as fresh as the last `REFRESH` |
| Read speed | same as running the query | fast, like a table |
| Indexes | not possible | possible |
| Write through it | yes, if simple | no |
| Good for | hiding complexity, security | heavy reports, dashboards |

Rename in other databases:

| Database | Rename a view |
|---|---|
| PostgreSQL | `ALTER VIEW old RENAME TO new;` |
| MySQL | `RENAME TABLE old TO new;` |
| SQL Server | `EXEC sp_rename 'old', 'new';` |
| Oracle | `RENAME old TO new;` |

MySQL has no materialized views; SQL Server has **indexed views**.

## Traps to remember

- **Only simple views are updatable:** one table in FROM, no `GROUP BY`, `HAVING`, `DISTINCT`, aggregates, window functions, `LIMIT/OFFSET` or set operators, and no writing to computed columns.
- **Rows can "fall out" of a filtered view** after an update; `WITH CHECK OPTION` blocks that.
- **`CREATE OR REPLACE VIEW` in Postgres can only add columns at the end.** To remove, rename or retype a column: `DROP VIEW` and create it again.
- **Dropping a view that another view uses** fails unless you add `CASCADE`.
- **`DROP VIEW` never deletes table data**; it removes only the saved query.
- **A materialized view goes stale**; plain `REFRESH` locks readers out, `CONCURRENTLY` needs a UNIQUE index.

## Practice questions
1. You created `CREATE VIEW v AS SELECT dept, COUNT(*) AS n FROM emp GROUP BY dept;`. Can you run `UPDATE v SET n = 0;`? Why?
<details><summary>Answer</summary>

No. The view has `GROUP BY` and an aggregate, so it is not automatically updatable. PostgreSQL says *"Views containing GROUP BY are not automatically updatable."* A row of the view does not map to one row of `emp`.
</details>

2. A view is `SELECT * FROM courses WHERE fee > 5000 WITH CHECK OPTION`. What happens with `UPDATE view SET fee = 4000 WHERE course_id = 2;`?
<details><summary>Answer</summary>

It fails with *"new row violates check option"*, because the changed row (fee 4000) would no longer match `fee > 5000`. Without `WITH CHECK OPTION` the update would succeed and the row would vanish from the view.
</details>

3. Write the PostgreSQL command to rename view `sales_summary` to `product_sales_summary`. What is the SQL Server way?
<details><summary>Answer</summary>

PostgreSQL: `ALTER VIEW sales_summary RENAME TO product_sales_summary;`
SQL Server: `EXEC sp_rename 'sales_summary', 'product_sales_summary';`
</details>

4. After `DROP VIEW it_staff;`, is the data in table `staff` lost? When would you choose a materialized view instead of a normal view?
<details><summary>Answer</summary>

No, dropping a view removes only the saved query; `staff` keeps all its rows. Choose a materialized view when the query is heavy (big joins/aggregates), it is read often, and slightly old data is OK (e.g. a daily dashboard). Refresh it on a schedule.
</details>

### One line to remember
A view is a named, saved SELECT: it stores no data (unless materialized), simple ones can be updated, `CREATE OR REPLACE` changes it, `ALTER VIEW ... RENAME TO` renames it, and `DROP VIEW` removes only the definition.
