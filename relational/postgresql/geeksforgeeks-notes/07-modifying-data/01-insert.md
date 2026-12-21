# INSERT
> Part of **Modifying Data** (GeeksforGeeks PostgreSQL tutorial, section 7). Notes are in my own words.

The **`INSERT`** statement adds **new rows** to a table.

Key points:
- You can give a value for **every column**, or only for **some columns**.
- One `INSERT` can add **one row** or **many rows** at once.
- Columns you leave out get their **default value** (or `NULL` if there is no default). (my addition — the page leaves out columns but does not say what they get)

## Syntax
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

## Working: the sample table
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

## Default values (my addition)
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

## INSERT ... SELECT (my addition)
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

## RETURNING — see what was inserted (my addition)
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

## Troubleshooting INSERT errors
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

## One line to remember
`INSERT INTO t (cols) VALUES (...), (...)` adds rows; missing columns get their default; add `RETURNING` to get generated ids back.

See also: [SQL notes — INSERT INTO](../../../sql/geeksforgeeks-notes/05-sql-queries/notes.md)

---
[Section overview](README.md) · [Quick view](notes.md) | [UPDATE](02-update.md) →
