# Miscellaneous SQL Topics — quick view
> Source topics: GeeksforGeeks SQL tutorial, section 14. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Pivot and unpivot](01-pivot-and-unpivot.md) | Pivot turns row values into columns (with an aggregate); unpivot turns columns back into rows. |
| 02 | [Triggers](02-triggers.md) | Code the database runs by itself on INSERT/UPDATE/DELETE; in Postgres = trigger function + `CREATE TRIGGER`. |
| 03 | [SQL hosting](03-sql-hosting.md) | Where the database lives: on-prem, cloud, shared, dedicated, managed or serverless. |
| 04 | [Performance tuning](04-sql-performance-tuning.md) | Measure with `EXPLAIN ANALYZE`, then fewer columns, early filters, explicit joins, good indexes. |
| 05 | [Stored procedures](05-stored-procedures.md) | Named logic saved in the database; procedure = `CALL` and may commit, function = `SELECT` and returns data. |
| 06 | [Transactions](06-transactions.md) | `BEGIN` … `COMMIT` is all-or-nothing (ACID); savepoints undo just part of the work. |
| 07 | [Window functions](07-window-functions.md) | Calculate over related rows **without merging them**: ranks, running totals, `LAG`/`LEAD`. |
| 08 | [Cursors](08-cursors.md) | Walk a result row by row (declare, open, fetch, close) — slow, use only when set-based SQL can't. |
| 09 | [CTE](09-cte.md) | `WITH name AS (...)` is a named temporary result for one statement; `WITH RECURSIVE` walks trees. |
| 10 | [Database tuning](10-database-tuning.md) | Tune the design (normalize), the access paths (indexes) and the queries. |

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
-- pivot: one FILTER per wanted column (no PIVOT keyword in Postgres)
SELECT student,
       SUM(marks) FILTER (WHERE subject = 'Maths')   AS maths,
       SUM(marks) FILTER (WHERE subject = 'Science') AS science
FROM scores GROUP BY student;
-- unpivot: columns -> (name, value) rows
SELECT w.student, v.subject, v.marks
FROM wide w CROSS JOIN LATERAL (VALUES ('maths', w.maths), ('science', w.science)) AS v(subject, marks);

-- trigger = function RETURNS trigger + CREATE TRIGGER
CREATE OR REPLACE FUNCTION set_updated_at() RETURNS trigger AS $$
BEGIN NEW.updated_at := now(); RETURN NEW; END; $$ LANGUAGE plpgsql;
CREATE TRIGGER trg_users_updated BEFORE UPDATE ON users
FOR EACH ROW EXECUTE FUNCTION set_updated_at();

-- procedure (can COMMIT) vs function (returns data)
CREATE OR REPLACE PROCEDURE do_work(p_id INT) LANGUAGE plpgsql AS $$
BEGIN UPDATE t SET done = true WHERE id = p_id; COMMIT; END; $$;
CALL do_work(1);

-- transaction with a savepoint
BEGIN;
  UPDATE accounts SET balance = balance - 500 WHERE name = 'Asha';
  SAVEPOINT s1;
  UPDATE accounts SET balance = balance + 500 WHERE name = 'Ravi';
  ROLLBACK TO SAVEPOINT s1;          -- undo only after s1
COMMIT;

-- window functions
SELECT name, dept, salary,
       DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS rnk,
       SUM(salary)  OVER (ORDER BY hired) AS running_total,
       LAG(salary)  OVER (ORDER BY hired) AS prev_salary
FROM emp;

-- CTE and recursive CTE
WITH dept_avg AS (SELECT dept, AVG(salary) AS avg_sal FROM emp GROUP BY dept)
SELECT * FROM dept_avg WHERE avg_sal > 50000;
WITH RECURSIVE tree AS (
  SELECT id, name, manager_id, 1 AS level FROM emp WHERE manager_id IS NULL   -- anchor
  UNION ALL
  SELECT e.id, e.name, e.manager_id, t.level + 1
  FROM emp e JOIN tree t ON e.manager_id = t.id                               -- recursive
)
SELECT * FROM tree;

-- SQL-level cursor (must be inside a transaction)
BEGIN; DECLARE c CURSOR FOR SELECT * FROM emp; FETCH NEXT FROM c; CLOSE c; COMMIT;
```

## Comparison tables

| Ranking function | Salaries 100, 90, 90, 80 → rank of 80 |
|---|---|
| `ROW_NUMBER()` | always unique: 1, 2, 3, **4** |
| `RANK()` | ties share, then a **gap**: 1, 2, 2, **4** |
| `DENSE_RANK()` | ties share, **no gap**: 1, 2, 2, **3** |

| | PROCEDURE | FUNCTION |
|---|---|---|
| Called with | `CALL p()` | `SELECT f()` / inside any query |
| Returns | nothing, or `INOUT`/`OUT` params | a value, row or set |
| `COMMIT` inside | yes (outside an explicit `BEGIN`) | no |

| Trigger timing | Good for |
|---|---|
| **BEFORE** | checking or changing the row (`NEW.x := ...`) |
| **AFTER** | logging, updating other tables |
| **INSTEAD OF** | making a view writable |

| ACID | One line |
|---|---|
| **Atomicity** | all or nothing |
| **Consistency** | valid state to valid state |
| **Isolation** | no one sees half-done work |
| **Durability** | committed survives a crash |

| Hosting | Pick it for |
|---|---|
| On-premises / dedicated | full control, isolation |
| Cloud / managed | easy scaling, provider does backups and updates |
| Shared | lowest cost |
| Serverless | spiky or low traffic, pay per use |

## Traps to remember

- **Window functions are not allowed in `WHERE`** — wrap them in a subquery or CTE for top-N per group.
- **Forgetting `PARTITION BY`** makes the whole result one window; missing `ORDER BY` makes `LAG` and running totals meaningless.
- **Default frame** with `ORDER BY` is `RANGE ... CURRENT ROW` — ties are one peer group; use `ROWS` for strict row-by-row.
- **`crosstab()` returns NULL** for missing cells, not 0; an aggregated pivot cannot be unpivoted back to the detail rows.
- **A function cannot `COMMIT`** — use a procedure.
- **Recursive CTEs must stop** — add a level limit or the `CYCLE` clause.
- **Filter rows in `WHERE`, not `HAVING`**; avoid needless `SELECT *` and `DISTINCT`.
- **`LIKE '%abc'` cannot use a B-tree index**; a prefix `LIKE 'abc%'` can (in Postgres with `text_pattern_ops` or C collation).
- **Keep transactions short** — never wait for user input inside one.
- **Cursors are slow** on big tables; prefer one set-based `UPDATE ... FROM` or window functions.

### One line to remember
Pivot/unpivot reshape data, triggers and procedures put logic inside the database, transactions make work all-or-nothing, window functions and CTEs make analysis queries clean, cursors are the slow last resort, and tuning starts with `EXPLAIN`.

## Practice questions

**Q1.** In Postgres, show each customer's total order amount for `'online'` and `'store'` channels as two columns, from a table `orders(customer, channel, amount)`.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (customer text, channel text, amount int);
INSERT INTO orders VALUES ('Asha','online',100), ('Asha','store',50), ('Ravi','online',70), ('Asha','online',30);

SELECT customer,
       COALESCE(SUM(amount) FILTER (WHERE channel = 'online'), 0) AS online,
       COALESCE(SUM(amount) FILTER (WHERE channel = 'store'),  0) AS store
FROM orders GROUP BY customer ORDER BY customer;
--  customer | online | store
-- ----------+--------+-------
--  Asha     |    130 |    50
--  Ravi     |     70 |     0
```
</details>

**Q2.** Salaries are 100, 90, 90, 80. What do `RANK()` and `DENSE_RANK()` give for 80 (ordered high to low)?

<details><summary>Answer</summary>

`RANK()` = **4** (two rows share rank 2, so 3 is skipped). `DENSE_RANK()` = **3** (no gap). So "2nd highest distinct salary" questions use `DENSE_RANK`.
</details>

**Q3.** Inside one transaction you run: insert A, `SAVEPOINT s`, insert B, `ROLLBACK TO s`, insert C, `COMMIT`. Which rows are saved?

<details><summary>Answer</summary>

**A and C.** `ROLLBACK TO s` undid only B (work after the savepoint); the transaction stayed open and `COMMIT` saved A and C.
</details>

**Q4.** Why can't a Postgres `FUNCTION` run `COMMIT`, and what should you use instead?

<details><summary>Answer</summary>

A function always runs **inside the calling statement's transaction** (it might be part of a `SELECT`), so it cannot end that transaction. Use a **`PROCEDURE`** called with `CALL` (outside an explicit `BEGIN` block) — procedures may `COMMIT`/`ROLLBACK` in their body.
</details>
