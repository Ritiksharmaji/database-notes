# How Postgres runs a SELECT (my addition)
> Part of **Querying and Filtering Data** (GeeksforGeeks PostgreSQL tutorial, section 4). Notes are in my own words.

You **write** the clauses in one order, but Postgres **evaluates** them in another. This order explains most "why can't I use this alias here?" errors.

```
 Written order               Logical (evaluation) order
 -------------               --------------------------
 SELECT ...        (5)       1. FROM       read the table(s), do joins
 DISTINCT [ON]     (6)       2. WHERE      keep only matching ROWS
 FROM ...          (1)       3. GROUP BY   make groups of rows
 WHERE ...         (2)       4. HAVING     keep only matching GROUPS
 GROUP BY ...      (3)       5. SELECT     compute output columns and aliases
 HAVING ...        (4)       6. DISTINCT   remove duplicate output rows
 ORDER BY ...      (7)       7. ORDER BY   sort (can use SELECT aliases)
 LIMIT / OFFSET    (8)       8. LIMIT      keep only the first N rows

 FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> LIMIT
```

Consequences:
- `WHERE` runs before `SELECT`, so `WHERE` **cannot** use a column alias made in `SELECT`.
- `HAVING` also runs before `SELECT`, so in Postgres it cannot use the alias either (repeat the expression).
- `ORDER BY` runs after `SELECT`, so it **can** use the alias.

## Handy psql meta-commands for this section (my addition)
```
\d books              -- show the columns, types and indexes of a table
\x                    -- toggle "expanded" display (one column per line), good for wide rows
\pset null '(null)'   -- print NULL as (null) instead of an empty cell
\timing               -- show how long each query took
\e                    -- open the last query in your editor
```
In these notes NULLs are printed as `(null)` (I ran psql with `\pset null '(null)'`).

---
[Section overview](README.md) · [Quick view](notes.md) | [SELECT](02-select.md) →
