# Upsert (INSERT ... ON CONFLICT)
> Part of **Modifying Data** (GeeksforGeeks PostgreSQL tutorial, section 7). Notes are in my own words.

**Upsert** = **up**date + in**sert**. You try to insert a row; if a row with the same key **already exists** (a **conflict**), Postgres **updates** that row instead, or **skips** the insert. In Postgres you write it as **`INSERT ... ON CONFLICT`** (available since 9.5).

Why use it:
- It **stops duplicate rows** on a `PRIMARY KEY` or `UNIQUE` column.
- It makes **data sync** and **bulk loads** simple: one statement instead of "check if it exists, then insert or update".
- It is **safe under concurrency** (my addition): two sessions running the same upsert at the same time will not both insert. A "SELECT, then INSERT" written by hand can race.

## Syntax
```sql
-- no-run
INSERT INTO table_name (column1, column2, ...)
VALUES (value1, value2, ...)
ON CONFLICT (conflict_column)
DO UPDATE SET column2 = EXCLUDED.column2, ...
          [WHERE condition];

-- or, to skip the row
INSERT INTO table_name (...) VALUES (...)
ON CONFLICT (conflict_column) DO NOTHING;
```

| Term | Meaning |
|---|---|
| `table_name` | the table to insert into / update |
| `conflict_column` | the **conflict target**: a column (or columns) that has a `PRIMARY KEY` or `UNIQUE` constraint/index; a duplicate value there is the "conflict" |
| `EXCLUDED` | a special row name that holds the values you **tried** to insert (the row that was "excluded" by the conflict) |
| `DO UPDATE` | on conflict, update the existing row |
| `DO NOTHING` | on conflict, skip this row silently |

Inside `DO UPDATE`:
- `column` or `table_name.column` = the value **already in the table** (old row).
- `EXCLUDED.column` = the value **you tried to insert** (new row).

```
  you insert (id=2, qty=40)           table already has (id=2, qty=15)
          |                                       |
          v                                       v
   EXCLUDED.qty = 40                    stock.qty = 15
          \___________ ON CONFLICT (id) ___________/
                              |
             DO UPDATE SET qty = EXCLUDED.qty   -> row becomes qty = 40
             DO NOTHING                         -> row stays qty = 15
```

## Working: the sample table and five examples
```sql
DROP TABLE IF EXISTS stock CASCADE;
CREATE TABLE stock (
    item_id   INT PRIMARY KEY,
    item_name TEXT NOT NULL,
    qty       INT,
    price     NUMERIC(8,2)
);
INSERT INTO stock VALUES
 (1, 'Pen',      100, 10.00),
 (2, 'Notebook',  15, 55.00),
 (3, 'Eraser',    60,  5.00);

-- Example 1: the id already exists -> the existing row is UPDATED
INSERT INTO stock (item_id, item_name, qty, price)
VALUES (2, 'Notebook', 40, 58.00)
ON CONFLICT (item_id)
DO UPDATE SET qty = EXCLUDED.qty, price = EXCLUDED.price;

-- Example 2: the id does not exist -> a NEW row is inserted
INSERT INTO stock (item_id, item_name, qty, price)
VALUES (4, 'Ruler', 30, 20.00)
ON CONFLICT (item_id)
DO UPDATE SET qty = EXCLUDED.qty, price = EXCLUDED.price;

-- Example 3: DO NOTHING -> id 1 exists, so this row is skipped (no error)
INSERT INTO stock (item_id, item_name, qty, price)
VALUES (1, 'Gel Pen', 999, 25.00)
ON CONFLICT (item_id) DO NOTHING;

SELECT * FROM stock ORDER BY item_id;
--  item_id | item_name | qty | price
-- ---------+-----------+-----+-------
--        1 | Pen       | 100 | 10.00
--        2 | Notebook  |  40 | 58.00
--        3 | Eraser    |  60 |  5.00
--        4 | Ruler     |  30 | 20.00
-- (4 rows)
```

Results: Notebook got the new qty and price (Example 1), Ruler was added (Example 2), and Pen is unchanged (Example 3 skipped).

### Example 4: ON CONFLICT ON CONSTRAINT
Instead of naming the column, you can name the **constraint**. A primary key made inline gets the default name `<table>_pkey`, so here it is `stock_pkey`.

```sql
DROP TABLE IF EXISTS stock CASCADE;
CREATE TABLE stock (item_id INT PRIMARY KEY, item_name TEXT NOT NULL, qty INT, price NUMERIC(8,2));
INSERT INTO stock VALUES (1, 'Pen', 100, 10.00), (3, 'Eraser', 60, 5.00);

-- find the constraint name (in psql: \d stock)
SELECT conname, contype FROM pg_constraint WHERE conrelid = 'stock'::regclass;
--   conname   | contype
-- ------------+---------
--  stock_pkey | p
-- (1 row)

INSERT INTO stock (item_id, item_name, qty, price)
VALUES (3, 'Eraser', 75, 6.00)
ON CONFLICT ON CONSTRAINT stock_pkey
DO UPDATE SET qty = EXCLUDED.qty, price = EXCLUDED.price;

SELECT * FROM stock ORDER BY item_id;
--  item_id | item_name | qty | price
-- ---------+-----------+-----+-------
--        1 | Pen       | 100 | 10.00
--        3 | Eraser    |  75 |  6.00
-- (2 rows)
```

Naming the column `(item_id)` is usually clearer; `ON CONSTRAINT` is useful when the unique rule covers **several columns** or you want to be exact about which constraint you mean. (my addition)

### Example 5: DO UPDATE ... WHERE
A `WHERE` after `DO UPDATE SET` decides **whether the update really happens**. If the condition is false, the row is left alone (and no error is raised). Here we only refresh the row if the current qty is above 50.

```sql
DROP TABLE IF EXISTS stock CASCADE;
CREATE TABLE stock (item_id INT PRIMARY KEY, item_name TEXT NOT NULL, qty INT, price NUMERIC(8,2));
INSERT INTO stock VALUES (1, 'Pen', 100, 10.00), (2, 'Notebook', 15, 55.00);

-- qty of Pen is 100 (> 50) -> updated
INSERT INTO stock VALUES (1, 'Pen', 80, 12.00)
ON CONFLICT (item_id)
DO UPDATE SET qty = EXCLUDED.qty, price = EXCLUDED.price
WHERE stock.qty > 50;

-- qty of Notebook is 15 (not > 50) -> NOT updated
INSERT INTO stock VALUES (2, 'Notebook', 90, 60.00)
ON CONFLICT (item_id)
DO UPDATE SET qty = EXCLUDED.qty, price = EXCLUDED.price
WHERE stock.qty > 50;

SELECT * FROM stock ORDER BY item_id;
--  item_id | item_name | qty | price
-- ---------+-----------+-----+-------
--        1 | Pen       |  80 | 12.00
--        2 | Notebook  |  15 | 55.00
-- (2 rows)
```

Note: inside the `WHERE` write `stock.qty` (table name), because a bare `qty` would be ambiguous between the old row and `EXCLUDED`.

## More upsert patterns (my addition)

### Add to the old value instead of replacing it
A very common need: "if the item exists, **add** the new quantity to it".

```sql
DROP TABLE IF EXISTS cart CASCADE;
CREATE TABLE cart (customer TEXT, product TEXT, qty INT, PRIMARY KEY (customer, product));
INSERT INTO cart VALUES ('Asha', 'Pen', 2);

-- multi-row upsert; conflict target is the two-column primary key
INSERT INTO cart VALUES ('Asha', 'Pen', 3), ('Asha', 'Ink', 1), ('Ravi', 'Pen', 5)
ON CONFLICT (customer, product)
DO UPDATE SET qty = cart.qty + EXCLUDED.qty;

SELECT * FROM cart ORDER BY customer, product;
--  customer | product | qty
-- ----------+---------+-----
--  Asha     | Ink     |   1
--  Asha     | Pen     |   5
--  Ravi     | Pen     |   5
-- (3 rows)
```

### Was it an insert or an update?
`RETURNING` works with upsert. A known Postgres trick: the hidden system column `xmax` is `0` for a freshly inserted row and non-zero for a row that was updated.

```sql
DROP TABLE IF EXISTS cart CASCADE;
CREATE TABLE cart (customer TEXT, product TEXT, qty INT, PRIMARY KEY (customer, product));
INSERT INTO cart VALUES ('Asha', 'Pen', 2);

INSERT INTO cart VALUES ('Asha', 'Pen', 3), ('Neha', 'Ink', 1)
ON CONFLICT (customer, product)
DO UPDATE SET qty = cart.qty + EXCLUDED.qty
RETURNING customer, product, qty, (xmax = 0) AS inserted;
--  customer | product | qty | inserted
-- ----------+---------+-----+----------
--  Asha     | Pen     |   5 | f
--  Neha     | Ink     |   1 | t
-- (2 rows)
```

With `DO NOTHING`, skipped rows are **not** returned by `RETURNING` (only rows actually inserted).

### Things that go wrong
```sql
-- no-run
DROP TABLE IF EXISTS cart CASCADE;
CREATE TABLE cart (customer TEXT, product TEXT, qty INT, PRIMARY KEY (customer, product));
-- 1. the same key twice in ONE upsert statement
INSERT INTO cart VALUES ('Asha', 'Pen', 1), ('Asha', 'Pen', 2)
ON CONFLICT (customer, product) DO UPDATE SET qty = EXCLUDED.qty;
-- ERROR: ON CONFLICT DO UPDATE command cannot affect row a second time
-- HINT: Ensure that no rows proposed for insertion within the same command have duplicate constrained values.
-- 2. the conflict target has no unique constraint/index
INSERT INTO cart VALUES ('Asha', 'Pen', 1)
ON CONFLICT (qty) DO NOTHING;
-- ERROR: there is no unique or exclusion constraint matching the ON CONFLICT specification
```

Fix 1: remove duplicates from the input first (for example `SELECT DISTINCT ON (key) ...`). Fix 2: the column list after `ON CONFLICT` must match a `PRIMARY KEY` / `UNIQUE` index exactly. `DO NOTHING` **without** a target is allowed and skips a conflict on any unique constraint.

| Database | Upsert syntax |
|---|---|
| PostgreSQL / SQLite | `INSERT ... ON CONFLICT (key) DO UPDATE / DO NOTHING` |
| MySQL | `INSERT ... ON DUPLICATE KEY UPDATE col = VALUES(col)` (or a row alias in 8.0.19+) |
| SQL Server / Oracle | `MERGE INTO ...` |

## One line to remember
`INSERT ... ON CONFLICT (key) DO UPDATE SET col = EXCLUDED.col [WHERE ...]` updates on duplicate, `DO NOTHING` skips it; `EXCLUDED` is the row you tried to insert.

---
← [DELETE](03-delete.md) | [Section overview](README.md) · [Quick view](notes.md) | [MERGE (PostgreSQL 15+) (my addition)](05-merge.md) →
