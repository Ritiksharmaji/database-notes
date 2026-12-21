# Modifying Data
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 7. Notes are in my own words.

This section is about the four ways to **change** the rows inside a table:

| Statement | What it does | Postgres extras covered here |
|---|---|---|
| `INSERT` | adds new rows | `DEFAULT`, `INSERT ... SELECT`, `RETURNING` |
| `UPDATE` | changes values in rows that already exist | `UPDATE ... FROM`, `RETURNING` |
| `DELETE` | removes rows | `DELETE ... USING`, `RETURNING` |
| **Upsert** (`INSERT ... ON CONFLICT`) | inserts, or updates/skips if the row already exists | `EXCLUDED`, `DO NOTHING`, `DO UPDATE ... WHERE` |
| `MERGE` (my addition) | one statement that can insert, update and delete by comparing two tables | PG 15+, `RETURNING` and `merge_action()` in PG 17 |

These are the **DML** (Data Manipulation Language) statements. They change data, not the table structure.

## ===== INSERT =====
The **`INSERT`** statement adds **new rows** to a table.

Key points:
- You can give a value for **every column**, or only for **some columns**.
- One `INSERT` can add **one row** or **many rows** at once.
- Columns you leave out get their **default value** (or `NULL` if there is no default). (my addition — the page leaves out columns but does not say what they get)

### Syntax
```sql
-- no-run
INSERT INTO table_name (column1, column2, ...)
VALUES (value1, value2, ...);
```

| Part | Meaning |
|---|---|
| `table_name` | the table that will get the new row |
| `(column1, column2, ...)` | the columns you are filling, in the order you choose |
| `VALUES (value1, value2, ...)` | the values, in the **same order** as the column list |

The column list is optional. If you skip it, you must give a value for **every** column, in the order the columns were created. Writing the column list is safer, because the statement keeps working if someone adds a new column later. (my addition)

### Working: the sample table
We use a `staff` table. `staff_id` is the primary key, so it must be unique.

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (
    staff_id   INT PRIMARY KEY,
    staff_name VARCHAR(50) NOT NULL,
    age        INT,
    salary     NUMERIC(10,2)
);

-- Example 1: insert a single row (all four columns)
INSERT INTO staff (staff_id, staff_name, age, salary)
VALUES (1, 'Asha', 29, 52000);

-- Example 2: insert several rows in one statement
INSERT INTO staff (staff_id, staff_name, age, salary)
VALUES (2, 'Ravi',  34, 61000),
       (3, 'Neha',  26, 45000),
       (4, 'Karan', 41, 78000);

-- Example 3: insert into selected columns only
INSERT INTO staff (staff_id, staff_name)
VALUES (5, 'Meera');

SELECT * FROM staff ORDER BY staff_id;
--  staff_id | staff_name | age |  salary
-- ----------+------------+-----+----------
--         1 | Asha       |  29 | 52000.00
--         2 | Ravi       |  34 | 61000.00
--         3 | Neha       |  26 | 45000.00
--         4 | Karan      |  41 | 78000.00
--         5 | Meera      |     |
-- (5 rows)
```

What happened:
1. **Single row** — one group of values in brackets after `VALUES`.
2. **Multiple rows** — several groups, separated by **commas**. All rows go in as **one statement**, so either all of them are saved or none (if one row fails, the whole statement fails). (my addition)
3. **Selected columns** — only `staff_id` and `staff_name` were given. `age` and `salary` have no default, so they became `NULL` (shown as empty in psql).

**psql tip (my addition):** without `-q`, psql prints a **command tag** after each insert, for example `INSERT 0 3`. The `0` is a leftover field (old table OID, always 0 now) and `3` is the **number of rows inserted**.

### Default values (my addition)
A column can have a `DEFAULT`. You get it by leaving the column out, or by writing the keyword `DEFAULT` in place of a value. `DEFAULT VALUES` fills **every** column with its default.

```sql
DROP TABLE IF EXISTS tickets CASCADE;
CREATE TABLE tickets (
    ticket_id  INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title      TEXT    DEFAULT 'untitled',
    status     TEXT    DEFAULT 'open',
    priority   INT     DEFAULT 3
);

INSERT INTO tickets (title, priority) VALUES ('Login page slow', 1);   -- status left out
INSERT INTO tickets (title, status)   VALUES ('Typo on About page', DEFAULT);
INSERT INTO tickets DEFAULT VALUES;                                     -- every column = its default

SELECT * FROM tickets ORDER BY ticket_id;
--  ticket_id |       title        | status | priority
-- -----------+--------------------+--------+----------
--          1 | Login page slow    | open   |        1
--          2 | Typo on About page | open   |        3
--          3 | untitled           | open   |        3
-- (3 rows)
```

`ticket_id` is an **identity column**: Postgres generates 1, 2, 3 by itself. With `GENERATED ALWAYS` you are not allowed to type your own value (you would need `OVERRIDING SYSTEM VALUE`).

### INSERT ... SELECT (my addition)
Instead of `VALUES`, you can insert the **result of a query**. Useful for copying rows between tables.

```sql
DROP TABLE IF EXISTS applicants CASCADE;
DROP TABLE IF EXISTS hired CASCADE;
CREATE TABLE applicants (name TEXT, score INT);
CREATE TABLE hired      (name TEXT, score INT);

INSERT INTO applicants VALUES ('Asha', 88), ('Ravi', 64), ('Neha', 91), ('Karan', 70);

INSERT INTO hired (name, score)
SELECT name, score FROM applicants WHERE score >= 75;

SELECT * FROM hired ORDER BY name;
--  name | score
-- ------+-------
--  Asha |    88
--  Neha |    91
-- (2 rows)
```

### RETURNING — see what was inserted (my addition)
`RETURNING` is a **Postgres extension**. It makes `INSERT` (also `UPDATE`, `DELETE`, `MERGE`) send back rows, like a `SELECT`. The most common use: get the **id that the database generated**, without a second query.

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (
    order_id   INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer   TEXT NOT NULL,
    amount     NUMERIC(8,2),
    created_on DATE DEFAULT DATE '2026-12-21'
);

INSERT INTO orders (customer, amount)
VALUES ('Asha', 450.00), ('Ravi', 120.50)
RETURNING order_id, customer, created_on;
--  order_id | customer | created_on
-- ----------+----------+------------
--         1 | Asha     | 2026-12-21
--         2 | Ravi     | 2026-12-21
-- (2 rows)

-- RETURNING * gives every column; you can also compute expressions
INSERT INTO orders (customer, amount)
VALUES ('Neha', 999.99)
RETURNING *, amount * 1.18 AS amount_with_gst;
--  order_id | customer | amount | created_on | amount_with_gst
-- ----------+----------+--------+------------+-----------------
--         3 | Neha     | 999.99 | 2026-12-21 |       1179.9882
-- (1 row)
```

| Database | How to get the new id |
|---|---|
| PostgreSQL | `INSERT ... RETURNING id` |
| MySQL | `LAST_INSERT_ID()` after the insert |
| SQL Server | `OUTPUT INSERTED.id` |
| Oracle | `RETURNING id INTO :var` (PL/SQL) |

### Troubleshooting INSERT errors
The page lists four common mistakes. Here is each one with the real Postgres 17 error.

**1. Duplicate primary key** — the key value must be unique.
```sql
-- no-run
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, staff_name VARCHAR(50) NOT NULL, age INT);
INSERT INTO staff VALUES (1, 'Asha', 29);
INSERT INTO staff VALUES (1, 'Ravi', 34);
-- ERROR: duplicate key value violates unique constraint "staff_pkey"
-- DETAIL: Key (staff_id)=(1) already exists.
```
Fix: use a new id, or let Postgres make ids (`GENERATED ... AS IDENTITY`), or use **upsert** (later in this section).

**2. Column count does not match** — the number of values must equal the number of listed columns.
```sql
-- no-run
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, staff_name VARCHAR(50) NOT NULL, age INT);
INSERT INTO staff (staff_id, staff_name) VALUES (2, 'Ravi', 34);
-- ERROR: INSERT has more expressions than target columns
-- LINE 1: ...RT INTO staff (staff_id, staff_name) VALUES (2, 'Ravi', 34);
--                                                                    ^
INSERT INTO staff (staff_id, staff_name, age) VALUES (3, 'Neha');
-- ERROR: INSERT has more target columns than expressions
-- LINE 1: INSERT INTO staff (staff_id, staff_name, age) VALUES (3, 'Ne...
--                                                  ^
```
Fix: count the columns and values again.

**3. Data type mismatch** — each value must be convertible to the column's type.
```sql
-- no-run
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, staff_name VARCHAR(50) NOT NULL, age INT);
INSERT INTO staff VALUES (4, 'Karan', 'forty');
-- ERROR: invalid input syntax for type integer: "forty"
-- LINE 1: INSERT INTO staff VALUES (4, 'Karan', 'forty');
--                                               ^
```
Note: a quoted number like `'41'` **does** work, because Postgres can turn that text into an integer. Only text that is not a number fails.

**4. NOT NULL violation** — a `NOT NULL` column must get a value.
```sql
-- no-run
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, staff_name VARCHAR(50) NOT NULL, age INT);
INSERT INTO staff (staff_id, age) VALUES (5, 30);
-- ERROR: null value in column "staff_name" of relation "staff" violates not-null constraint
-- DETAIL: Failing row contains (5, null, 30).
```
Fix: give the column a value, or give the column a `DEFAULT`.

### One line to remember
`INSERT INTO t (cols) VALUES (...), (...)` adds rows; missing columns get their default; add `RETURNING` to get generated ids back.

See also: [SQL notes — INSERT INTO](../../../sql/geeksforgeeks-notes/05-sql-queries/notes.md)

## ===== UPDATE =====
The **`UPDATE`** statement **changes values in rows that already exist**.

Key points:
- The **`WHERE`** clause chooses **which rows** change.
- If you **leave out `WHERE`**, **every row** in the table changes.
- You can change **several columns** in one statement.

### Syntax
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

### Working: the sample table and four examples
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

### RETURNING with UPDATE (my addition)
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

### UPDATE ... FROM — update using another table (my addition)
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

### One line to remember
`UPDATE t SET col = expr WHERE ...` — always check the `WHERE`; use `FROM` to pull values from another table and `RETURNING` to see the result.

See also: [SQL notes — UPDATE with JOIN](../../../sql/geeksforgeeks-notes/09-sql-joins/notes.md)

## ===== DELETE =====
The **`DELETE`** statement **removes rows** from a table.

Key points:
- The **`WHERE`** clause chooses which rows are removed.
- With **no `WHERE`**, **all rows** are removed.
- Even when all rows are gone, the **table itself stays**: its columns, indexes and constraints are still there. Only the data is gone.

### Syntax
```sql
-- no-run
DELETE FROM table_name
WHERE condition;
```

| Part | Meaning |
|---|---|
| `table_name` | the table to delete rows from |
| `WHERE` | which rows to delete; leave it out and every row goes |

### Working: three examples
```sql
DROP TABLE IF EXISTS members CASCADE;
CREATE TABLE members (
    member_id INT PRIMARY KEY,
    full_name TEXT,
    city      TEXT,
    plan      TEXT
);
INSERT INTO members VALUES
 (1, 'Asha',  'Pune',   'Gold'),
 (2, 'Ravi',  'Delhi',  'Silver'),
 (3, 'Neha',  'Indore', 'Gold'),
 (4, 'Karan', 'Pune',   'Basic'),
 (5, 'Meera', 'Delhi',  'Gold');

-- Example 1: delete one row by its unique id
DELETE FROM members WHERE member_id = 2;
SELECT * FROM members ORDER BY member_id;
--  member_id | full_name |  city  | plan
-- -----------+-----------+--------+-------
--          1 | Asha      | Pune   | Gold
--          3 | Neha      | Indore | Gold
--          4 | Karan     | Pune   | Basic
--          5 | Meera     | Delhi  | Gold
-- (4 rows)

-- Example 2: delete every row that shares a value
DELETE FROM members WHERE plan = 'Gold';
SELECT * FROM members ORDER BY member_id;
--  member_id | full_name | city | plan
-- -----------+-----------+------+-------
--          4 | Karan     | Pune | Basic
-- (1 row)

-- Example 3: delete all rows (no WHERE)
DELETE FROM members;
SELECT * FROM members;
--  member_id | full_name | city | plan
-- -----------+-----------+------+------
-- (0 rows)

-- the table and its primary key still exist
SELECT column_name, data_type FROM information_schema.columns
WHERE table_name = 'members' ORDER BY ordinal_position;
--  column_name | data_type
-- -------------+-----------
--  member_id   | integer
--  full_name   | text
--  city        | text
--  plan        | text
-- (4 rows)
```

In psql you can also check the empty table with `\d members` — the structure is still listed.

### RETURNING with DELETE (my addition)
`RETURNING` gives you the rows **as they were just before deletion**. Good for logging, or for "moving" rows to an archive table in one statement (with a CTE).

```sql
DROP TABLE IF EXISTS sessions CASCADE;
DROP TABLE IF EXISTS sessions_archive CASCADE;
CREATE TABLE sessions (session_id INT PRIMARY KEY, username TEXT, last_seen DATE);
CREATE TABLE sessions_archive (session_id INT, username TEXT, last_seen DATE);
INSERT INTO sessions VALUES
 (1, 'asha',  '2026-12-20'),
 (2, 'ravi',  '2026-10-01'),
 (3, 'neha',  '2026-12-19'),
 (4, 'karan', '2026-09-15');

-- move sessions older than 1 Dec 2026 into the archive, in ONE statement
WITH gone AS (
    DELETE FROM sessions
    WHERE last_seen < DATE '2026-12-01'
    RETURNING *
)
INSERT INTO sessions_archive SELECT * FROM gone;

SELECT 'live' AS where_now, * FROM sessions
UNION ALL
SELECT 'archive', * FROM sessions_archive
ORDER BY where_now, session_id;
--  where_now | session_id | username | last_seen
-- -----------+------------+----------+------------
--  archive   |          2 | ravi     | 2026-10-01
--  archive   |          4 | karan    | 2026-09-15
--  live      |          1 | asha     | 2026-12-20
--  live      |          3 | neha     | 2026-12-19
-- (4 rows)
```

### DELETE ... USING — delete based on another table (my addition)
`USING` is the `DELETE` version of `UPDATE ... FROM`: it joins another table, and the join condition goes in `WHERE`.

```sql
DROP TABLE IF EXISTS enrolments CASCADE;
DROP TABLE IF EXISTS dropped_students CASCADE;
CREATE TABLE enrolments (student TEXT, course TEXT);
CREATE TABLE dropped_students (student TEXT PRIMARY KEY);

INSERT INTO enrolments VALUES
 ('Asha', 'DBMS'), ('Ravi', 'DBMS'), ('Ravi', 'Java'), ('Neha', 'Java'), ('Karan', 'OS');
INSERT INTO dropped_students VALUES ('Ravi'), ('Karan');

DELETE FROM enrolments e
USING dropped_students d
WHERE e.student = d.student
RETURNING e.student, e.course;
--  student | course
-- ---------+--------
--  Ravi    | DBMS
--  Ravi    | Java
--  Karan   | OS
-- (3 rows)

SELECT * FROM enrolments ORDER BY student, course;
--  student | course
-- ---------+--------
--  Asha    | DBMS
--  Neha    | Java
-- (2 rows)
```

The same with a subquery (portable): `DELETE FROM enrolments WHERE student IN (SELECT student FROM dropped_students);`

### DELETE vs TRUNCATE (my addition)
| | `DELETE FROM t` | `TRUNCATE t` |
|---|---|---|
| `WHERE` allowed | yes | no, always all rows |
| Speed on big tables | slower (row by row, leaves dead rows for VACUUM) | very fast (throws away the data files) |
| Fires row `DELETE` triggers | yes | no |
| `RETURNING` | yes | no |
| Reset identity counter | no | yes with `RESTART IDENTITY` |
| Inside a transaction, can `ROLLBACK` | yes | yes (in Postgres) |

### One line to remember
`DELETE FROM t WHERE ...` removes rows but keeps the table; `USING` joins another table; `RETURNING` shows what was removed.

See also: [SQL notes — DELETE Statement](../../../sql/geeksforgeeks-notes/05-sql-queries/notes.md)

## ===== Upsert (INSERT ... ON CONFLICT) =====
**Upsert** = **up**date + in**sert**. You try to insert a row; if a row with the same key **already exists** (a **conflict**), Postgres **updates** that row instead, or **skips** the insert. In Postgres you write it as **`INSERT ... ON CONFLICT`** (available since 9.5).

Why use it:
- It **stops duplicate rows** on a `PRIMARY KEY` or `UNIQUE` column.
- It makes **data sync** and **bulk loads** simple: one statement instead of "check if it exists, then insert or update".
- It is **safe under concurrency** (my addition): two sessions running the same upsert at the same time will not both insert. A "SELECT, then INSERT" written by hand can race.

### Syntax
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

### Working: the sample table and five examples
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

#### Example 4: ON CONFLICT ON CONSTRAINT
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

#### Example 5: DO UPDATE ... WHERE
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

### More upsert patterns (my addition)

#### Add to the old value instead of replacing it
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

#### Was it an insert or an update?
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

#### Things that go wrong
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

### One line to remember
`INSERT ... ON CONFLICT (key) DO UPDATE SET col = EXCLUDED.col [WHERE ...]` updates on duplicate, `DO NOTHING` skips it; `EXCLUDED` is the row you tried to insert.

## ===== MERGE (PostgreSQL 15+) (my addition) =====
`MERGE` is the **SQL-standard** way to sync a **target** table from a **source** (a table, query or `VALUES` list). For each source row it checks a join condition and runs a different action:

```
                 source row
                     |
            ON t.key = s.key ?
           /                  \
      MATCHED               NOT MATCHED
   (row exists in t)      (row only in source)
   UPDATE / DELETE /         INSERT /
   DO NOTHING                DO NOTHING

   NOT MATCHED BY SOURCE (PG 17): row only in target -> UPDATE / DELETE / DO NOTHING
```

### Syntax
```sql
-- no-run
MERGE INTO target_table t
USING source_table s
ON t.key = s.key
WHEN MATCHED [AND condition] THEN
    UPDATE SET col = s.col            -- or DELETE, or DO NOTHING
WHEN NOT MATCHED [BY TARGET] [AND condition] THEN
    INSERT (cols) VALUES (s.cols)     -- or DO NOTHING
WHEN NOT MATCHED BY SOURCE [AND condition] THEN   -- PG 17
    DELETE                            -- or UPDATE SET ..., or DO NOTHING
[RETURNING merge_action(), t.*];      -- PG 17
```

Rules:
1. `WHEN` clauses are checked **in order**; the first one whose condition is true wins for that row.
2. One target row may be matched by **only one** source row, otherwise you get an error.
3. `MERGE` does **not** use a unique constraint, so unlike `ON CONFLICT` it is **not race-safe** by itself when two sessions insert the same new key at once. For simple "insert or update one row", `ON CONFLICT` is the better tool.

### Example
```sql
DROP TABLE IF EXISTS library CASCADE;
DROP TABLE IF EXISTS library_feed CASCADE;
CREATE TABLE library (isbn TEXT PRIMARY KEY, title TEXT, copies INT);
CREATE TABLE library_feed (isbn TEXT PRIMARY KEY, title TEXT, copies INT);

INSERT INTO library VALUES
 ('111', 'River Song',   3),
 ('222', 'Night Market', 2),
 ('333', 'Paper Kites',  5),
 ('444', 'Old Atlas',    1);
INSERT INTO library_feed VALUES
 ('111', 'River Song',   6),   -- exists, new count       -> update
 ('222', 'Night Market', 0),   -- exists, zero copies     -> delete
 ('555', 'Blue Hills',   4);   -- new                     -> insert
                               -- 333 and 444 are not in the feed

MERGE INTO library AS t
USING library_feed AS s
ON t.isbn = s.isbn
WHEN MATCHED AND s.copies = 0 THEN
    DELETE
WHEN MATCHED THEN
    UPDATE SET copies = s.copies
WHEN NOT MATCHED THEN
    INSERT (isbn, title, copies) VALUES (s.isbn, s.title, s.copies)
WHEN NOT MATCHED BY SOURCE AND t.copies < 2 THEN
    DELETE
RETURNING merge_action() AS action, t.isbn, t.title, t.copies;
--  action | isbn |    title     | copies
-- --------+------+--------------+--------
--  UPDATE | 111  | River Song   |      6
--  DELETE | 222  | Night Market |      2
--  DELETE | 444  | Old Atlas    |      1
--  INSERT | 555  | Blue Hills   |      4
-- (4 rows)

SELECT * FROM library ORDER BY isbn;
--  isbn |    title    | copies
-- ------+-------------+--------
--  111  | River Song  |      6
--  333  | Paper Kites |      5
--  555  | Blue Hills  |      4
-- (3 rows)
```

For a `DELETE` action, `RETURNING` shows the row **as it was before** it was removed (so `222` still shows 2 copies). `333` was only in the target but had 5 copies, so the `NOT MATCHED BY SOURCE AND t.copies < 2` rule did not fire and it stayed. `444` (1 copy) was removed.

| | `INSERT ... ON CONFLICT` | `MERGE` |
|---|---|---|
| Available | PG 9.5+ | PG 15+ (`RETURNING`, `BY SOURCE` in PG 17) |
| Needs a unique index | yes | no (any join condition) |
| Can delete | no | yes |
| Safe against concurrent inserts of same key | yes | no |
| Standard SQL | no (Postgres/SQLite) | yes |

### One line to remember
`MERGE` compares a source with a target and runs `UPDATE`/`DELETE`/`INSERT` per row; use it for multi-action syncs, use `ON CONFLICT` for simple upserts.

## ===== Mini project: inventory sync =====
A shop keeps its **inventory** in Postgres. Every night a supplier sends a **feed** (loaded into a staging table). We sync the inventory with the statements from this section and keep an **audit log** of every change.

```
 supplier_feed (staging)        inventory (main)            inventory_log
 +---------+------+-------+     +---------+------+-----+-------+--------+     +----+--------+--------+--------+
 | sku PK  | name | price |     | sku PK  | name | qty | price | active |     | id | sku    | action | detail |
 +---------+------+-------+     +---------+------+-----+-------+--------+     +----+--------+--------+--------+
          \___________ ON sku ____________/                      ^
                               every change writes a row -------/
```

All queries below are in **one block** so that each step sees the result of the one before.

```sql
DROP TABLE IF EXISTS inventory CASCADE;
DROP TABLE IF EXISTS supplier_feed CASCADE;
DROP TABLE IF EXISTS inventory_log CASCADE;
DROP TABLE IF EXISTS sales CASCADE;

CREATE TABLE inventory (
    sku    TEXT PRIMARY KEY,
    name   TEXT NOT NULL,
    qty    INT  NOT NULL DEFAULT 0 CHECK (qty >= 0),
    price  NUMERIC(8,2) NOT NULL,
    active BOOLEAN NOT NULL DEFAULT true
);
CREATE TABLE supplier_feed (
    sku   TEXT PRIMARY KEY,
    name  TEXT,
    price NUMERIC(8,2),
    delivered INT                     -- units delivered tonight
);
CREATE TABLE inventory_log (
    log_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku    TEXT,
    action TEXT,
    detail TEXT
);
CREATE TABLE sales (sku TEXT, units INT);

INSERT INTO inventory (sku, name, qty, price) VALUES
 ('A100', 'Blue Pen',      120,  10.00),
 ('A200', 'Notebook A5',    40,  55.00),
 ('A300', 'Stapler',         8, 140.00),
 ('A400', 'Glue Stick',      0,  25.00),
 ('A500', 'Highlighter',    30,  35.00);

INSERT INTO supplier_feed VALUES
 ('A100', 'Blue Pen',      11.00,  50),   -- price up, delivery
 ('A200', 'Notebook A5',   55.00,   0),   -- same price, nothing delivered
 ('A300', 'Stapler',      135.00,  12),   -- price down, delivery
 ('A600', 'Sticky Notes',  45.00,  60),   -- brand new product
 ('A700', 'Marker',        30.00,  25);   -- brand new product
                                          -- A400 and A500 are not in the feed

INSERT INTO sales VALUES ('A100', 20), ('A200', 5), ('A100', 10), ('A600', 4);

-- Q1. What will change? Compare feed with inventory before touching anything.
SELECT f.sku, f.name,
       CASE WHEN i.sku IS NULL THEN 'new'
            WHEN i.price <> f.price THEN 'price change'
            ELSE 'restock only' END AS change_type,
       i.price AS old_price, f.price AS new_price, f.delivered
FROM supplier_feed f
LEFT JOIN inventory i ON i.sku = f.sku
ORDER BY f.sku;
--  sku  |     name     | change_type  | old_price | new_price | delivered
-- ------+--------------+--------------+-----------+-----------+-----------
--  A100 | Blue Pen     | price change |     10.00 |     11.00 |        50
--  A200 | Notebook A5  | restock only |     55.00 |     55.00 |         0
--  A300 | Stapler      | price change |    140.00 |    135.00 |        12
--  A600 | Sticky Notes | new          |           |     45.00 |        60
--  A700 | Marker       | new          |           |     30.00 |        25
-- (5 rows)

-- Q2. Upsert the feed: new products are inserted, existing ones get the new
--     price and the delivered units ADDED to qty. Log every row in the same statement.
WITH up AS (
    INSERT INTO inventory (sku, name, qty, price)
    SELECT sku, name, delivered, price FROM supplier_feed
    ON CONFLICT (sku) DO UPDATE
        SET qty   = inventory.qty + EXCLUDED.qty,
            price = EXCLUDED.price
    RETURNING sku, qty, price, (xmax = 0) AS was_insert
)
INSERT INTO inventory_log (sku, action, detail)
SELECT sku,
       CASE WHEN was_insert THEN 'insert' ELSE 'update' END,
       'qty=' || qty || ' price=' || price
FROM up;
SELECT sku, name, qty, price FROM inventory ORDER BY sku;
--  sku  |     name     | qty | price
-- ------+--------------+-----+--------
--  A100 | Blue Pen     | 170 |  11.00
--  A200 | Notebook A5  |  40 |  55.00
--  A300 | Stapler      |  20 | 135.00
--  A400 | Glue Stick   |   0 |  25.00
--  A500 | Highlighter  |  30 |  35.00
--  A600 | Sticky Notes |  60 |  45.00
--  A700 | Marker       |  25 |  30.00
-- (7 rows)

-- Q3. Apply today's sales: subtract total units sold per sku (UPDATE ... FROM).
UPDATE inventory i
SET qty = i.qty - s.total
FROM (SELECT sku, SUM(units) AS total FROM sales GROUP BY sku) s
WHERE i.sku = s.sku
RETURNING i.sku, s.total AS sold, i.qty AS qty_left;
--  sku  | sold | qty_left
-- ------+------+----------
--  A100 |   30 |      140
--  A200 |    5 |       35
--  A600 |    4 |       56
-- (3 rows)

-- Q4. Products missing from the feed AND out of stock are discontinued:
--     mark them inactive and log it.
WITH off AS (
    UPDATE inventory i
    SET active = false
    WHERE NOT EXISTS (SELECT 1 FROM supplier_feed f WHERE f.sku = i.sku)
      AND i.qty = 0
    RETURNING i.sku
)
INSERT INTO inventory_log (sku, action, detail)
SELECT sku, 'deactivate', 'not in feed, qty=0' FROM off
RETURNING sku, action;
--  sku  |   action
-- ------+------------
--  A400 | deactivate
-- (1 row)

-- Q5. Delete inactive products and log them (DELETE ... RETURNING into the log).
WITH del AS (
    DELETE FROM inventory WHERE NOT active RETURNING sku, name
)
INSERT INTO inventory_log (sku, action, detail)
SELECT sku, 'delete', name FROM del;
SELECT count(*) AS products_left FROM inventory;
--  products_left
-- ---------------
--              6
-- (1 row)

-- Q6. The full audit log, in order.
SELECT log_id, sku, action, detail FROM inventory_log ORDER BY log_id;
--  log_id | sku  |   action   |       detail
-- --------+------+------------+---------------------
--       1 | A100 | update     | qty=170 price=11.00
--       2 | A200 | update     | qty=40 price=55.00
--       3 | A300 | update     | qty=20 price=135.00
--       4 | A600 | insert     | qty=60 price=45.00
--       5 | A700 | insert     | qty=25 price=30.00
--       6 | A400 | deactivate | not in feed, qty=0
--       7 | A400 | delete     | Glue Stick
-- (7 rows)

-- Q7. Low-stock report (qty under 25) with stock value.
SELECT sku, name, qty, price, qty * price AS stock_value
FROM inventory
WHERE qty < 25
ORDER BY qty;
--  sku  |  name   | qty | price  | stock_value
-- ------+---------+-----+--------+-------------
--  A300 | Stapler |  20 | 135.00 |     2700.00
-- (1 row)

-- Q8. Late correction from the supplier, done with MERGE (PG 17):
--     Notebook gets a new price, Marker is recalled (delete), Eraser is new.
MERGE INTO inventory AS t
USING (VALUES ('A200', 'Notebook A5', 52.00, NULL),
              ('A700', 'Marker',      30.00, 'recall'),
              ('A800', 'Eraser',       6.00, NULL)) AS s(sku, name, price, flag)
ON t.sku = s.sku
WHEN MATCHED AND s.flag = 'recall' THEN DELETE
WHEN MATCHED THEN UPDATE SET price = s.price
WHEN NOT MATCHED THEN INSERT (sku, name, qty, price) VALUES (s.sku, s.name, 0, s.price)
RETURNING merge_action() AS action, t.sku, t.price;
--  action | sku  | price
-- --------+------+-------
--  DELETE | A700 | 30.00
--  UPDATE | A200 | 52.00
--  INSERT | A800 |  6.00
-- (3 rows)

-- Q9. Final inventory and total stock value.
SELECT sku, name, qty, price FROM inventory ORDER BY sku;
--  sku  |     name     | qty | price
-- ------+--------------+-----+--------
--  A100 | Blue Pen     | 140 |  11.00
--  A200 | Notebook A5  |  35 |  52.00
--  A300 | Stapler      |  20 | 135.00
--  A500 | Highlighter  |  30 |  35.00
--  A600 | Sticky Notes |  56 |  45.00
--  A800 | Eraser       |   0 |   6.00
-- (6 rows)
SELECT sum(qty * price) AS total_stock_value, count(*) AS products FROM inventory;
--  total_stock_value | products
-- -------------------+----------
--            9630.00 |        6
-- (1 row)
```

What each step practised:

| Query | Statement used |
|---|---|
| Q1 | preview with `LEFT JOIN` + `CASE` (always look before you change) |
| Q2 | `INSERT ... SELECT ... ON CONFLICT DO UPDATE` with `EXCLUDED`, `RETURNING`, data-modifying CTE |
| Q3 | `UPDATE ... FROM` a grouped subquery |
| Q4 | `UPDATE ... WHERE NOT EXISTS` + `RETURNING` into the log |
| Q5 | `DELETE ... RETURNING` into the log |
| Q8 | `MERGE` with `DELETE`/`UPDATE`/`INSERT` and `merge_action()` |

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
