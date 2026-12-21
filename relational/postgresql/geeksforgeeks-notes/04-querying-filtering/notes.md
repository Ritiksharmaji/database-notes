# Querying and Filtering Data
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 4. Notes are in my own words.

This section is about **reading data**: `SELECT` and the clauses that shape its result (`WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`, `LIMIT`) and the filter operators (`IN`, `IS NULL`, `LIKE`, `NOT LIKE`, `BETWEEN`).

All runnable examples are for **PostgreSQL 17**. Every ```sql block drops and creates its own tables, so you can paste any block alone into `psql`. Output is shown in comments under each query.

## ===== How Postgres runs a SELECT (my addition) =====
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

### Handy psql meta-commands for this section (my addition)
```
\d books              -- show the columns, types and indexes of a table
\x                    -- toggle "expanded" display (one column per line), good for wide rows
\pset null '(null)'   -- print NULL as (null) instead of an empty cell
\timing               -- show how long each query took
\e                    -- open the last query in your editor
```
In these notes NULLs are printed as `(null)` (I ran psql with `\pset null '(null)'`).

## ===== SELECT =====
**SELECT** reads data from one or more tables. You can ask for **some columns** or **all columns**, and the result is a new (temporary) table of rows.

Key points:
- Filter the rows with a **WHERE** clause.
- Combine it with **ORDER BY**, **GROUP BY**, **HAVING** and **LIMIT** to sort, group, filter groups and cut the result.

### Syntax
```sql
-- no-run
SELECT column_1, column_2, ...     -- the columns you want back
FROM   table_name;                 -- the table to read from

SELECT * FROM table_name;          -- * = every column
```

### Example table and the four basic forms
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

### Expressions, aliases and SELECT without FROM (my addition)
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

### DISTINCT and DISTINCT ON (my addition)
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

## ===== WHERE Clause =====
**WHERE** filters rows. Only rows for which the condition is **TRUE** are kept. Rows where it is FALSE **or NULL (unknown)** are dropped.

Key points:
- Works with **SELECT**, **UPDATE** and **DELETE**.
- Supports **comparison** operators (`=`, `>`, ...), **logical** operators (`AND`, `OR`, `NOT`) and **special** operators (`IN`, `BETWEEN`, `LIKE`, `IS NULL`).
- Several conditions can be joined with `AND`, `OR`, `NOT`.

### Syntax
```sql
-- no-run
SELECT column_1, column_2, ...
FROM   table_name
WHERE  condition;          -- only rows where condition is TRUE are returned
```
- `column_1, column_2, ...` - columns to return.
- `table_name` - the table to read.
- `condition` - the test each row must pass.

### Operators you can use in WHERE
| Kind | Operators | Example |
|---|---|---|
| Comparison | `=`, `<>` (or `!=`), `<`, `>`, `<=`, `>=` | `rating >= 8` |
| Logical | `AND`, `OR`, `NOT` | `genre = 'Drama' AND rating > 8` |
| Range | `BETWEEN a AND b` | `release_year BETWEEN 2015 AND 2020` |
| List | `IN (...)`, `NOT IN (...)` | `genre IN ('Drama', 'Comedy')` |
| Pattern | `LIKE`, `NOT LIKE`, `ILIKE` (Postgres) | `title LIKE 'S%'` |
| NULL test | `IS NULL`, `IS NOT NULL` | `rating IS NULL` |
| Regex (my addition) | `~`, `~*`, `!~`, `!~*` | `title ~ '^[A-M]'` |

### Examples
```sql
DROP TABLE IF EXISTS movies CASCADE;
CREATE TABLE movies (
  movie_id      int PRIMARY KEY,
  title         text,
  genre         text,
  rating        numeric(3,1),
  release_year  int
);
INSERT INTO movies VALUES
  (1, 'Orbit Run',       'Sci-Fi', 8.8, 2019),
  (2, 'Monsoon Letters', 'Drama',  8.2, 2021),
  (3, 'Star Garden',     'Sci-Fi', 8.6, 2017),
  (4, 'Laugh Track',     'Comedy', 7.4, 2022),
  (5, 'Deep Signal',     'Sci-Fi', 9.1, 2023),
  (6, 'Old Bridge',      'Drama',  8.9, 2015);

-- Example 1: comparison operator
SELECT title, rating FROM movies WHERE rating > 8.5;
--     title    | rating
-- -------------+--------
--  Orbit Run   |    8.8
--  Star Garden |    8.6
--  Deep Signal |    9.1
--  Old Bridge  |    8.9

-- Example 2: text condition (text values go in single quotes)
SELECT * FROM movies WHERE genre = 'Sci-Fi';
--  movie_id |    title    | genre  | rating | release_year
-- ----------+-------------+--------+--------+--------------
--         1 | Orbit Run   | Sci-Fi |    8.8 |         2019
--         3 | Star Garden | Sci-Fi |    8.6 |         2017
--         5 | Deep Signal | Sci-Fi |    9.1 |         2023

-- Example 3: several conditions joined with AND
SELECT title, rating FROM movies WHERE genre = 'Sci-Fi' AND rating > 8.7;
--     title    | rating
-- -------------+--------
--  Orbit Run   |    8.8
--  Deep Signal |    9.1
```

Note: text comparison with `=` is **case-sensitive**: `genre = 'sci-fi'` finds nothing here.

### WHERE with UPDATE and DELETE
```sql
DROP TABLE IF EXISTS movies CASCADE;
CREATE TABLE movies (movie_id int PRIMARY KEY, title text, genre text, rating numeric(3,1), release_year int);
INSERT INTO movies VALUES
  (1, 'Orbit Run',   'Sci-Fi', 8.8, 2019),
  (3, 'Star Garden', 'Sci-Fi', 8.6, 2017),
  (6, 'Old Bridge',  'Drama',  8.9, 2015);

-- Example 4: change the rating of one movie only
UPDATE movies
SET    rating = 9.0
WHERE  title = 'Star Garden'
RETURNING title, rating;           -- RETURNING (Postgres) shows the changed rows
--     title    | rating
-- -------------+--------
--  Star Garden |    9.0

-- WHERE with DELETE: remove movies released before 2016
DELETE FROM movies WHERE release_year < 2016 RETURNING title;
--    title
-- ------------
--  Old Bridge

SELECT movie_id, title, rating FROM movies ORDER BY movie_id;
--  movie_id |    title    | rating
-- ----------+-------------+--------
--         1 | Orbit Run   |    8.8
--         3 | Star Garden |    9.0
```
What happened in Example 4:
1. `UPDATE movies` - we are changing existing rows of `movies`.
2. `WHERE title = 'Star Garden'` - only the row with that title is changed.
3. **Without the WHERE**, every movie would get rating 9.0.

**Safety habit (my addition):** run a risky UPDATE/DELETE inside a transaction, check, then `COMMIT` or `ROLLBACK`.
```sql
DROP TABLE IF EXISTS movies CASCADE;
CREATE TABLE movies (movie_id int PRIMARY KEY, title text, rating numeric(3,1));
INSERT INTO movies VALUES (1, 'Orbit Run', 8.8), (2, 'Old Bridge', 8.9);

BEGIN;
UPDATE movies SET rating = 5.0;            -- oops, forgot the WHERE
SELECT count(*) AS rows_with_5 FROM movies WHERE rating = 5.0;
--  rows_with_5
-- -------------
--            2
ROLLBACK;                                  -- undo everything since BEGIN

SELECT title, rating FROM movies ORDER BY movie_id;
--    title    | rating
-- ------------+--------
--  Orbit Run  |    8.8
--  Old Bridge |    8.9
```

### AND / OR precedence (my addition)
`AND` is evaluated **before** `OR` (like `*` before `+`). Use **parentheses** when you mix them.

```sql
DROP TABLE IF EXISTS movies CASCADE;
CREATE TABLE movies (movie_id int PRIMARY KEY, title text, genre text, rating numeric(3,1));
INSERT INTO movies VALUES
  (1, 'Monsoon Letters', 'Drama',  8.2),
  (2, 'Laugh Track',     'Comedy', 7.4),
  (3, 'Old Bridge',      'Drama',  8.9);

-- read as: genre = 'Drama' OR (genre = 'Comedy' AND rating > 8.5)
SELECT title FROM movies
WHERE genre = 'Drama' OR genre = 'Comedy' AND rating > 8.5;
--       title
-- -----------------
--  Monsoon Letters
--  Old Bridge

-- what we probably meant: (Drama or Comedy) AND rating > 8.5
SELECT title FROM movies
WHERE (genre = 'Drama' OR genre = 'Comedy') AND rating > 8.5;
--    title
-- ------------
--  Old Bridge
```

In short: WHERE keeps only rows whose condition is TRUE; add parentheses whenever you mix AND with OR.

## ===== ORDER BY Clause =====
**ORDER BY** sorts the result by one or more columns or expressions. The default direction is **ascending** (`ASC`, small to big, A to Z, old to new). Use `DESC` for the reverse.

Key points:
- Sorts **numbers**, **text** and **dates**.
- Works together with **WHERE**, **LIMIT** and **OFFSET**.
- **Without ORDER BY, the row order is not guaranteed** (my addition). It can change after updates or with a different plan.

### Syntax
```sql
-- no-run
SELECT column_1, column_2, ...
FROM   table_name
ORDER BY sort_col_1 [ASC | DESC], sort_col_2 [ASC | DESC], ...;
```
- `column_1, column_2, ...` - columns to return.
- `table_name` - the table.
- `ORDER BY` - the columns that decide the order (the first one wins, the next ones break ties).
- `ASC` - optional, ascending, the default.
- `DESC` - optional, descending.

### Examples
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (
  student_id  int PRIMARY KEY,
  first_name  text,
  last_name   text,
  course      text,
  age         int
);
INSERT INTO student VALUES
  (101, 'Asha',  'Verma', 'CS',        21),
  (102, 'Ravi',  'Kumar', 'Maths',     20),
  (103, 'Neha',  'Singh', 'Physics',   23),
  (104, 'Karan', 'Mehta', 'CS',        21),
  (105, 'Diya',  'Shah',  'Chemistry', 22);

-- Example 1: youngest first (ASC is the default)
SELECT first_name, age FROM student ORDER BY age;
--  first_name | age
-- ------------+-----
--  Ravi       |  20
--  Asha       |  21
--  Karan      |  21
--  Diya       |  22
--  Neha       |  23

-- Example 2: oldest first
SELECT first_name, age FROM student ORDER BY age DESC;
--  first_name | age
-- ------------+-----
--  Neha       |  23
--  Diya       |  22
--  Asha       |  21
--  Karan      |  21
--  Ravi       |  20

-- Example 3: two columns - age, then first_name breaks the tie between Asha and Karan
SELECT first_name, age FROM student ORDER BY age ASC, first_name ASC;
--  first_name | age
-- ------------+-----
--  Ravi       |  20
--  Asha       |  21
--  Karan      |  21
--  Diya       |  22
--  Neha       |  23

-- Example 4: filter first (WHERE), then sort
SELECT first_name, age FROM student WHERE age > 20 ORDER BY age;
--  first_name | age
-- ------------+-----
--  Asha       |  21
--  Karan      |  21
--  Diya       |  22
--  Neha       |  23

-- Example 5: sort, then keep only the top 2 (the two oldest)
SELECT first_name, age FROM student ORDER BY age DESC LIMIT 2;
--  first_name | age
-- ------------+-----
--  Neha       |  23
--  Diya       |  22
```
In Examples 1, 2 and 4, Asha and Karan have the **same age**, so their order between each other is **not promised**. Example 3 adds a second sort column to make the order fixed. Always add a tie-breaker (often the primary key) when the order matters.

### NULLS FIRST / NULLS LAST (my addition)
Postgres treats NULL as **bigger than every value** when sorting:
- `ASC` puts NULLs **last** by default.
- `DESC` puts NULLs **first** by default.

You can change this with `NULLS FIRST` or `NULLS LAST`.

```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (student_id int PRIMARY KEY, first_name text, age int);
INSERT INTO student VALUES (1, 'Asha', 21), (2, 'Ravi', NULL), (3, 'Neha', 23), (4, 'Karan', 19);

SELECT first_name, age FROM student ORDER BY age DESC;               -- NULL comes first
--  first_name |  age
-- ------------+--------
--  Ravi       | (null)
--  Neha       |     23
--  Asha       |     21
--  Karan      |     19

SELECT first_name, age FROM student ORDER BY age DESC NULLS LAST;    -- push NULL to the end
--  first_name |  age
-- ------------+--------
--  Neha       |     23
--  Asha       |     21
--  Karan      |     19
--  Ravi       | (null)

SELECT first_name, age FROM student ORDER BY age NULLS FIRST;        -- ASC, NULL on top
--  first_name |  age
-- ------------+--------
--  Ravi       | (null)
--  Karan      |     19
--  Asha       |     21
--  Neha       |     23
```

### Sorting by an expression, an alias or a position (my addition)
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (student_id int PRIMARY KEY, first_name text, age int);
INSERT INTO student VALUES (1, 'Asha', 21), (2, 'Ravi', 20), (3, 'Meenakshi', 23), (4, 'Om', 19);

-- by an expression
SELECT first_name FROM student ORDER BY length(first_name), first_name;
--  first_name
-- ------------
--  Om
--  Asha
--  Ravi
--  Meenakshi

-- by a SELECT alias (allowed: ORDER BY runs after SELECT)
SELECT first_name, age + 1 AS age_next_year FROM student ORDER BY age_next_year DESC;
--  first_name | age_next_year
-- ------------+---------------
--  Meenakshi  |            24
--  Asha       |            22
--  Ravi       |            21
--  Om         |            20

-- by column position (2 = second column in the SELECT list); quick, but fragile
SELECT first_name, age FROM student ORDER BY 2;
--  first_name | age
-- ------------+-----
--  Om         |  19
--  Ravi       |  20
--  Asha       |  21
--  Meenakshi  |  23
```

One line to remember: ORDER BY is the only way to get a guaranteed order; add a tie-breaker column and decide where NULLs go.

## ===== GROUP BY Clause =====
**GROUP BY** puts rows that have the **same value(s)** in the chosen column(s) into one **group**. Then an **aggregate function** gives **one summary value per group**.

Key points:
- Each group becomes **one row** in the result.
- Used with aggregate functions: `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`.

### Syntax
```sql
-- no-run
SELECT column_1, aggregate_function(column_2)
FROM   table_name
GROUP BY column_1;
```
- `GROUP BY column_1` - rows with the same `column_1` value are merged into one group.
- `aggregate_function()` - a calculation (count, sum, average, min, max) done once **per group**.

How the rows are grouped:
```
sales rows                         GROUP BY region            SUM(amount)
North  Asha   1200  ┐
North  Karan  1100  ├──────────>   North  [1200,1100,250]  -> 2550
North  Asha    250  ┘
South  Ravi    300  ┐
South  Ravi    500  ├──────────>   South  [300,500,800]    -> 1600
South  Diya    800  ┘
East   Neha    700  ┐
East   Neha    600  ┘──────────>   East   [700,600]        -> 1300
```

### Examples
```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (
  sale_id       int PRIMARY KEY,
  region        text,
  sales_person  text,
  amount        int
);
INSERT INTO sales VALUES
  (1, 'North', 'Asha',  1200),
  (2, 'South', 'Ravi',   300),
  (3, 'North', 'Karan', 1100),
  (4, 'East',  'Neha',   700),
  (5, 'South', 'Ravi',   500),
  (6, 'North', 'Asha',   250),
  (7, 'East',  'Neha',   600),
  (8, 'South', 'Diya',   800);

-- Example 1: GROUP BY with no aggregate = one row per distinct value (like DISTINCT)
SELECT region FROM sales GROUP BY region ORDER BY region;
--  region
-- --------
--  East
--  North
--  South

-- Example 2: total sales per region, biggest first
SELECT region, SUM(amount) AS total_sales
FROM sales
GROUP BY region
ORDER BY total_sales DESC;
--  region | total_sales
-- --------+-------------
--  North  |        2550
--  South  |        1600
--  East   |        1300

-- Example 3: number of sales per person
SELECT sales_person, COUNT(*) AS sale_count
FROM sales
GROUP BY sales_person
ORDER BY sales_person;
--  sales_person | sale_count
-- --------------+------------
--  Asha         |          2
--  Diya         |          1
--  Karan        |          1
--  Neha         |          2
--  Ravi         |          2

-- Example 4: group by two columns = one group per (region, person) pair
SELECT region, sales_person, SUM(amount) AS total_sales
FROM sales
GROUP BY region, sales_person
ORDER BY region, sales_person;
--  region | sales_person | total_sales
-- --------+--------------+-------------
--  East   | Neha         |        1300
--  North  | Asha         |        1450
--  North  | Karan        |        1100
--  South  | Diya         |         800
--  South  | Ravi         |         800
```

### All five aggregates in one query
```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (sale_id int PRIMARY KEY, region text, sales_person text, amount int);
INSERT INTO sales VALUES
  (1, 'North', 'Asha', 1200), (2, 'South', 'Ravi', 300), (3, 'North', 'Karan', 1100),
  (4, 'East',  'Neha',  700), (5, 'South', 'Ravi', 500), (6, 'North', 'Asha',   250),
  (7, 'East',  'Neha',  600), (8, 'South', 'Diya', 800);

SELECT region,
       COUNT(*)              AS n,
       SUM(amount)           AS total,
       ROUND(AVG(amount), 2) AS average,
       MIN(amount)           AS smallest,
       MAX(amount)           AS biggest
FROM sales
GROUP BY region
ORDER BY region;
--  region | n | total | average | smallest | biggest
-- --------+---+-------+---------+----------+---------
--  East   | 2 |  1300 |  650.00 |      600 |     700
--  North  | 3 |  2550 |  850.00 |      250 |    1200
--  South  | 3 |  1600 |  533.33 |      300 |     800
```

### The GROUP BY rule (my addition)
Every column in SELECT must either be **in the GROUP BY** or be **inside an aggregate**. Otherwise Postgres does not know which of the many values in the group to show.

```sql
-- no-run
SELECT region, sales_person, SUM(amount) FROM sales GROUP BY region;
-- ERROR:  column "sales.sales_person" must appear in the GROUP BY clause or be used in an aggregate function
```
(Exception: if you group by a table's **primary key**, Postgres allows the other columns of that table, because they are fixed by the key.)

### FILTER: conditional aggregates (my addition)
Postgres lets you put a small `WHERE` on each aggregate with `FILTER (WHERE ...)`. One pass over the table, many different counts.

```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (sale_id int PRIMARY KEY, region text, sales_person text, amount int);
INSERT INTO sales VALUES
  (1, 'North', 'Asha', 1200), (2, 'South', 'Ravi', 300), (3, 'North', 'Karan', 1100),
  (4, 'East',  'Neha',  700), (5, 'South', 'Ravi', 500), (6, 'North', 'Asha',   250),
  (7, 'East',  'Neha',  600), (8, 'South', 'Diya', 800);

SELECT region,
       COUNT(*)                                   AS all_sales,
       COUNT(*)    FILTER (WHERE amount >= 700)   AS big_sales,
       SUM(amount) FILTER (WHERE amount < 700)    AS small_total
FROM sales
GROUP BY region
ORDER BY region;
--  region | all_sales | big_sales | small_total
-- --------+-----------+-----------+-------------
--  East   |         2 |         1 |         600
--  North  |         3 |         2 |         250
--  South  |         3 |         1 |         800
```

In short: GROUP BY turns many rows into one row per group, and aggregates summarise each group.

## ===== HAVING Clause =====
**HAVING** filters **groups** after `GROUP BY` has made them. Its condition usually uses an **aggregate** (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`).

Key points:
- Filters grouped records using aggregate conditions.
- Works with `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`.

### Syntax
```sql
-- no-run
SELECT column_1, aggregate_function(column_2)
FROM   table_name
GROUP BY column_1
HAVING condition_on_aggregate;
```
- `column_1` - the column used to group.
- `aggregate_function()` - COUNT, SUM, AVG, MIN or MAX.
- `table_name` - the table.
- `GROUP BY` - joins rows with equal values into groups.
- `HAVING` - keeps only the groups that pass the condition.

### WHERE vs HAVING
| | WHERE | HAVING |
|---|---|---|
| Filters | single **rows** | whole **groups** |
| Runs | **before** GROUP BY | **after** GROUP BY |
| Can use aggregates? | No | Yes |
| Works without GROUP BY? | Yes | Yes, but then the whole table is one group |

```
rows --WHERE--> fewer rows --GROUP BY--> groups --HAVING--> fewer groups
```

### Examples
```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (sale_id int PRIMARY KEY, region text, sales_person text, amount int);
INSERT INTO sales VALUES
  (1, 'North', 'Asha', 1200), (2, 'South', 'Ravi', 300), (3, 'North', 'Karan', 1100),
  (4, 'East',  'Neha',  700), (5, 'South', 'Ravi', 500), (6, 'North', 'Asha',   250),
  (7, 'East',  'Neha',  600), (8, 'South', 'Diya', 800);

-- Example 1: HAVING with COUNT - people with more than one sale
SELECT sales_person, COUNT(*) AS sale_count
FROM sales
GROUP BY sales_person
HAVING COUNT(*) > 1
ORDER BY sales_person;
--  sales_person | sale_count
-- --------------+------------
--  Asha         |          2
--  Neha         |          2
--  Ravi         |          2

-- Example 2: HAVING with SUM - total above 1000
SELECT sales_person, SUM(amount) AS total
FROM sales
GROUP BY sales_person
HAVING SUM(amount) > 1000
ORDER BY sales_person;
--  sales_person | total
-- --------------+-------
--  Asha         |  1450
--  Karan        |  1100
--  Neha         |  1300

-- Example 3: HAVING with AVG - average sale above 500
SELECT sales_person, ROUND(AVG(amount), 2) AS avg_sale
FROM sales
GROUP BY sales_person
HAVING AVG(amount) > 500
ORDER BY sales_person;
--  sales_person | avg_sale
-- --------------+----------
--  Asha         |   725.00
--  Diya         |   800.00
--  Karan        |  1100.00
--  Neha         |   650.00

-- Example 4: WHERE + HAVING - ignore small sales (<= 300) first, then keep totals above 800
SELECT sales_person, SUM(amount) AS total
FROM sales
WHERE amount > 300               -- row filter: drops Ravi's 300 and Asha's 250
GROUP BY sales_person
HAVING SUM(amount) > 800         -- group filter
ORDER BY sales_person;
--  sales_person | total
-- --------------+-------
--  Asha         |  1200
--  Karan        |  1100
--  Neha         |  1300

-- Example 5: two conditions in HAVING - at least 2 sales AND total above 1000
SELECT sales_person, COUNT(*) AS sale_count, SUM(amount) AS total
FROM sales
GROUP BY sales_person
HAVING COUNT(*) >= 2 AND SUM(amount) > 1000
ORDER BY sales_person;
--  sales_person | sale_count | total
-- --------------+------------+-------
--  Asha         |          2 |  1450
--  Neha         |          2 |  1300
```
Example 3 vs Example 2: Diya (one sale of 800) passes "average > 500" but not "total > 1000". The aggregate you choose changes the answer.

### Postgres note: no alias in HAVING (my addition)
MySQL lets you write `HAVING total > 1000` using the SELECT alias. Postgres does not, because HAVING runs before SELECT. Repeat the expression instead.
```sql
-- no-run
SELECT sales_person, SUM(amount) AS total FROM sales GROUP BY sales_person HAVING total > 1000;
-- ERROR:  column "total" does not exist
```

One line to remember: WHERE filters rows before grouping, HAVING filters groups after grouping.

## ===== LIMIT Clause =====
**LIMIT n** returns **at most n rows**. It keeps big results small and fast to send.

Key points:
1. Often used with **ORDER BY** to get the **top** or **bottom** rows.
2. Makes queries lighter because fewer rows are returned.
3. With **OFFSET** it gives **pagination** (page 1, page 2, ...).

### Syntax
```sql
-- no-run
SELECT column_1, column_2, ...
FROM   table_name
[ORDER BY ...]
LIMIT  row_count          -- maximum number of rows to return
[OFFSET skip_count];      -- rows to skip first
```

### Examples
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (
  student_id  int PRIMARY KEY,
  first_name  text,
  last_name   text,
  course      text,
  age         int
);
INSERT INTO student VALUES
  (101, 'Asha',  'Verma', 'CS',        20),
  (102, 'Ravi',  'Kumar', 'Maths',     22),
  (103, 'Neha',  'Singh', 'Physics',   21),
  (104, 'Karan', 'Mehta', 'Chemistry', 23),
  (105, 'Diya',  'Shah',  'Biology',   22),
  (106, 'Arjun', 'Nair',  'CS',        19);

-- Example 1: just the first three rows (no ORDER BY = no promise which three)
SELECT student_id, first_name FROM student LIMIT 3;
--  student_id | first_name
-- ------------+------------
--         101 | Asha
--         102 | Ravi
--         103 | Neha

-- Example 2: the two oldest students (student_id breaks the tie between Ravi and Diya)
SELECT first_name, age FROM student ORDER BY age DESC, student_id LIMIT 2;
--  first_name | age
-- ------------+-----
--  Karan      |  23
--  Ravi       |  22

-- Example 3: filter, then limit
SELECT first_name, age FROM student WHERE age > 20 ORDER BY student_id LIMIT 2;
--  first_name | age
-- ------------+-----
--  Ravi       |  22
--  Neha       |  21

-- Example 4: OFFSET - skip 2 rows, then take 2 (this is "page 2" with 2 rows per page)
SELECT student_id, first_name FROM student ORDER BY student_id LIMIT 2 OFFSET 2;
--  student_id | first_name
-- ------------+------------
--         103 | Neha
--         104 | Karan

-- Example 5: the youngest student
SELECT first_name, age FROM student ORDER BY age LIMIT 1;
--  first_name | age
-- ------------+-----
--  Arjun      |  19
```

### Pagination formula (my addition)
```
page size = s, page number = p (starting at 1)
LIMIT s OFFSET (p - 1) * s

p=1 -> rows 1..s        p=2 -> rows s+1..2s        p=3 -> rows 2s+1..3s
```
Postgres still **reads and throws away** the skipped rows, so `OFFSET 100000` is slow. For deep pages, use **keyset pagination**: remember the last id you showed and ask `WHERE student_id > last_id ORDER BY student_id LIMIT s`.

### FETCH FIRST ... ROWS ONLY and WITH TIES (my addition)
`LIMIT` is not in the SQL standard. The standard form is `FETCH FIRST n ROWS ONLY`, and Postgres supports both. The standard form has one extra power: **`WITH TIES`** also returns every row that **ties** with the last row (it needs an `ORDER BY`).

```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (student_id int PRIMARY KEY, first_name text, age int);
INSERT INTO student VALUES
  (101, 'Asha', 20), (102, 'Ravi', 22), (103, 'Neha', 21),
  (104, 'Karan', 23), (105, 'Diya', 22), (106, 'Arjun', 19);

-- same as LIMIT 2
SELECT first_name, age FROM student ORDER BY age DESC, student_id
FETCH FIRST 2 ROWS ONLY;
--  first_name | age
-- ------------+-----
--  Karan      |  23
--  Ravi       |  22

-- WITH TIES: Diya has the same age as Ravi (the 2nd row), so she comes too
SELECT first_name, age FROM student ORDER BY age DESC
FETCH FIRST 2 ROWS WITH TIES;
--  first_name | age
-- ------------+-----
--  Karan      |  23
--  Ravi       |  22
--  Diya       |  22

-- OFFSET in the standard style
SELECT student_id, first_name FROM student ORDER BY student_id
OFFSET 4 ROWS FETCH NEXT 2 ROWS ONLY;
--  student_id | first_name
-- ------------+------------
--         105 | Diya
--         106 | Arjun
```

| Want | MySQL / Postgres | SQL Server | Standard / Postgres / Oracle 12c+ |
|---|---|---|---|
| First 5 rows | `LIMIT 5` | `TOP 5` | `FETCH FIRST 5 ROWS ONLY` |
| Skip 10, take 5 | `LIMIT 5 OFFSET 10` | `OFFSET 10 ROWS FETCH NEXT 5 ROWS ONLY` | `OFFSET 10 ROWS FETCH NEXT 5 ROWS ONLY` |
| Keep ties | - | `TOP 5 WITH TIES` | `FETCH FIRST 5 ROWS WITH TIES` |

Small extras: `LIMIT ALL` and `LIMIT NULL` mean "no limit".

One line to remember: LIMIT without ORDER BY gives "some" rows; with ORDER BY it gives the top rows; WITH TIES keeps the ties.

## ===== IN Operator =====
**IN** checks whether a value is **equal to any value in a list**. It is a short way to write many `=` tests joined by `OR`.

Key points:
- Works in **SELECT**, **UPDATE** and **DELETE** (anywhere a WHERE goes).
- The list can be fixed values **or a subquery**.

### Syntax
```sql
-- no-run
SELECT column_1, column_2, ...
FROM   table_name
WHERE  column_name IN (value_1, value_2, value_3, ...);
```
- `column_name` - the column being tested.
- `value_1, value_2, ...` - the allowed values.

### Examples
```sql
DROP TABLE IF EXISTS books CASCADE;
CREATE TABLE books (book_id int PRIMARY KEY, book_title text, category text);
INSERT INTO books VALUES
  (101, 'SQL in Simple Words', 'Database'),
  (102, 'Clean Java',          'Programming'),
  (103, 'Neural Nets Today',   'AI'),
  (104, 'Go by Example',       'Programming'),
  (105, 'Data Viz Basics',     'Analytics'),
  (106, 'Prompt Craft',        'AI');

-- Example 1: IN with numbers
SELECT book_id, book_title FROM books WHERE book_id IN (101, 103, 105);
--  book_id |     book_title
-- ---------+---------------------
--      101 | SQL in Simple Words
--      103 | Neural Nets Today
--      105 | Data Viz Basics

-- the same thing with OR - longer and harder to read
SELECT book_id, book_title FROM books WHERE book_id = 101 OR book_id = 103 OR book_id = 105;
--  book_id |     book_title
-- ---------+---------------------
--      101 | SQL in Simple Words
--      103 | Neural Nets Today
--      105 | Data Viz Basics

-- Example 2: IN with text values
SELECT book_title, category FROM books WHERE category IN ('Programming', 'AI');
--     book_title     |  category
-- -------------------+-------------
--  Clean Java        | Programming
--  Neural Nets Today | AI
--  Go by Example     | Programming
--  Prompt Craft      | AI

-- Example 3: NOT IN - everything except those categories
SELECT book_id, book_title, category FROM books WHERE category NOT IN ('Programming', 'AI');
--  book_id |     book_title      | category
-- ---------+---------------------+-----------
--      101 | SQL in Simple Words | Database
--      105 | Data Viz Basics     | Analytics
```

### IN with a subquery, and with UPDATE / DELETE
```sql
DROP TABLE IF EXISTS orders CASCADE;
DROP TABLE IF EXISTS books CASCADE;
CREATE TABLE books  (book_id int PRIMARY KEY, book_title text, category text, price int);
CREATE TABLE orders (order_id int PRIMARY KEY, book_id int, customer text);
INSERT INTO books VALUES
  (101, 'SQL in Simple Words', 'Database',    400),
  (102, 'Clean Java',          'Programming', 550),
  (103, 'Neural Nets Today',   'AI',          700),
  (105, 'Data Viz Basics',     'Analytics',   300);
INSERT INTO orders VALUES (1, 101, 'Asha'), (2, 103, 'Ravi'), (3, 101, 'Neha');

-- books that were ordered at least once (the list comes from a subquery)
SELECT book_title FROM books WHERE book_id IN (SELECT book_id FROM orders) ORDER BY book_id;
--      book_title
-- ---------------------
--  SQL in Simple Words
--  Neural Nets Today

-- UPDATE with IN: 10% off for two categories
UPDATE books SET price = price * 0.9 WHERE category IN ('AI', 'Analytics')
RETURNING book_title, price;
--     book_title     | price
-- -------------------+-------
--  Neural Nets Today |   630
--  Data Viz Basics   |   270

-- DELETE with IN
DELETE FROM books WHERE book_id IN (102, 105) RETURNING book_title;
--    book_title
-- -----------------
--  Clean Java
--  Data Viz Basics
```

### The NOT IN + NULL trap (my addition)
If the list (or subquery) contains a **NULL**, `NOT IN` returns **no rows at all**. Reason: `x NOT IN (1, NULL)` means `x <> 1 AND x <> NULL`, and `x <> NULL` is UNKNOWN, so the whole test is never TRUE.

```sql
DROP TABLE IF EXISTS books CASCADE;
CREATE TABLE books (book_id int PRIMARY KEY, book_title text);
INSERT INTO books VALUES (101, 'SQL in Simple Words'), (102, 'Clean Java'), (103, 'Prompt Craft');

SELECT count(*) AS n FROM books WHERE book_id NOT IN (101);
--  n
-- ---
--  2

SELECT count(*) AS n FROM books WHERE book_id NOT IN (101, NULL);
--  n
-- ---
--  0
```
Fix: filter NULLs out of the subquery (`WHERE col IS NOT NULL`) or use `NOT EXISTS` (section 6).

**Postgres extra:** `col = ANY(ARRAY[101, 103])` does the same job as `IN (101, 103)` and is the usual way to pass a list as **one parameter** from application code (more in section 6).

One line to remember: IN is a short OR-list; NOT IN breaks silently when the list holds a NULL.

## ===== IS NULL Operator =====
**NULL** means **missing / unknown / not applicable**. It is **not** the same as an empty string `''` and **not** the same as `0`.

**IS NULL** finds rows where a column holds NULL. **IS NOT NULL** finds rows where it has a value.

Key points:
- Used in **WHERE** to filter NULLs.
- The usual way to find **missing or incomplete data**.

### Syntax
```sql
-- no-run
SELECT column_1, column_2, ...
FROM   table_name
WHERE  column_name IS NULL;       -- or IS NOT NULL
```
- `column_name` - the column checked for NULL.

### Examples
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
  emp_id         int PRIMARY KEY,
  employee_name  text,
  department     text,
  email          text
);
INSERT INTO employees VALUES
  (1, 'Asha',  'IT',    'asha@corp.in'),
  (2, 'Ravi',  'IT',    NULL),
  (3, 'Neha',  'HR',    NULL),
  (4, 'Karan', 'Sales', 'karan@corp.in'),
  (5, 'Diya',  'IT',    NULL),
  (6, 'Arjun', 'HR',    '');            -- empty string, NOT null

-- Example 1: employees with no email
SELECT * FROM employees WHERE email IS NULL;
--  emp_id | employee_name | department | email
-- --------+---------------+------------+--------
--       2 | Ravi          | IT         | (null)
--       3 | Neha          | HR         | (null)
--       5 | Diya          | IT         | (null)

-- Example 2: how many have no email
SELECT COUNT(*) AS null_emails FROM employees WHERE email IS NULL;
--  null_emails
-- -------------
--            3

-- Example 3: combine with another condition
SELECT employee_name, department FROM employees WHERE department = 'IT' AND email IS NULL;
--  employee_name | department
-- ---------------+------------
--  Ravi          | IT
--  Diya          | IT

-- IS NOT NULL: Arjun's '' counts as a value
SELECT employee_name, email FROM employees WHERE email IS NOT NULL;
--  employee_name |     email
-- ---------------+---------------
--  Asha          | asha@corp.in
--  Karan         | karan@corp.in
--  Arjun         |
```

### Why `= NULL` does not work (my addition)
Any comparison with NULL (`=`, `<>`, `>`, ...) gives **NULL (unknown)**, never TRUE. WHERE keeps only TRUE rows, so `email = NULL` matches nothing.

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, email text);
INSERT INTO employees VALUES (1, 'asha@corp.in'), (2, NULL), (3, '');

SELECT count(*) AS wrong_way FROM employees WHERE email = NULL;
--  wrong_way
-- -----------
--          0

SELECT NULL IS NULL AS a, '' IS NULL AS b, 0 IS NULL AS c, (NULL = NULL) IS NULL AS d;
--  a | b | c | d
-- ---+---+---+---
--  t | f | f | t

-- COUNT(*) counts rows, COUNT(col) skips NULLs
SELECT count(*) AS all_rows, count(email) AS with_email FROM employees;
--  all_rows | with_email
-- ----------+------------
--         3 |          2

-- show a default instead of NULL
SELECT emp_id, COALESCE(email, 'no email') AS email FROM employees ORDER BY emp_id;
--  emp_id |    email
-- --------+--------------
--       1 | asha@corp.in
--       2 | no email
--       3 |
```

### IS DISTINCT FROM: NULL-safe comparison (my addition)
`a IS DISTINCT FROM b` works like `<>` but treats two NULLs as **equal** and NULL vs a value as **different**. It always returns TRUE or FALSE, never NULL.

```sql
SELECT (NULL <> 5)                     AS plain_not_equal,
       (NULL IS DISTINCT FROM 5)        AS distinct_5,
       (NULL IS DISTINCT FROM NULL)     AS distinct_null,
       (NULL IS NOT DISTINCT FROM NULL) AS same_null;
--  plain_not_equal | distinct_5 | distinct_null | same_null
-- -----------------+------------+---------------+-----------
--  (null)          | t          | f             | t
```

One line to remember: test NULL with IS NULL / IS NOT NULL, never with = or <>.

## ===== LIKE Operator =====
**LIKE** checks whether a text value **matches a pattern**. The pattern mixes normal characters with **wildcards**.

Key points:
- Matches text by a **pattern**, not by exact equality.
- Two wildcards: `%` and `_`.
- In Postgres, LIKE is **case-sensitive** (use `ILIKE` to ignore case).

### Syntax
```sql
-- no-run
SELECT column_name
FROM   table_name
WHERE  column_name LIKE pattern;
```
- `LIKE` - compares the column with the pattern.
- `pattern` - text plus wildcards.

### Wildcards
| Wildcard | Matches | Pattern | Matches | Does not match |
|---|---|---|---|---|
| `%` | **zero or more** characters | `'Ra%'` | Ra, Ravi, Rahul | Arav |
| `_` | **exactly one** character | `'R_vi'` | Ravi | Rvi, Raavi |

Common patterns:
| Pattern | Meaning |
|---|---|
| `'abc%'` | starts with abc |
| `'%abc'` | ends with abc |
| `'%abc%'` | contains abc anywhere |
| `'_b%'` | second character is b |
| `'____'` | exactly 4 characters |
| `'a%z'` | starts with a and ends with z |

### Examples
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, first_name text, last_name text);
INSERT INTO customers VALUES
  (1, 'Jenna',    'Kapoor'),
  (2, 'Jennifer', 'Rao'),
  (3, 'Wesley',   'Dsouza'),
  (4, 'Ravi',     'Kumar'),
  (5, 'Neha',     'Singh'),
  (6, 'Agnes',    'Paul'),
  (7, 'Leo',      'Mathew'),
  (8, 'jenny',    'Fernandes');

-- Example 1: starts with 'Jen' (case-sensitive, so 'jenny' is not included)
SELECT first_name, last_name FROM customers WHERE first_name LIKE 'Jen%';
--  first_name | last_name
-- ------------+-----------
--  Jenna      | Kapoor
--  Jennifer   | Rao

-- Example 2: contains 'es' anywhere
SELECT first_name, last_name FROM customers WHERE first_name LIKE '%es%';
--  first_name | last_name
-- ------------+-----------
--  Wesley     | Dsouza
--  Agnes      | Paul

-- Example 3: _ and % together: any 1st character, 'e' as the 2nd, anything after
SELECT first_name, last_name FROM customers WHERE first_name LIKE '_e%';
--  first_name | last_name
-- ------------+-----------
--  Jenna      | Kapoor
--  Jennifer   | Rao
--  Wesley     | Dsouza
--  Neha       | Singh
--  Leo        | Mathew
--  jenny      | Fernandes

-- Example 4: NOT LIKE - names that do not start with 'Jen'
SELECT first_name, last_name FROM customers WHERE first_name NOT LIKE 'Jen%';
--  first_name | last_name
-- ------------+-----------
--  Wesley     | Dsouza
--  Ravi       | Kumar
--  Neha       | Singh
--  Agnes      | Paul
--  Leo        | Mathew
--  jenny      | Fernandes

-- exactly four characters
SELECT first_name FROM customers WHERE first_name LIKE '____';
--  first_name
-- ------------
--  Ravi
--  Neha
```

How `'_e%'` is read against `Wesley`:
```
pattern:  _     e     %
text:     W     e     sley
          any   'e'   anything (even nothing)   -> match
```

### ILIKE: case-insensitive LIKE (my addition)
**ILIKE** is Postgres-only. It works like LIKE but **ignores upper/lower case**.

```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, first_name text);
INSERT INTO customers VALUES (1, 'Jenna'), (2, 'Jennifer'), (3, 'Wesley'), (4, 'jenny'), (5, 'JENSON');

SELECT first_name FROM customers WHERE first_name ILIKE 'jen%';
--  first_name
-- ------------
--  Jenna
--  Jennifer
--  jenny
--  JENSON

-- portable alternative (works in every database): lower() both sides
SELECT first_name FROM customers WHERE lower(first_name) LIKE 'jen%';
--  first_name
-- ------------
--  Jenna
--  Jennifer
--  jenny
--  JENSON

-- match against several patterns at once
SELECT first_name FROM customers WHERE first_name ILIKE ANY (ARRAY['%ley', 'jens%']);
--  first_name
-- ------------
--  Wesley
--  JENSON
```

### Searching for a real % or _ (my addition)
To match a literal `%` or `_`, put the **escape character** `\` before it (Postgres default), or choose your own with `ESCAPE`.

```sql
DROP TABLE IF EXISTS coupons CASCADE;
CREATE TABLE coupons (code text);
INSERT INTO coupons VALUES ('SAVE_10'), ('SAVE10'), ('FLAT50%'), ('FLAT50');

SELECT code FROM coupons WHERE code LIKE '%\_%';              -- contains a real underscore
--   code
-- ---------
--  SAVE_10

SELECT code FROM coupons WHERE code LIKE '%!%' ESCAPE '!';    -- ends with a real %
--   code
-- ---------
--  FLAT50%
```

### Operator forms and regex (my addition)
| Keyword | Operator | Meaning |
|---|---|---|
| `LIKE` | `~~` | matches, case-sensitive |
| `NOT LIKE` | `!~~` | does not match, case-sensitive |
| `ILIKE` | `~~*` | matches, ignore case |
| `NOT ILIKE` | `!~~*` | does not match, ignore case |
| (regex) | `~` / `~*` | POSIX regular expression, case-sensitive / not |

```sql
SELECT 'Postgres' ~~ 'Post%'  AS like_op,
       'Postgres' ~~* 'post%' AS ilike_op,
       'Postgres' ~ '^P.*s$'  AS regex_op;
--  like_op | ilike_op | regex_op
-- ---------+----------+----------
--  t       | t        | t
```

**Performance note (my addition):** `LIKE 'abc%'` (fixed start) can use a B-tree index (with `text_pattern_ops` in non-C collations). A leading `%` (`'%abc'`) cannot, so Postgres scans the whole table. For "contains" searches on big tables, use the `pg_trgm` extension with a GIN index.

One line to remember: `%` = any number of characters, `_` = exactly one; LIKE is case-sensitive, ILIKE is not.

## ===== NOT LIKE Operator =====
**NOT LIKE** keeps the rows whose value does **not** match the pattern. It is the opposite of LIKE and uses the same wildcards:
- `%` - zero or more characters.
- `_` - exactly one character.

Key points:
- Normally used in the **WHERE** clause.
- Can be combined with **ORDER BY** and **LIMIT**.

### Syntax
```sql
-- no-run
SELECT column_1, column_2, ...
FROM   table_name
WHERE  column_name NOT LIKE pattern;
```
- `column_1, column_2, ...` - columns to return.
- `table_name` - the table.
- `column_name` - the column tested.
- `pattern` - the wildcard pattern to **exclude**.

### Examples
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (student_id int PRIMARY KEY, first_name text, course text);
INSERT INTO student VALUES
  (1, 'Jahnvi', 'Chemistry'),
  (2, 'Jatin',  'Physics'),
  (3, 'Meera',  'Commerce'),
  (4, 'Ananya', 'Biology'),
  (5, 'Alisha', 'Maths'),
  (6, 'Rohan',  'Physics'),
  (7, 'Manav',  'Computer Science'),
  (8, 'Kabir',  'Maths');

-- Example 1: first name does not start with 'J'
SELECT first_name FROM student WHERE first_name NOT LIKE 'J%';
--  first_name
-- ------------
--  Meera
--  Ananya
--  Alisha
--  Rohan
--  Manav
--  Kabir

-- Example 2: first name does not end with 'a'
SELECT first_name FROM student WHERE first_name NOT LIKE '%a';
--  first_name
-- ------------
--  Jahnvi
--  Jatin
--  Rohan
--  Manav
--  Kabir

-- Example 3: first name does not contain 'li'
SELECT first_name FROM student WHERE first_name NOT LIKE '%li%';
--  first_name
-- ------------
--  Jahnvi
--  Jatin
--  Meera
--  Ananya
--  Rohan
--  Manav
--  Kabir

-- Example 4: course does not start with 'C'
SELECT first_name, course FROM student WHERE course NOT LIKE 'C%';
--  first_name | course
-- ------------+---------
--  Jatin      | Physics
--  Ananya     | Biology
--  Alisha     | Maths
--  Rohan      | Physics
--  Kabir      | Maths

-- Example 5: (LIKE, for contrast) starts with 'J' AND the 3rd letter is 'h'
SELECT first_name FROM student WHERE first_name LIKE 'J_h%';
--  first_name
-- ------------
--  Jahnvi
-- ...and its NOT LIKE version
SELECT first_name FROM student WHERE first_name NOT LIKE 'J_h%' AND first_name LIKE 'J%';
--  first_name
-- ------------
--  Jatin

-- Example 6: NOT LIKE + ORDER BY - names not starting with 'M', sorted A to Z
SELECT first_name FROM student WHERE first_name NOT LIKE 'M%' ORDER BY first_name;
--  first_name
-- ------------
--  Alisha
--  Ananya
--  Jahnvi
--  Jatin
--  Kabir
--  Rohan
```

How `'J_h%'` is read:
```
J        _          h         %
'J'      any one    'h'       anything after
Jahnvi:  J  a  h  nvi   -> match
Jatin:   J  a  t  ...   -> 3rd letter is t, no match
```

### NOT LIKE and NULL (my addition)
`NULL NOT LIKE 'x%'` is **NULL**, not TRUE, so rows with a NULL value are **dropped** by both LIKE and NOT LIKE. Add `OR col IS NULL` if you want them.

```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (student_id int PRIMARY KEY, first_name text);
INSERT INTO student VALUES (1, 'Jatin'), (2, 'Meera'), (3, NULL);

SELECT student_id FROM student WHERE first_name NOT LIKE 'J%';
--  student_id
-- ------------
--           2

SELECT student_id FROM student WHERE first_name NOT LIKE 'J%' OR first_name IS NULL;
--  student_id
-- ------------
--           2
--           3

-- NOT ILIKE ignores case (Postgres)
SELECT student_id FROM student WHERE first_name NOT ILIKE 'j%';
--  student_id
-- ------------
--           2
```

One line to remember: NOT LIKE removes pattern matches, but it also silently drops NULLs.

## ===== BETWEEN Operator =====
**BETWEEN** keeps rows whose value is inside a range. Both ends are **included**: `x BETWEEN a AND b` is the same as `x >= a AND x <= b`.

Key points:
- Works with **numbers**, **text** and **dates**.
- Can be combined with **WHERE**, **ORDER BY** and **LIMIT**.
- The **lower value must come first** (`BETWEEN 10 AND 1` matches nothing).

### Syntax
```sql
-- no-run
SELECT column_1, column_2, ...
FROM   table_name
WHERE  column_name BETWEEN low_value AND high_value;
```
- `column_1, column_2, ...` - columns to return.
- `table_name` - the table.
- `column_name` - the column tested.
- `low_value` - the lower end (included).
- `high_value` - the upper end (included).

### Examples
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (student_id int PRIMARY KEY, first_name text, last_name text, course text, age int);
INSERT INTO student VALUES
  (101, 'Asha',   'Verma', 'CS',      19),
  (102, 'Farhan', 'Ali',   'Maths',   20),
  (103, 'Ishaan', 'Gupta', 'Physics', 21),
  (104, 'Neha',   'Singh', 'CS',      22),
  (105, 'Om',     'Joshi', 'Biology', 23),
  (106, 'Ravi',   'Kumar', 'Maths',   24);

-- Example 1: numbers, both ends included
SELECT first_name, age FROM student WHERE age BETWEEN 20 AND 22;
--  first_name | age
-- ------------+-----
--  Farhan     |  20
--  Ishaan     |  21
--  Neha       |  22

-- Example 2: NOT BETWEEN - outside the range
SELECT first_name, age FROM student WHERE age NOT BETWEEN 20 AND 22;
--  first_name | age
-- ------------+-----
--  Asha       |  19
--  Om         |  23
--  Ravi       |  24

-- Example 3: text - alphabetical range from 'E' to 'O'
SELECT first_name FROM student WHERE first_name BETWEEN 'E' AND 'O';
--  first_name
-- ------------
--  Farhan
--  Ishaan
--  Neha

-- Example 5: BETWEEN + ORDER BY
SELECT first_name, age FROM student WHERE age BETWEEN 20 AND 23 ORDER BY age DESC;
--  first_name | age
-- ------------+-----
--  Om         |  23
--  Neha       |  22
--  Ishaan     |  21
--  Farhan     |  20
```
Why is **Om** missing in Example 3? `'Om'` is **greater than** `'O'` (it is longer and starts the same), so it falls just outside the upper end. For "names starting with E to O" write `first_name >= 'E' AND first_name < 'P'`.

```sql
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (emp_id int PRIMARY KEY, emp_name text, hire_date date);
INSERT INTO employee VALUES
  (1, 'Asha',  '2021-11-30'),
  (2, 'Ravi',  '2022-01-01'),
  (3, 'Neha',  '2022-07-15'),
  (4, 'Karan', '2022-12-31'),
  (5, 'Diya',  '2023-01-02');

-- Example 4: dates - everyone hired in 2022
SELECT emp_name, hire_date FROM employee
WHERE hire_date BETWEEN '2022-01-01' AND '2022-12-31';
--  emp_name | hire_date
-- ----------+------------
--  Ravi     | 2022-01-01
--  Neha     | 2022-07-15
--  Karan    | 2022-12-31
```

### The timestamp trap (my addition)
With a **timestamp** column, `'2022-12-31'` means **midnight at the start** of 31 Dec. Anything later that day is **outside** the range. Use a **half-open range** (`>=` start AND `<` next day) instead.

```sql
DROP TABLE IF EXISTS logins CASCADE;
CREATE TABLE logins (login_id int PRIMARY KEY, at timestamp);
INSERT INTO logins VALUES (1, '2022-12-30 09:00'), (2, '2022-12-31 00:00'), (3, '2022-12-31 18:45');

SELECT login_id FROM logins WHERE at BETWEEN '2022-12-30' AND '2022-12-31';
--  login_id
-- ----------
--         1
--         2

SELECT login_id FROM logins WHERE at >= '2022-12-30' AND at < '2023-01-01';
--  login_id
-- ----------
--         1
--         2
--         3
```

### BETWEEN SYMMETRIC (my addition)
Postgres has `BETWEEN SYMMETRIC`, which swaps the two ends for you if they are in the wrong order.
```sql
SELECT 21 BETWEEN 24 AND 20           AS normal,
       21 BETWEEN SYMMETRIC 24 AND 20 AS symmetric;
--  normal | symmetric
-- --------+-----------
--  f      | t
```

One line to remember: BETWEEN includes both ends; for timestamps use `>= start AND < next_start`.

See also: [SQL clauses](../../../sql/geeksforgeeks-notes/06-sql-clauses/notes.md) and [SQL operators](../../../sql/geeksforgeeks-notes/07-sql-operators/notes.md) (the general SQL view of the same topics).

## ===== Mini project: Cafe orders analysis =====
A small cafe stores its orders in one table. We answer ten business questions using only this section's tools: `WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`, `LIMIT`/`FETCH`, `IN`, `IS NULL`, `LIKE`/`ILIKE`, `BETWEEN` and `DISTINCT ON`.

```
cafe_orders
+----------+----------+-------------+----------+-----+------------+--------+------------+--------+
| order_id | customer | item        | category | qty | unit_price | city   | ordered_on | coupon |
+----------+----------+-------------+----------+-----+------------+--------+------------+--------+
|        1 | Asha     | Masala Dosa | Food     |   2 |      80.00 | Pune   | 2026-11-02 | NULL   |
|        2 | Ravi     | Cold Coffee | Drink    |   1 |     120.00 | Delhi  | 2026-11-02 | NEW10  |
|      ... 10 rows in total (see the INSERT below)                                                |
+----------+----------+-------------+----------+-----+------------+--------+------------+--------+
```

```sql
DROP TABLE IF EXISTS cafe_orders CASCADE;
CREATE TABLE cafe_orders (
  order_id    int PRIMARY KEY,
  customer    text NOT NULL,
  item        text NOT NULL,
  category    text NOT NULL,
  qty         int  NOT NULL,
  unit_price  numeric(6,2) NOT NULL,
  city        text NOT NULL,
  ordered_on  date NOT NULL,
  coupon      text                     -- NULL = no coupon used
);
INSERT INTO cafe_orders VALUES
  ( 1, 'Asha',  'Masala Dosa', 'Food',  2,  80, 'Pune',   '2026-11-02', NULL),
  ( 2, 'Ravi',  'Cold Coffee', 'Drink', 1, 120, 'Delhi',  '2026-11-02', 'NEW10'),
  ( 3, 'Neha',  'Paneer Wrap', 'Food',  1, 150, 'Pune',   '2026-11-05', NULL),
  ( 4, 'Asha',  'Cold Coffee', 'Drink', 2, 120, 'Pune',   '2026-11-09', 'NEW10'),
  ( 5, 'Karan', 'Veg Thali',   'Food',  2, 220, 'Mumbai', '2026-11-12', NULL),
  ( 6, 'Ravi',  'Masala Chai', 'Drink', 3,  30, 'Delhi',  '2026-11-15', NULL),
  ( 7, 'Diya',  'Paneer Wrap', 'Food',  2, 150, 'Mumbai', '2026-11-20', 'FEST20'),
  ( 8, 'Neha',  'Masala Chai', 'Drink', 2,  30, 'Pune',   '2026-11-25', NULL),
  ( 9, 'Karan', 'Veg Thali',   'Food',  2, 220, 'Mumbai', '2026-12-01', 'FEST20'),
  (10, 'Asha',  'Paneer Wrap', 'Food',  1, 150, 'Pune',   '2026-12-03', NULL);

-- Q1. Revenue per city, highest first (GROUP BY + ORDER BY)
SELECT city, SUM(qty * unit_price) AS revenue
FROM cafe_orders
GROUP BY city
ORDER BY revenue DESC;
--   city  | revenue
-- --------+---------
--  Mumbai | 1180.00
--  Pune   |  760.00
--  Delhi  |  210.00

-- Q2. Repeat customers (2+ orders) and what they spent (HAVING)
SELECT customer, COUNT(*) AS orders, SUM(qty * unit_price) AS spent
FROM cafe_orders
GROUP BY customer
HAVING COUNT(*) >= 2
ORDER BY spent DESC, customer;
--  customer | orders | spent
-- ----------+--------+--------
--  Karan    |      2 | 880.00
--  Asha     |      3 | 550.00
--  Neha     |      2 | 210.00
--  Ravi     |      2 | 210.00

-- Q3. Each customer's latest order (DISTINCT ON)
SELECT DISTINCT ON (customer) customer, ordered_on, item
FROM cafe_orders
ORDER BY customer, ordered_on DESC;
--  customer | ordered_on |    item
-- ----------+------------+-------------
--  Asha     | 2026-12-03 | Paneer Wrap
--  Diya     | 2026-11-20 | Paneer Wrap
--  Karan    | 2026-12-01 | Veg Thali
--  Neha     | 2026-11-25 | Masala Chai
--  Ravi     | 2026-11-15 | Masala Chai

-- Q4. Which items are tea or coffee? (ILIKE ANY, any case)
SELECT DISTINCT item
FROM cafe_orders
WHERE item ILIKE ANY (ARRAY['%chai%', '%coffee%'])
ORDER BY item;
--     item
-- -------------
--  Cold Coffee
--  Masala Chai

-- Q5. Orders and revenue in the first half of November (BETWEEN on dates)
SELECT COUNT(*) AS orders, SUM(qty * unit_price) AS revenue
FROM cafe_orders
WHERE ordered_on BETWEEN '2026-11-01' AND '2026-11-15';
--  orders | revenue
-- --------+---------
--       6 | 1200.00

-- Q6. Coupon usage, with "no coupon" on top (IS NULL + NULLS FIRST)
SELECT coupon, COUNT(*) AS times_used
FROM cafe_orders
GROUP BY coupon
ORDER BY coupon NULLS FIRST;
--  coupon | times_used
-- --------+------------
--  (null) |          6
--  FEST20 |          2
--  NEW10  |          2

-- Q7. The biggest order(s) - keep ties (FETCH FIRST ... WITH TIES)
SELECT order_id, customer, qty * unit_price AS total
FROM cafe_orders
ORDER BY total DESC
FETCH FIRST 1 ROWS WITH TIES;
--  order_id | customer | total
-- ----------+----------+--------
--         9 | Karan    | 440.00
--         5 | Karan    | 440.00
-- (both orders total 440, so both are kept; the order between tied rows is not promised)

-- Q8. Per category: orders, coupon orders and revenue (FILTER)
SELECT category,
       COUNT(*)                                    AS orders,
       COUNT(*) FILTER (WHERE coupon IS NOT NULL)  AS with_coupon,
       SUM(qty * unit_price)                       AS revenue
FROM cafe_orders
GROUP BY category
ORDER BY category;
--  category | orders | with_coupon | revenue
-- ----------+--------+-------------+---------
--  Drink    |      4 |           2 |  510.00
--  Food     |      6 |           2 | 1640.00

-- Q9. Pune or Mumbai customers who have never used a coupon (IN + NOT IN subquery)
SELECT DISTINCT customer
FROM cafe_orders
WHERE city IN ('Pune', 'Mumbai')
  AND customer NOT IN (SELECT customer FROM cafe_orders WHERE coupon IS NOT NULL)
ORDER BY customer;
--  customer
-- ----------
--  Neha

-- Q10. Order history, page 2 with 3 orders per page (LIMIT + OFFSET)
SELECT order_id, customer, ordered_on
FROM cafe_orders
ORDER BY ordered_on, order_id
LIMIT 3 OFFSET 3;
--  order_id | customer | ordered_on
-- ----------+----------+------------
--         4 | Asha     | 2026-11-09
--         5 | Karan    | 2026-11-12
--         6 | Ravi     | 2026-11-15
```
Note for Q9: the subquery has `WHERE coupon IS NOT NULL`, and `customer` is `NOT NULL`, so the NOT IN + NULL trap cannot happen here.

What the numbers say:
- **Mumbai** brings the most money with only 3 orders (big thali orders).
- **Asha** orders most often, **Karan** spends the most.
- Coupons were used on 4 of 10 orders, split evenly between food and drinks.

### One line to remember
SELECT reads, WHERE filters rows, GROUP BY + HAVING summarise and filter groups, ORDER BY sorts, LIMIT/FETCH cuts, and IN / IS NULL / LIKE / BETWEEN are the everyday filter tools (watch out for NULLs in all of them).

## ===== Practice questions =====
**1.** Write a query that lists the 3 most expensive products, including every product that ties with the 3rd price.
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS products CASCADE;
CREATE TABLE products (product_id int PRIMARY KEY, name text, price int);
INSERT INTO products VALUES (1,'Lamp',900),(2,'Desk',4500),(3,'Chair',3000),(4,'Shelf',2500),(5,'Stool',2500),(6,'Mat',300);

SELECT name, price FROM products ORDER BY price DESC FETCH FIRST 3 ROWS WITH TIES;
--  name  | price
-- -------+-------
--  Desk  |  4500
--  Chair |  3000
--  Shelf |  2500
--  Stool |  2500
```
We asked for 3 rows but got 4: Stool ties with the 3rd row (Shelf, 2500), so `WITH TIES` keeps it. `LIMIT 3` would have dropped one of them, and which one is not promised.
</details>

**2.** Why does this query fail in Postgres, and how do you fix it?
`SELECT dept, COUNT(*) AS n FROM staff WHERE n > 2 GROUP BY dept;`
<details><summary>Answer</summary>

Two problems: `WHERE` runs **before** `SELECT`, so the alias `n` does not exist yet, and `WHERE` cannot use an aggregate anyway. A condition on a group count belongs in `HAVING`, written with the full expression:

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, dept text);
INSERT INTO staff VALUES (1,'IT'),(2,'IT'),(3,'IT'),(4,'HR'),(5,'HR');

SELECT dept, COUNT(*) AS n FROM staff GROUP BY dept HAVING COUNT(*) > 2;
--  dept | n
-- ------+---
--  IT   | 3
```
</details>

**3.** A table has `phone` values `'98...'`, `NULL` and `''`. Which rows does each condition return: `phone IS NULL`, `phone = ''`, `phone NOT LIKE '9%'`?
<details><summary>Answer</summary>

- `phone IS NULL` - only the NULL row.
- `phone = ''` - only the empty-string row.
- `phone NOT LIKE '9%'` - only the empty-string row. The NULL row is dropped because `NULL NOT LIKE ...` is NULL, not TRUE.
</details>

**4.** Get the most recent order per customer in Postgres in one simple query. Name the Postgres-only feature you used and its rule.
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, customer text, ordered_on date);
INSERT INTO orders VALUES (1,'Asha','2026-01-05'),(2,'Ravi','2026-01-07'),(3,'Asha','2026-02-01');

SELECT DISTINCT ON (customer) customer, order_id, ordered_on
FROM orders
ORDER BY customer, ordered_on DESC;
--  customer | order_id | ordered_on
-- ----------+----------+------------
--  Asha     |        3 | 2026-02-01
--  Ravi     |        2 | 2026-01-07
```
`DISTINCT ON (customer)` keeps the first row of each customer. Rule: the `ORDER BY` must start with the `DISTINCT ON` columns; the columns after them decide which row is "first".
</details>
