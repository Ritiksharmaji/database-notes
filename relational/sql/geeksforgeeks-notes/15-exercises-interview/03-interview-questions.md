# Interview Questions
> Part of **SQL Exercises, Interview Questions and Cheat Sheet** (GeeksforGeeks SQL tutorial, section 15). Notes are in my own words.


Short answers I can say out loud. Grouped by topic.

## Basics and commands

**Q1. What are the SQL command groups?**
**DDL** (define structure: `CREATE`, `ALTER`, `DROP`, `TRUNCATE`), **DML** (change data: `INSERT`, `UPDATE`, `DELETE`, `MERGE`), **DQL** (`SELECT`), **DCL** (rights: `GRANT`, `REVOKE`), **TCL** (transactions: `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`).

**Q2. `DELETE` vs `TRUNCATE` vs `DROP`?**
`DELETE` removes chosen rows (has `WHERE`, fires row triggers, slower). `TRUNCATE` empties the whole table fast (no `WHERE`, resets storage; in Postgres it is transactional and can be rolled back). `DROP` removes the table itself.

**Q3. `CHAR` vs `VARCHAR` vs `TEXT`?**
`CHAR(n)` is fixed length and pads with spaces. `VARCHAR(n)` is variable length with a limit. In Postgres `TEXT` is variable with no limit and performs the same as `VARCHAR` — the limit is just a check.

**Q4. What is NULL, and how do you compare with it?**
NULL means "unknown / missing", not zero or empty. Any comparison with NULL gives unknown, so use `IS NULL` / `IS NOT NULL` (or `IS DISTINCT FROM`). `COALESCE(x, default)` replaces NULLs. Aggregates like `SUM`/`AVG` skip NULLs; `COUNT(*)` counts rows, `COUNT(col)` counts non-NULL values.

**Q5. In what order is a SELECT evaluated?**
`FROM/JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` (window functions here) → `DISTINCT` → `ORDER BY` → `LIMIT/OFFSET`. That is why you can't use a `SELECT` alias in `WHERE`, but you can in `ORDER BY`.

## Keys and constraints

**Q6. Primary key vs unique key?**
Both forbid duplicates. A **primary key** is one per table and can't be NULL; it identifies the row. A **unique** constraint can appear many times per table and allows NULLs (in Postgres many NULLs, unless `NULLS NOT DISTINCT`).

**Q7. What is a foreign key and what do `ON DELETE` options do?**
A column that must match a key in another table (referential integrity). `ON DELETE CASCADE` deletes child rows too, `SET NULL` clears the link, `RESTRICT`/`NO ACTION` blocks the delete.

**Q8. Name the main constraints.**
`NOT NULL`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY`, `CHECK`, `DEFAULT` (and in Postgres `EXCLUDE`).

**Q9. Candidate, super, composite and surrogate key?**
**Super key**: any column set that identifies a row. **Candidate key**: a minimal super key. **Composite key**: a key made of 2+ columns (e.g. `(emp_id, project_id)`). **Surrogate key**: an artificial id (`GENERATED ... AS IDENTITY`) with no business meaning.

## Filtering, joins and set operations

**Q10. `WHERE` vs `HAVING`?**
`WHERE` filters rows before grouping and can't use aggregates. `HAVING` filters groups after `GROUP BY` and can.

**Q11. Explain the join types.**
`INNER` = only matching rows. `LEFT` = all left rows + matches (NULL if none). `RIGHT` = mirror. `FULL` = all rows from both. `CROSS` = every combination. **Self join** = a table joined with itself (employee → manager).

**Q12. What is an anti-join and how do you write it?**
Rows in A with **no** match in B. Write `NOT EXISTS (...)` or `LEFT JOIN ... WHERE b.key IS NULL` (Ex 16, Ex 24).

**Q13. `IN` vs `EXISTS`; why is `NOT IN` risky?**
`IN` compares to a list of values; `EXISTS` only checks whether the subquery returns any row and stops at the first match. `NOT IN` returns **nothing** if the subquery contains a NULL — prefer `NOT EXISTS`.

**Q14. `UNION` vs `UNION ALL`; `INTERSECT`; `EXCEPT`?**
`UNION` merges and removes duplicates (extra sort/hash). `UNION ALL` keeps duplicates and is faster. `INTERSECT` = rows in both. `EXCEPT` (`MINUS` in Oracle) = rows in the first but not the second. Column count and types must match.

**Q15. How does `LIKE` pattern matching work?**
`%` = any number of characters, `_` = exactly one. `ILIKE` is case-insensitive in Postgres. For full regex use `~` / `~*`. A leading `%` can't use a normal B-tree index.

## Aggregates and functions

**Q16. Scalar vs aggregate functions?**
**Scalar** works on one value per row (`UPPER`, `ROUND`, `COALESCE`, `NOW`). **Aggregate** turns many rows into one value (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `string_agg`).

**Q17. How does `CASE` work?**
`CASE WHEN cond THEN x WHEN ... ELSE y END` returns the first matching branch. Used for labels, conditional sums (`SUM(CASE WHEN ... THEN 1 ELSE 0 END)`) and pivots.

**Q18. Useful date functions in Postgres?**
`now()`, `current_date`, `date_trunc('month', d)`, `EXTRACT(YEAR FROM d)`, `age(a, b)`, `d + INTERVAL '7 days'`, `d2 - d1` (days between dates), `to_char(d, 'YYYY-MM')`.

## Subqueries, CTEs and windows

**Q19. Correlated vs non-correlated subquery?**
A **non-correlated** subquery runs once on its own. A **correlated** one uses columns of the outer row, so it is (logically) re-run per row — e.g. "salary above *my* department's average" (Ex 23).

**Q20. What is a CTE and when is a recursive CTE used?**
A named temporary result defined with `WITH` for one statement — improves readability and can be referenced many times. `WITH RECURSIVE` (anchor `UNION ALL` recursive part) walks hierarchies like org charts or category trees (Ex 34, 35).

**Q21. What is a window function? How is it different from GROUP BY?**
It computes over a set of related rows (`OVER (PARTITION BY ... ORDER BY ...)`) but **keeps every row**. `GROUP BY` collapses rows into one per group.

**Q22. `ROW_NUMBER` vs `RANK` vs `DENSE_RANK`?**
For values 100, 90, 90, 80: `ROW_NUMBER` 1,2,3,4; `RANK` 1,2,2,4 (gap); `DENSE_RANK` 1,2,2,3 (no gap). Nth-highest *distinct* value → `DENSE_RANK`.

**Q23. What are `LAG` and `LEAD` used for?**
Reading the previous / next row's value without a self join — day-over-day change, time between orders, detecting gaps (Ex 31, Ex 38).

**Q24. How do you compute a running total?**
`SUM(amount) OVER (ORDER BY date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)`. Add `PARTITION BY` for a per-group running total (Ex 30).

**Q25. How do you find and remove duplicate rows?**
Find: `GROUP BY all_columns HAVING COUNT(*) > 1`. Remove: number the copies with `ROW_NUMBER() OVER (PARTITION BY all_columns ORDER BY id)` and delete where `rn > 1` (Ex 36, 37). Then add a `UNIQUE` constraint so it can't happen again.

**Q26. How do you pivot in Postgres?**
No `PIVOT` keyword: use conditional aggregation `SUM(x) FILTER (WHERE ...)` / `SUM(CASE ...)`, or `crosstab()` from the `tablefunc` extension (Ex 40).

## Database objects

**Q27. View vs materialized view?**
A **view** is a saved query, run fresh each time (no stored data). A **materialized view** stores the result on disk — fast to read but stale until `REFRESH MATERIALIZED VIEW` (add `CONCURRENTLY` to avoid blocking readers; needs a unique index).

**Q28. Stored procedure vs function?**
In Postgres a **function** returns a value/rows and is used inside queries (`SELECT f()`); a **procedure** is run with `CALL` and may `COMMIT`/`ROLLBACK` inside. Both keep logic close to the data and reduce round trips.

**Q29. What is a trigger? BEFORE vs AFTER?**
Code run automatically on `INSERT/UPDATE/DELETE`. **BEFORE** triggers can validate or change the row (`NEW`); **AFTER** triggers are for audit logs and updating other tables.

**Q30. What is a cursor and why avoid it?**
A pointer that processes a result **row by row** (`DECLARE`, `OPEN`, `FETCH`, `CLOSE`). It is slow and holds resources; a single set-based statement is almost always faster.

**Q31. Temporary table vs CTE?**
A **temp table** (`CREATE TEMP TABLE`) lives for the session, can be indexed and reused across many statements. A **CTE** lives for one statement only.

**Q32. What is a sequence / identity column?**
A sequence is a counter object that hands out unique numbers (`nextval`). `GENERATED ALWAYS AS IDENTITY` is the standard way to auto-number a column (`SERIAL` is the older Postgres shortcut, `AUTO_INCREMENT` in MySQL, `IDENTITY(1,1)` in SQL Server). Sequences can have gaps (rollbacks don't return numbers).

**Q33. What is dynamic SQL, and how do you prevent SQL injection?**
Dynamic SQL is a query built as a string at run time (`EXECUTE` in PL/pgSQL). Injection happens when user input is glued into that string. Prevent it with **parameters / prepared statements** (`$1`, `USING`), `format('%I', name)` / `quote_ident` for identifiers, least-privilege DB users, and input validation.

## Design and performance

**Q34. What is normalization? Why denormalize?**
Splitting data into related tables to remove redundancy and update anomalies (1NF atomic values, 2NF no partial dependency, 3NF no transitive dependency, BCNF every determinant is a key). **Denormalization** adds controlled redundancy (summary columns, copied fields) to make heavy reads faster, at the cost of harder writes.

**Q35. How does an index help and what does it cost?**
An index (usually a B-tree) lets the DB jump to matching rows instead of scanning the table — faster `WHERE`, `JOIN`, `ORDER BY`. Costs: disk space and slower `INSERT/UPDATE/DELETE` because every index must be updated. Index selective columns used in filters/joins; avoid indexing everything.

**Q36. Clustered vs non-clustered index?**
A **clustered** index stores the table rows in index order (one per table; SQL Server/MySQL InnoDB primary key). A **non-clustered** index is a separate structure pointing to rows (many allowed). Postgres tables are heaps; all indexes are non-clustered (`CLUSTER` reorders once).

**Q37. How do you find and fix a slow query?**
1) Find it (`pg_stat_statements`, slow-query log). 2) Run `EXPLAIN (ANALYZE, BUFFERS)`. 3) Look for sequential scans on big tables, bad row estimates, huge sorts. 4) Fix: add/adjust an index, rewrite (filter early, avoid functions on indexed columns, `EXISTS` instead of `IN` with big lists), select fewer columns, `ANALYZE` to refresh statistics.

**Q38. Partitioning vs sharding?**
**Partitioning** splits one big table into pieces (by range, list or hash) **inside one database** — faster pruning and easier archiving. **Sharding** spreads data across **several database servers** — scales writes but makes joins and transactions across shards hard.

## Transactions and concurrency

**Q39. Explain ACID and the isolation levels.**
**A**tomicity (all or nothing), **C**onsistency (constraints always hold), **I**solation (concurrent transactions don't interfere), **D**urability (committed = survives crashes). Isolation levels: **Read Uncommitted** (dirty reads possible; Postgres treats it as Read Committed), **Read Committed** (Postgres default; no dirty reads), **Repeatable Read** (same row reads stay the same; in Postgres also no phantoms), **Serializable** (as if transactions ran one by one).

**Q40. What is a deadlock and how do you avoid it? Also: OLTP vs OLAP, SQL vs NoSQL?**
A **deadlock** is two transactions each waiting for a lock the other holds; the DB detects it and aborts one. Avoid by locking rows in the **same order**, keeping transactions short, and indexing so fewer rows get locked. **OLTP** = many small, fast read/write transactions (orders, payments); **OLAP** = big read-only analytical queries over history (reports). **SQL** databases have fixed schemas, joins and strong ACID; **NoSQL** (document, key-value, column, graph) trades some of that for flexible schemas and easy horizontal scaling.

---
← [Exercises](02-exercises.md) | [Section overview](README.md) · [Quick view](notes.md) | [Cheat Sheet (PostgreSQL)](04-cheat-sheet.md) →
