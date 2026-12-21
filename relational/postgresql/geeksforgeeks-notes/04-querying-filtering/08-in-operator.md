# IN Operator
> Part of **Querying and Filtering Data** (GeeksforGeeks PostgreSQL tutorial, section 4). Notes are in my own words.

**IN** checks whether a value is **equal to any value in a list**. It is a short way to write many `=` tests joined by `OR`.

Key points:
- Works in **SELECT**, **UPDATE** and **DELETE** (anywhere a WHERE goes).
- The list can be fixed values **or a subquery**.

## Syntax
```sql
-- no-run
SELECT column_1, column_2, ...
FROM   table_name
WHERE  column_name IN (value_1, value_2, value_3, ...);
```
- `column_name` - the column being tested.
- `value_1, value_2, ...` - the allowed values.

## Examples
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

## IN with a subquery, and with UPDATE / DELETE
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

## The NOT IN + NULL trap (my addition)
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

---
← [LIMIT Clause](07-limit-clause.md) | [Section overview](README.md) · [Quick view](notes.md) | [IS NULL Operator](09-is-null-operator.md) →
