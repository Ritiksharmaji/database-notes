# WHERE Clause
> Part of **Querying and Filtering Data** (GeeksforGeeks PostgreSQL tutorial, section 4). Notes are in my own words.

**WHERE** filters rows. Only rows for which the condition is **TRUE** are kept. Rows where it is FALSE **or NULL (unknown)** are dropped.

Key points:
- Works with **SELECT**, **UPDATE** and **DELETE**.
- Supports **comparison** operators (`=`, `>`, ...), **logical** operators (`AND`, `OR`, `NOT`) and **special** operators (`IN`, `BETWEEN`, `LIKE`, `IS NULL`).
- Several conditions can be joined with `AND`, `OR`, `NOT`.

## Syntax
```sql
-- no-run
SELECT column_1, column_2, ...
FROM   table_name
WHERE  condition;          -- only rows where condition is TRUE are returned
```
- `column_1, column_2, ...` - columns to return.
- `table_name` - the table to read.
- `condition` - the test each row must pass.

## Operators you can use in WHERE
| Kind | Operators | Example |
|---|---|---|
| Comparison | `=`, `<>` (or `!=`), `<`, `>`, `<=`, `>=` | `rating >= 8` |
| Logical | `AND`, `OR`, `NOT` | `genre = 'Drama' AND rating > 8` |
| Range | `BETWEEN a AND b` | `release_year BETWEEN 2015 AND 2020` |
| List | `IN (...)`, `NOT IN (...)` | `genre IN ('Drama', 'Comedy')` |
| Pattern | `LIKE`, `NOT LIKE`, `ILIKE` (Postgres) | `title LIKE 'S%'` |
| NULL test | `IS NULL`, `IS NOT NULL` | `rating IS NULL` |
| Regex (my addition) | `~`, `~*`, `!~`, `!~*` | `title ~ '^[A-M]'` |

## Examples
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

## WHERE with UPDATE and DELETE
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

## AND / OR precedence (my addition)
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

---
← [SELECT](02-select.md) | [Section overview](README.md) · [Quick view](notes.md) | [ORDER BY Clause](04-order-by-clause.md) →
