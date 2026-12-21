# Modifying Data — quick view
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 7. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [INSERT](01-insert.md) | Adds one or many rows; missing columns get their default; `RETURNING` gives back generated ids. |
| 02 | [UPDATE](02-update.md) | Changes existing rows chosen by WHERE; `FROM` pulls values from another table. |
| 03 | [DELETE](03-delete.md) | Removes rows but keeps the table; `USING` joins another table; compare with TRUNCATE. |
| 04 | [Upsert (INSERT ... ON CONFLICT)](04-upsert.md) | Insert, or update / skip when the key already exists; `EXCLUDED` is the row you tried to insert. |
| 05 | [MERGE (PostgreSQL 15+) (my addition)](05-merge.md) | Standard SQL sync: per source row, UPDATE / DELETE / INSERT by match status. |
| 06 | [Mini project: inventory sync](06-mini-project-inventory-sync.md) | Nightly supplier feed synced into inventory with an audit log, using every statement above. |

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
INSERT INTO t (a, b) VALUES (1, 'x'), (2, 'y');          -- many rows, one statement
INSERT INTO t (a, b) VALUES (3, DEFAULT);                -- use the column default
INSERT INTO t DEFAULT VALUES;                            -- every column gets its default
INSERT INTO t (a, b) SELECT a, b FROM other WHERE ...;   -- copy rows from a query
INSERT INTO orders (customer) VALUES ('Asha') RETURNING order_id;

UPDATE t SET qty = qty + 5, price = 99 WHERE id = 1 RETURNING *;
UPDATE t SET price = n.price FROM new_prices n WHERE t.id = n.id;   -- join in UPDATE

DELETE FROM t WHERE id = 1 RETURNING *;
DELETE FROM t USING other o WHERE t.id = o.id;                       -- join in DELETE
TRUNCATE t RESTART IDENTITY;                                         -- all rows, fast

INSERT INTO stock (id, qty) VALUES (2, 40)
ON CONFLICT (id) DO UPDATE SET qty = stock.qty + EXCLUDED.qty
                 WHERE stock.qty > 0;                    -- optional: only update when true
INSERT INTO stock (id, qty) VALUES (2, 40)
ON CONFLICT ON CONSTRAINT stock_pkey DO NOTHING;         -- skip duplicates

MERGE INTO target t
USING source s ON t.key = s.key
WHEN MATCHED AND s.qty = 0 THEN DELETE
WHEN MATCHED THEN UPDATE SET qty = s.qty
WHEN NOT MATCHED THEN INSERT (key, qty) VALUES (s.key, s.qty);
```

## Which tool when

| | `DELETE FROM t` | `TRUNCATE t` |
|---|---|---|
| `WHERE` | yes | no, always all rows |
| Speed on big tables | slower, row by row | very fast |
| Row DELETE triggers | fire | do not fire |
| `RETURNING` | yes | no |
| Reset identity | no | `RESTART IDENTITY` |
| `ROLLBACK` in a transaction | yes | yes (in Postgres) |

| | `INSERT ... ON CONFLICT` | `MERGE` |
|---|---|---|
| Available | PG 9.5+ | PG 15+ (`RETURNING`, `BY SOURCE` in PG 17) |
| Needs a unique index | yes | no, any join condition |
| Can delete | no | yes |
| Safe against concurrent inserts of the same key | yes | no |
| Standard SQL | no | yes |

| Task | PostgreSQL | MySQL | SQL Server |
|---|---|---|---|
| New id back | `RETURNING id` | `LAST_INSERT_ID()` | `OUTPUT INSERTED.id` |
| Update with join | `UPDATE t ... FROM o WHERE ...` | `UPDATE t JOIN o ON ... SET ...` | `UPDATE t SET ... FROM t JOIN o ON ...` |
| Upsert | `ON CONFLICT ... DO UPDATE` | `ON DUPLICATE KEY UPDATE` | `MERGE` |

## Traps to remember

- **No WHERE = every row** for UPDATE and DELETE. Test the WHERE with a SELECT first, or use `BEGIN` ... `ROLLBACK`.
- **Write the column list** in INSERT; without it you must give every column in table order.
- **A multi-row INSERT is all-or-nothing:** one bad row fails the whole statement.
- **Common INSERT errors:** duplicate key, value/column count mismatch, wrong type (`'forty'` for int; `'41'` is fine), NOT NULL violation.
- **`GENERATED ALWAYS AS IDENTITY`** refuses your own value unless you add `OVERRIDING SYSTEM VALUE`.
- **`UPDATE ... FROM` with two matches** for one row uses only one of them, unpredictably — keep the join one-to-one; do not repeat the target table in FROM.
- **Subquery UPDATE without `WHERE EXISTS`** sets unmatched rows to NULL.
- **Upsert hitting the same key twice in one statement** fails; remove duplicates from the input first. The conflict target must match a PK / UNIQUE index exactly.
- **Inside `DO UPDATE ... WHERE`** write `table.col` — a bare name is ambiguous with `EXCLUDED`.
- **`DO NOTHING` rows are not returned** by `RETURNING`. Use `xmax = 0` to tell an insert from an update.
- **MERGE:** WHEN clauses are checked in order; a target row may match only one source row.

### One line to remember
To change data in Postgres: `INSERT` adds, `UPDATE` changes, `DELETE` removes, `ON CONFLICT` upserts, `MERGE` syncs — and `RETURNING` lets every one of them show you exactly which rows it touched.

## Practice questions

**Practice question 1:** A table `users(id INT PRIMARY KEY, email TEXT UNIQUE, logins INT)`. Write one statement that inserts `(7, 'asha@x.com', 1)`, but if id 7 already exists, increases `logins` by 1 instead.
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS users CASCADE;
CREATE TABLE users (id INT PRIMARY KEY, email TEXT UNIQUE, logins INT);
INSERT INTO users VALUES (7, 'asha@x.com', 1)
ON CONFLICT (id) DO UPDATE SET logins = users.logins + 1;
INSERT INTO users VALUES (7, 'asha@x.com', 1)
ON CONFLICT (id) DO UPDATE SET logins = users.logins + 1;
SELECT * FROM users;
--  id |   email    | logins
-- ----+------------+--------
--   7 | asha@x.com |      2
-- (1 row)
```
The first run inserts, the second run hits the conflict and adds 1. Use `users.logins` (old value), not `EXCLUDED.logins` (always 1).
</details>

**Practice question 2:** What is the difference between `DELETE FROM t;` and `DROP TABLE t;`?
<details><summary>Answer</summary>

`DELETE FROM t;` removes **all rows** but the table, its columns, indexes and constraints **stay**, so you can insert again. `DROP TABLE t;` removes the **table itself** (structure and data). (`TRUNCATE t;` is the fast way to empty it.)
</details>

**Practice question 3:** You run `UPDATE products p SET price = pl.new_price FROM price_list pl WHERE p.sku = pl.sku;` and `price_list` has two rows for sku `P1` (60 and 70). What price does `P1` get?
<details><summary>Answer</summary>

It is **not defined** — Postgres updates the row only once and uses whichever matching `price_list` row it meets first. No error is raised. Make the source unique (primary key on `price_list.sku`, or aggregate it first) so the result is predictable. (`MERGE` would raise an error in this situation instead.)
</details>

**Practice question 4:** How do you insert a row into `orders` (with an identity `order_id`) and get the new id back in the same statement?
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY, customer TEXT);
INSERT INTO orders (customer) VALUES ('Karan') RETURNING order_id;
--  order_id
-- ----------
--         1
-- (1 row)
```
</details>
