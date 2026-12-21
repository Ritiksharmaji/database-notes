# SQL FULL JOIN
> Part of **SQL Joins** (GeeksforGeeks SQL tutorial, section 9). Notes are in my own words.

`FULL JOIN` (= `FULL OUTER JOIN`) returns **all rows from both tables**. Matching rows are combined; non-matching rows get NULLs on the missing side. Think of it as **LEFT JOIN + RIGHT JOIN together**.

Syntax: `SELECT cols FROM table1 FULL JOIN table2 ON table1.col = table2.col;`

## Example 1: FULL JOIN across three tables
```
books (book_id, title, author_id, publisher_id)
authors (author_id, author_name)
publishers (publisher_id, publisher_name)
```
```sql
DROP TABLE IF EXISTS books, authors, publishers CASCADE;
CREATE TABLE authors (author_id int PRIMARY KEY, author_name text);
CREATE TABLE publishers (publisher_id int PRIMARY KEY, publisher_name text);
CREATE TABLE books (book_id int PRIMARY KEY, title text, author_id int, publisher_id int);
INSERT INTO authors VALUES (1,'Asha Rao'), (2,'Ravi Menon'), (3,'Neha Shah');     -- Neha has no book
INSERT INTO publishers VALUES (10,'Lotus Press'), (20,'Indigo Books'), (30,'Peak House'); -- Peak has no book
INSERT INTO books VALUES
  (100,'SQL Made Simple',1,10),
  (101,'River Songs',2,20),
  (102,'Maths by Sharma',NULL,10),    -- unknown author
  (103,'Draft Notes',1,NULL);         -- no publisher yet

SELECT b.title, a.author_name, p.publisher_name
FROM books b
FULL JOIN authors    a ON b.author_id    = a.author_id
FULL JOIN publishers p ON b.publisher_id = p.publisher_id
ORDER BY b.book_id NULLS LAST, a.author_name, p.publisher_name;
--       title      | author_name | publisher_name
-- -----------------+-------------+----------------
--  SQL Made Simple | Asha Rao    | Lotus Press
--  River Songs     | Ravi Menon  | Indigo Books
--  Maths by Sharma |             | Lotus Press
--  Draft Notes     | Asha Rao    |
--                  | Neha Shah   |
--                  |             | Peak House
```
- Each FULL JOIN uses the **right matching columns** (`author_id` with `author_id`, `publisher_id` with `publisher_id`). Joining different kinds of IDs (e.g. book_id = author_id) only "works" by accident. (my addition)
- Rows with no partner still appear, with NULLs.

## Example 2: FULL JOIN with WHERE
```sql
DROP TABLE IF EXISTS books, authors, publishers CASCADE;
CREATE TABLE authors (author_id int PRIMARY KEY, author_name text);
CREATE TABLE publishers (publisher_id int PRIMARY KEY, publisher_name text);
CREATE TABLE books (book_id int PRIMARY KEY, title text, author_id int, publisher_id int);
INSERT INTO authors VALUES (1,'Asha Rao'), (2,'Ravi Menon'), (3,'Neha Shah');
INSERT INTO publishers VALUES (10,'Lotus Press'), (20,'Indigo Books'), (30,'Peak House');
INSERT INTO books VALUES (100,'SQL Made Simple',1,10), (101,'River Songs',2,20),
                         (102,'Maths by Sharma',NULL,10), (103,'Draft Notes',1,NULL);

SELECT b.title, a.author_name, p.publisher_name
FROM books b
FULL JOIN authors    a ON b.author_id    = a.author_id
FULL JOIN publishers p ON b.publisher_id = p.publisher_id
WHERE b.title LIKE '%Sharma%';
--       title      | author_name | publisher_name
-- -----------------+-------------+----------------
--  Maths by Sharma |             | Lotus Press
```

## Same thing in MySQL / SQL Server / PostgreSQL
| | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| FULL JOIN | not supported (use LEFT ∪ RIGHT) | yes | yes |

**In short:** FULL JOIN never loses a row from either table.

---
← [SQL RIGHT JOIN](04-sql-right-join.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL CROSS JOIN](06-sql-cross-join.md) →
