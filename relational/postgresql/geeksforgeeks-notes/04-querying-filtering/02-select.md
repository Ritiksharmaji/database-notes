# SELECT
> Part of **Querying and Filtering Data** (GeeksforGeeks PostgreSQL tutorial, section 4). Notes are in my own words.

**SELECT** reads data from one or more tables. You can ask for **some columns** or **all columns**, and the result is a new (temporary) table of rows.

Key points:
- Filter the rows with a **WHERE** clause.
- Combine it with **ORDER BY**, **GROUP BY**, **HAVING** and **LIMIT** to sort, group, filter groups and cut the result.

## Syntax
```sql
-- no-run
SELECT column_1, column_2, ...     -- the columns you want back
FROM   table_name;                 -- the table to read from

SELECT * FROM table_name;          -- * = every column
```

## Example table and the four basic forms
```sql
DROP TABLE IF EXISTS books CASCADE;
CREATE TABLE books (
  book_id   int PRIMARY KEY,
  title     text NOT NULL,
  author    text,
  category  text,
  price     numeric(8,2)
);
INSERT INTO books VALUES
  (1, 'SQL in Simple Words', 'Asha',  'Database',    450),
  (2, 'Learning Postgres',   'Ravi',  'Database',    720),
  (3, 'Java for Beginners',  'Neha',  'Programming', 650),
  (4, 'Python Basics',       'Karan', 'Programming', 380),
  (5, 'Intro to AI',         'Asha',  'AI',          890);

-- 1) every column, every row
SELECT * FROM books;
--  book_id |        title        | author |  category   | price
-- ---------+---------------------+--------+-------------+--------
--        1 | SQL in Simple Words | Asha   | Database    | 450.00
--        2 | Learning Postgres   | Ravi   | Database    | 720.00
--        3 | Java for Beginners  | Neha   | Programming | 650.00
--        4 | Python Basics       | Karan  | Programming | 380.00
--        5 | Intro to AI         | Asha   | AI          | 890.00

-- 2) only some columns (this is called "projection")
SELECT title, price FROM books;
--         title        | price
-- ---------------------+--------
--  SQL in Simple Words | 450.00
--  Learning Postgres   | 720.00
--  Java for Beginners  | 650.00
--  Python Basics       | 380.00
--  Intro to AI         | 890.00

-- 3) only some rows: WHERE with a comparison
SELECT title, price FROM books WHERE price > 600;
--        title        | price
-- --------------------+--------
--  Learning Postgres  | 720.00
--  Java for Beginners | 650.00
--  Intro to AI        | 890.00

-- 4) sorted: ORDER BY ... DESC (highest price first)
SELECT * FROM books ORDER BY price DESC;
--  book_id |        title        | author |  category   | price
-- ---------+---------------------+--------+-------------+--------
--        5 | Intro to AI         | Asha   | AI          | 890.00
--        2 | Learning Postgres   | Ravi   | Database    | 720.00
--        3 | Java for Beginners  | Neha   | Programming | 650.00
--        1 | SQL in Simple Words | Asha   | Database    | 450.00
--        4 | Python Basics       | Karan  | Programming | 380.00
```

**Tip:** `SELECT *` is fine for exploring in psql. In application code, list the columns you need: it is faster to send, and the code does not break when someone adds a column.

## Expressions, aliases and SELECT without FROM (my addition)
A SELECT list can hold **expressions**, not only column names. `AS` gives the output column a name (an **alias**). Postgres also lets you write `SELECT` with **no FROM** at all, which is handy as a calculator.

```sql
DROP TABLE IF EXISTS books CASCADE;
CREATE TABLE books (book_id int PRIMARY KEY, title text, author text, price numeric(8,2));
INSERT INTO books VALUES
  (1, 'SQL in Simple Words', 'Asha', 450),
  (2, 'Learning Postgres',   'Ravi', 720);

SELECT title || ' by ' || author AS label,      -- || joins strings
       price,
       round(price * 0.9, 2)     AS sale_price  -- 10% off
FROM books;
--             label            | price  | sale_price
-- -----------------------------+--------+------------
--  SQL in Simple Words by Asha | 450.00 |     405.00
--  Learning Postgres by Ravi   | 720.00 |     648.00

SELECT 7 * 6 AS answer, upper('postgres') AS shout, '42'::int + 1 AS casted;
--  answer |  shout   | casted
-- --------+----------+--------
--      42 | POSTGRES |     43
```
`'42'::int` is the Postgres **cast** shortcut (`::type`). The standard form is `CAST('42' AS int)`.

## DISTINCT and DISTINCT ON (my addition)
- **`SELECT DISTINCT col`** removes duplicate rows from the result.
- **`SELECT DISTINCT ON (col) ...`** is **Postgres-only**. It keeps the **first row of each group** of equal `col` values. "First" is decided by `ORDER BY`, so the `ORDER BY` must **start with the same column(s)** as `DISTINCT ON`.

It is the shortest way to answer "the cheapest / latest / top row **per group**".

```sql
DROP TABLE IF EXISTS books CASCADE;
CREATE TABLE books (book_id int PRIMARY KEY, title text, category text, price numeric(8,2));
INSERT INTO books VALUES
  (1, 'SQL in Simple Words', 'Database',    450),
  (2, 'Learning Postgres',   'Database',    720),
  (3, 'Java for Beginners',  'Programming', 650),
  (4, 'Python Basics',       'Programming', 380),
  (5, 'Intro to AI',         'AI',          890);

-- plain DISTINCT: each category once
SELECT DISTINCT category FROM books ORDER BY category;
--   category
-- -------------
--  AI
--  Database
--  Programming

-- DISTINCT ON: the cheapest book in each category
SELECT DISTINCT ON (category) category, title, price
FROM books
ORDER BY category, price;          -- category first (required), then "which row wins"
--   category   |        title        | price
-- -------------+---------------------+--------
--  AI          | Intro to AI         | 890.00
--  Database    | SQL in Simple Words | 450.00
--  Programming | Python Basics       | 380.00
```

How DISTINCT ON picks the rows:
```
sorted by (category, price)              DISTINCT ON (category) keeps
AI          Intro to AI          890  -> first AI row          (kept)
Database    SQL in Simple Words  450  -> first Database row    (kept)
Database    Learning Postgres    720     same category         (dropped)
Programming Python Basics        380  -> first Programming row (kept)
Programming Java for Beginners   650     same category         (dropped)
```

In short: `SELECT` picks columns, `WHERE` picks rows, `ORDER BY` sorts, and `DISTINCT ON` keeps one row per group.

---
← [How Postgres runs a SELECT (my addition)](01-how-postgres-runs-a-select.md) | [Section overview](README.md) · [Quick view](notes.md) | [WHERE Clause](03-where-clause.md) →
