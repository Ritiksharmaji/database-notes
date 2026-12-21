# INNER JOIN
> Part of **Joins and Schemas** (GeeksforGeeks PostgreSQL tutorial, section 10). Notes are in my own words.


An **INNER JOIN** returns only rows whose join column has a **match in both** tables. Rows without a partner on either side are dropped.

Use it to:
- read related information spread over several tables,
- filter out rows that have no related row,
- build combined results for reports.

```sql
-- no-run
-- syntax template
SELECT t1.col_1, t1.col_2, t2.col_1
FROM table_1 t1
INNER JOIN table_2 t2
    ON t1.matching_column = t2.matching_column;
```

| Part | Meaning |
|---|---|
| `table_1` | The first (left) table in the join |
| `table_2` | The second (right) table, which supplies matching rows |
| `matching_column` | The shared column the two tables are joined on |

Note: for INNER JOIN, "left" and "right" do not change the result. Only rows that match on both sides come back. (With LEFT JOIN, the left table would keep all its rows.)

## Example: books and their writers

```sql
DROP TABLE IF EXISTS books CASCADE;
DROP TABLE IF EXISTS writers CASCADE;

CREATE TABLE writers (writer_id INT PRIMARY KEY, writer_name TEXT, country TEXT);
CREATE TABLE books   (book_id INT PRIMARY KEY, title TEXT, writer_id INT);

INSERT INTO writers VALUES
    (1, 'Meera Nair',  'India'),
    (2, 'Tom Baker',   'UK'),
    (3, 'Lena Fischer','Germany'),
    (4, 'Arjun Das',   'India');
INSERT INTO books VALUES
    (10, 'SQL in 30 Days',     1),
    (11, 'Postgres Internals', 2),
    (12, 'Clean Queries',      1),
    (13, 'Indexing Made Easy', 4),
    (14, 'Lost Manuscript',    9);   -- writer 9 does not exist

SELECT b.title, w.writer_name
FROM books b
INNER JOIN writers w ON b.writer_id = w.writer_id
ORDER BY b.book_id;
-- result:
--        title        | writer_name
-- --------------------+-------------
--  SQL in 30 Days     | Meera Nair
--  Postgres Internals | Tom Baker
--  Clean Queries      | Meera Nair
--  Indexing Made Easy | Arjun Das
```

"Lost Manuscript" is missing because writer 9 has no row in `writers`. Lena Fischer is missing because she has no books.

## INNER JOIN with WHERE

```sql
DROP TABLE IF EXISTS books CASCADE;
DROP TABLE IF EXISTS writers CASCADE;
CREATE TABLE writers (writer_id INT PRIMARY KEY, writer_name TEXT, country TEXT);
CREATE TABLE books   (book_id INT PRIMARY KEY, title TEXT, writer_id INT);
INSERT INTO writers VALUES (1,'Meera Nair','India'), (2,'Tom Baker','UK'),
                           (3,'Lena Fischer','Germany'), (4,'Arjun Das','India');
INSERT INTO books VALUES (10,'SQL in 30 Days',1), (11,'Postgres Internals',2),
                         (12,'Clean Queries',1), (13,'Indexing Made Easy',4), (14,'Lost Manuscript',9);

SELECT b.title, w.writer_name, w.country
FROM books b
INNER JOIN writers w ON b.writer_id = w.writer_id
WHERE w.country = 'India'
ORDER BY b.title;
-- result:
--        title        | writer_name | country
-- --------------------+-------------+---------
--  Clean Queries      | Meera Nair  | India
--  Indexing Made Easy | Arjun Das   | India
--  SQL in 30 Days     | Meera Nair  | India
```

## Joining three tables (my addition)

Just keep adding `JOIN ... ON ...`.

```sql
DROP TABLE IF EXISTS sales CASCADE;
DROP TABLE IF EXISTS books CASCADE;
DROP TABLE IF EXISTS writers CASCADE;
CREATE TABLE writers (writer_id INT PRIMARY KEY, writer_name TEXT);
CREATE TABLE books   (book_id INT PRIMARY KEY, title TEXT, writer_id INT REFERENCES writers);
CREATE TABLE sales   (sale_id INT PRIMARY KEY, book_id INT REFERENCES books, copies INT);
INSERT INTO writers VALUES (1, 'Meera Nair'), (2, 'Tom Baker');
INSERT INTO books VALUES (10, 'SQL in 30 Days', 1), (11, 'Postgres Internals', 2), (12, 'Clean Queries', 1);
INSERT INTO sales VALUES (1, 10, 5), (2, 10, 3), (3, 11, 4), (4, 12, 2);

SELECT w.writer_name, sum(s.copies) AS copies_sold
FROM writers w
JOIN books b ON b.writer_id = w.writer_id
JOIN sales s ON s.book_id = b.book_id
GROUP BY w.writer_name
ORDER BY copies_sold DESC;
-- result:
--  writer_name | copies_sold
-- -------------+-------------
--  Meera Nair  |          10
--  Tom Baker   |           4
```

**In short:** INNER JOIN = "only pairs that exist on both sides". `JOIN` alone means INNER JOIN.

---

---
← [LEFT JOIN](02-left-join.md) | [Section overview](README.md) · [Quick view](notes.md) | [FULL OUTER JOIN](04-full-outer-join.md) →
