# SQL Queries — quick view
> Source topics: GeeksforGeeks SQL tutorial, section 5. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [SELECT](01-select-query.md) | Reads rows into a result set and never changes the table. |
| 02 | [INSERT INTO](02-insert-into-statement.md) | Adds rows: all columns, named columns, or copied with `INSERT ... SELECT`. |
| 03 | [Insert multiple rows](03-insert-multiple-rows.md) | Many `(...)` tuples in one `VALUES` list: one round trip instead of many. |
| 04 | [UPDATE](04-update-statement.md) | `SET` new values on rows chosen by `WHERE`; no WHERE = every row. |
| 05 | [DELETE](05-delete-statement.md) | Removes rows but keeps the table; undo only inside a transaction. |
| 06 | [Delete duplicate rows](06-delete-duplicate-rows.md) | Find with `GROUP BY ... HAVING COUNT(*) > 1`, keep one per group, delete the rest. |
| 07 | [Dynamic SQL](07-dynamic-sql.md) | Build the query as text at run time, then execute it safely. |
| 08 | [Mini project: employee data](08-mini-project-employee-data-analysis.md) | Small HR database that uses every statement of the section. |

## CRUD in one table

| Letter | Statement | Type | Changes data? |
|---|---|---|---|
| C | `INSERT` | DML | yes |
| R | `SELECT` | DQL | no |
| U | `UPDATE` | DML | yes |
| D | `DELETE` | DML | yes |

Order you must **write** the clauses of a SELECT:

```
SELECT -> FROM -> WHERE -> GROUP BY -> HAVING -> ORDER BY -> LIMIT
```

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
SELECT col1, col2 FROM t WHERE cond ORDER BY col1 LIMIT 3;

INSERT INTO t VALUES (v1, v2, v3);                      -- all columns, in order
INSERT INTO t (col1, col2) VALUES (v1, v2);             -- named columns
INSERT INTO t (col1, col2) VALUES (1, 'a'), (2, 'b');   -- many rows
INSERT INTO t2 SELECT * FROM t1 WHERE cond;             -- copy from a query
INSERT INTO t VALUES (6, 'Asha') RETURNING id;          -- get values back

UPDATE t SET col1 = v1, col2 = v2 WHERE cond;
DELETE FROM t WHERE cond;                               -- no "*" in DELETE

BEGIN; DELETE FROM t; ROLLBACK;                         -- test, then undo

-- duplicates: keep the smallest id per group
DELETE FROM t
WHERE id NOT IN (SELECT MIN(id) FROM t GROUP BY col_a, col_b);

-- duplicates without an id (PostgreSQL ctid)
DELETE FROM t a USING t b
WHERE a.ctid > b.ctid AND a.col_a = b.col_a AND a.col_b = b.col_b;

-- dynamic SQL inside PL/pgSQL
EXECUTE format('SELECT count(*) FROM %I WHERE name = $1', tbl) INTO n USING val;
```

## Which tool when

| Job | Use |
|---|---|
| First N rows | `LIMIT n` (Postgres/MySQL), `TOP n` (SQL Server), `FETCH FIRST n ROWS ONLY` (standard) — always with `ORDER BY` |
| Remove some rows | `DELETE ... WHERE` |
| Empty a big table fast | `TRUNCATE` (DDL, no WHERE, no row triggers) |
| Remove the table itself | `DROP TABLE` |
| Delete duplicates with an id | `MIN(id)` + `GROUP BY`, or `ROW_NUMBER() ... WHERE rn > 1`, or a CTE |
| Delete fully identical rows | `DISTINCT` into a temp table, or the `ctid` trick |
| Table/column name known only at run time | dynamic SQL |

Dynamic SQL, SQL Server vs PostgreSQL:

| Job | SQL Server | PostgreSQL |
|---|---|---|
| Run a string | `EXEC sp_executesql @sql` | `EXECUTE sql_text` |
| Quote a name | `QUOTENAME(@t)` | `format('%I', t)` |
| Quote a value | parameters | `format('%L', v)` |
| Parameters | `@p` + type list | `$1` + `USING v` |

## Traps to remember

- **No WHERE in UPDATE or DELETE = every row.** Test the WHERE with a SELECT first.
- **Auto-commit:** psql commits each statement, so a plain DELETE cannot be rolled back. Start with `BEGIN;` if you may need to undo.
- **Column count must match:** the number of values must equal the number of columns, or the INSERT fails.
- **`DELETE * FROM t` is invalid** in real SQL databases.
- **MySQL error 1093:** it will not read the same table in a DELETE subquery; wrap it in another `SELECT ... FROM (...) AS x`.
- **`%s` in `format()` is SQL injection waiting to happen.** Use `%I` for names and `%L` or `USING` for values.
- **After removing duplicates, add a `UNIQUE` constraint** so they cannot come back.

### One line to remember
SELECT reads, INSERT adds (one or many rows, or from a SELECT), UPDATE changes (WHERE!), DELETE removes rows but keeps the table (WHERE!), duplicates are found with GROUP BY/HAVING and removed with MIN id or ROW_NUMBER, and dynamic SQL builds query text at run time – always quote names (`%I`) and parameterise values.

## Practice questions

**1.** What is the difference between `WHERE` and `HAVING`? Write a query that lists departments with an average salary above 60000.
<details><summary>Answer</summary>

`WHERE` filters individual rows **before** grouping; `HAVING` filters groups **after** `GROUP BY` and may use aggregates.
```sql
-- no-run
SELECT dept_id, AVG(salary) FROM employee
GROUP BY dept_id
HAVING AVG(salary) > 60000;
```
</details>

**2.** You run `UPDATE employee SET salary = 50000;` by mistake in psql. Can you undo it? How would you have protected yourself?
<details><summary>Answer</summary>

No – psql auto-commits each statement, so the change is permanent (only a backup helps). Protection: start with `BEGIN;`, run the UPDATE, check with SELECT, then `COMMIT;` or `ROLLBACK;`. And always write a `WHERE` (test it first with a SELECT).
</details>

**3.** A table `visit(first_name, country)` has no id and contains exact duplicate rows. Name two ways to clean it in PostgreSQL.
<details><summary>Answer</summary>

(a) `CREATE TEMP TABLE c AS SELECT DISTINCT * FROM visit; TRUNCATE visit; INSERT INTO visit SELECT * FROM c;`
(b) Use the hidden `ctid`: `DELETE FROM visit a USING visit b WHERE a.ctid > b.ctid AND a.first_name = b.first_name AND a.country = b.country;`
Then add `UNIQUE (first_name, country)`.
</details>

**4.** In `format()`, what do `%I`, `%L` and `%s` do, and which one must never be used for user-typed values?
<details><summary>Answer</summary>

`%I` quotes an identifier (table/column name), `%L` quotes a literal value, `%s` inserts text unchanged. Never use `%s` for user input – it allows SQL injection. Use `%L`, or better `EXECUTE ... USING` parameters.
</details>
