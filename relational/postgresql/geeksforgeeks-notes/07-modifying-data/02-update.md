# UPDATE
> Part of **Modifying Data** (GeeksforGeeks PostgreSQL tutorial, section 7). Notes are in my own words.

The **`UPDATE`** statement **changes values in rows that already exist**.

Key points:
- The **`WHERE`** clause chooses **which rows** change.
- If you **leave out `WHERE`**, **every row** in the table changes.
- You can change **several columns** in one statement.

## Syntax
```sql
-- no-run
UPDATE table_name
SET column1 = value1,
    column2 = value2
WHERE condition;
```

| Part | Meaning |
|---|---|
| `table_name` | the table whose rows you change |
| `SET` | the column(s) and their new values; the new value can be an **expression** that uses the old value (`stock = stock + 5`) |
| `WHERE` | the filter; only rows where the condition is true are changed |

## Working: the sample table and four examples
A small `novels` table. After each update we run a `SELECT` to check the change.

```sql
DROP TABLE IF EXISTS novels CASCADE;
CREATE TABLE novels (
    novel_id INT PRIMARY KEY,
    title    TEXT,
    writer   TEXT,
    price    NUMERIC(6,2),
    stock    INT
);
INSERT INTO novels VALUES
 (1, 'River Song',     'Asha Rao',   350.00, 12),
 (2, 'Night Market',   'Ravi Menon', 420.00,  4),
 (3, 'Paper Kites',    'Neha Gupta', 199.00, 20),
 (4, 'The Last Train', 'Karan Shah', 275.00,  0);

-- Example 1: update a single column of one row
UPDATE novels SET price = 380.00 WHERE novel_id = 1;
SELECT novel_id, title, price FROM novels WHERE novel_id = 1;
--  novel_id |   title    | price
-- ----------+------------+--------
--         1 | River Song | 380.00
-- (1 row)

-- Example 2: update several columns of one row
UPDATE novels SET price = 399.00, stock = 10 WHERE novel_id = 2;
SELECT novel_id, title, price, stock FROM novels WHERE novel_id = 2;
--  novel_id |    title     | price  | stock
-- ----------+--------------+--------+-------
--         2 | Night Market | 399.00 |    10
-- (1 row)

-- Example 3: update many rows, using the old value in an expression
UPDATE novels SET stock = stock + 5 WHERE price < 300;
SELECT novel_id, title, price, stock FROM novels ORDER BY novel_id;
--  novel_id |     title      | price  | stock
-- ----------+----------------+--------+-------
--         1 | River Song     | 380.00 |    12
--         2 | Night Market   | 399.00 |    10
--         3 | Paper Kites    | 199.00 |    25
--         4 | The Last Train | 275.00 |     5
-- (4 rows)

-- Example 4: no WHERE => every row changes
UPDATE novels SET writer = 'Unknown';
SELECT novel_id, title, writer FROM novels ORDER BY novel_id;
--  novel_id |     title      | writer
-- ----------+----------------+---------
--         1 | River Song     | Unknown
--         2 | Night Market   | Unknown
--         3 | Paper Kites    | Unknown
--         4 | The Last Train | Unknown
-- (4 rows)
```

Example 3 matched two rows (prices 199 and 275), so both got 5 more in stock. Example 4 had no `WHERE`, so all four writers were overwritten.

**Safety habit (my addition):** before a risky update, run the same `WHERE` in a `SELECT` first, or wrap it in a transaction so you can undo it:

```sql
DROP TABLE IF EXISTS novels CASCADE;
CREATE TABLE novels (novel_id INT PRIMARY KEY, title TEXT, price NUMERIC(6,2));
INSERT INTO novels VALUES (1, 'River Song', 350), (2, 'Night Market', 420);

BEGIN;
UPDATE novels SET price = 0;          -- oops, forgot WHERE
SELECT * FROM novels ORDER BY novel_id;
--  novel_id |    title     | price
-- ----------+--------------+-------
--         1 | River Song   |  0.00
--         2 | Night Market |  0.00
-- (2 rows)
ROLLBACK;                             -- undo everything since BEGIN
SELECT * FROM novels ORDER BY novel_id;
--  novel_id |    title     | price
-- ----------+--------------+--------
--         1 | River Song   | 350.00
--         2 | Night Market | 420.00
-- (2 rows)
```

## RETURNING with UPDATE (my addition)
`RETURNING` shows the rows **after** the change. Very handy to confirm exactly which rows were touched.

```sql
DROP TABLE IF EXISTS accounts CASCADE;
CREATE TABLE accounts (acc_id INT PRIMARY KEY, holder TEXT, balance NUMERIC(10,2));
INSERT INTO accounts VALUES (1, 'Asha', 5000), (2, 'Ravi', 800), (3, 'Neha', 12000);

-- give 2% interest to balances of 1000 or more and show the new values
UPDATE accounts
SET balance = balance * 1.02
WHERE balance >= 1000
RETURNING acc_id, holder, balance AS new_balance;
--  acc_id | holder | new_balance
-- --------+--------+-------------
--       1 | Asha   |     5100.00
--       3 | Neha   |    12240.00
-- (2 rows)
```

## UPDATE ... FROM — update using another table (my addition)
Postgres lets you **join another table** into an `UPDATE` with a `FROM` clause. The join condition goes in `WHERE`.

```sql
DROP TABLE IF EXISTS products CASCADE;
DROP TABLE IF EXISTS price_list CASCADE;
CREATE TABLE products   (sku TEXT PRIMARY KEY, name TEXT, price NUMERIC(8,2));
CREATE TABLE price_list (sku TEXT PRIMARY KEY, new_price NUMERIC(8,2));

INSERT INTO products VALUES ('P1', 'Notebook', 60), ('P2', 'Pen', 15), ('P3', 'Stapler', 140);
INSERT INTO price_list VALUES ('P1', 65), ('P3', 150);

UPDATE products AS p
SET price = pl.new_price
FROM price_list AS pl
WHERE p.sku = pl.sku
RETURNING p.sku, p.name, p.price;
--  sku |   name   | price
-- -----+----------+--------
--  P1  | Notebook |  65.00
--  P3  | Stapler  | 150.00
-- (2 rows)
```

Rules to remember:
- Do **not** repeat the target table (`products`) in `FROM`, unless you really want a self-join.
- If one target row matches **two** rows in the `FROM` table, Postgres uses **only one of them** and you cannot know which. Make sure the join is one-to-one.

You can also write it with a **subquery**, which works in every database:

```sql
DROP TABLE IF EXISTS products CASCADE;
DROP TABLE IF EXISTS price_list CASCADE;
CREATE TABLE products   (sku TEXT PRIMARY KEY, name TEXT, price NUMERIC(8,2));
CREATE TABLE price_list (sku TEXT PRIMARY KEY, new_price NUMERIC(8,2));
INSERT INTO products VALUES ('P1', 'Notebook', 60), ('P2', 'Pen', 15), ('P3', 'Stapler', 140);
INSERT INTO price_list VALUES ('P1', 65), ('P3', 150);

UPDATE products p
SET price = (SELECT pl.new_price FROM price_list pl WHERE pl.sku = p.sku)
WHERE EXISTS (SELECT 1 FROM price_list pl WHERE pl.sku = p.sku);

SELECT * FROM products ORDER BY sku;
--  sku |   name   | price
-- -----+----------+--------
--  P1  | Notebook |  65.00
--  P2  | Pen      |  15.00
--  P3  | Stapler  | 150.00
-- (3 rows)
```

The `WHERE EXISTS` is important: without it, `P2` (no new price) would be set to `NULL`.

| Database | Update with a join |
|---|---|
| PostgreSQL | `UPDATE t SET ... FROM other WHERE t.id = other.id` |
| MySQL | `UPDATE t JOIN other ON ... SET ...` |
| SQL Server | `UPDATE t SET ... FROM t JOIN other ON ...` |

## One line to remember
`UPDATE t SET col = expr WHERE ...` — always check the `WHERE`; use `FROM` to pull values from another table and `RETURNING` to see the result.

See also: [SQL notes — UPDATE with JOIN](../../../sql/geeksforgeeks-notes/09-sql-joins/notes.md)

---
← [INSERT](01-insert.md) | [Section overview](README.md) · [Quick view](notes.md) | [DELETE](03-delete.md) →
