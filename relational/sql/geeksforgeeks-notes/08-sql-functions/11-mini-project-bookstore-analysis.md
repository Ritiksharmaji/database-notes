# Mini project: Bookstore Analysis
> Part of **SQL Functions** (GeeksforGeeks SQL tutorial, section 8). Notes are in my own words.

My own small bookstore database. It uses the functions from this section: string cleaning, date math, numeric rounding, statistics, JSON and regex.

```
bs_customers (customer_id PK, full_name, email, city)
      │ 1
      │
      │ N
bs_orders (order_id PK, customer_id FK, order_date)
      │ 1
      │
      │ N
bs_order_items (order_id FK, book_id FK, qty)   PK = (order_id, book_id)
      │ N
      │
      │ 1
bs_books (book_id PK, title, author, genre, price, published, details jsonb)
```

Every query block below sets up the same data, so each one can run alone.

```sql
DROP TABLE IF EXISTS bs_order_items, bs_orders, bs_books, bs_customers CASCADE;
CREATE TABLE bs_books (book_id int PRIMARY KEY, title text, author text, genre text,
                       price numeric(8,2), published date, details jsonb);
CREATE TABLE bs_customers (customer_id int PRIMARY KEY, full_name text, email text, city text);
CREATE TABLE bs_orders (order_id int PRIMARY KEY, customer_id int REFERENCES bs_customers, order_date date);
CREATE TABLE bs_order_items (order_id int REFERENCES bs_orders, book_id int REFERENCES bs_books,
                             qty int, PRIMARY KEY (order_id, book_id));
INSERT INTO bs_books VALUES
 (1, '  learning sql basics ', 'Asha Rao',   'Tech',    450.00, '2021-06-10', '{"pages":320,"format":"paperback","tags":["sql","beginner"]}'),
 (2, 'The Silent River',       'Ravi Menon', 'Fiction', 299.50, '2019-02-20', '{"pages":210,"format":"ebook","tags":["drama"]}'),
 (3, 'Data at Scale',          'Neha Shah',  'Tech',    899.00, '2024-11-05', '{"pages":540,"format":"hardcover","tags":["sql","big data"]}'),
 (4, 'Monsoon Tales',          'Ravi Menon', 'Fiction', 350.00, '2023-07-15', '{"pages":180,"format":"paperback","tags":["short stories"]}'),
 (5, 'Mind Over Money',        'Karan Gill', 'Finance', 525.75, '2022-01-30', '{"pages":260,"format":"ebook","tags":["investing","beginner"]}');
INSERT INTO bs_customers VALUES
 (1, 'asha patil', 'asha.p@mail.com', 'Pune'), (2, 'RAVI KUMAR', 'ravi.k@mail', 'Delhi'),
 (3, 'Neha Joshi', 'neha.j@mail.com', 'Pune'), (4, 'karan singh', 'karan99@mail.com', 'Mumbai');
INSERT INTO bs_orders VALUES
 (101, 1, '2026-01-05'), (102, 2, '2026-01-18'), (103, 1, '2026-02-02'),
 (104, 3, '2026-02-14'), (105, 4, '2026-03-01'), (106, 3, '2026-03-09');
INSERT INTO bs_order_items VALUES
 (101, 1, 2), (101, 2, 1), (102, 3, 1), (103, 5, 1), (103, 4, 2),
 (104, 1, 1), (104, 3, 1), (105, 2, 3), (106, 5, 2), (106, 1, 1);

-- Q1. Clean book titles and make a short author name (string functions)
SELECT book_id,
       initcap(trim(title))                                      AS clean_title,
       upper(left(author, 1)) || '. ' || split_part(author, ' ', 2) AS short_author
FROM bs_books ORDER BY book_id;
--  book_id |     clean_title     | short_author
-- ---------+---------------------+-------------
--        1 | Learning Sql Basics | A. Rao
--        2 | The Silent River    | R. Menon
--        3 | Data At Scale       | N. Shah
--        4 | Monsoon Tales       | R. Menon
--        5 | Mind Over Money     | K. Gill

-- Q2. Revenue per month (to_char on dates)
SELECT to_char(o.order_date, 'YYYY-MM') AS month,
       sum(i.qty * b.price)             AS revenue
FROM bs_orders o
JOIN bs_order_items i USING (order_id)
JOIN bs_books b       USING (book_id)
GROUP BY 1 ORDER BY 1;
--   month  | revenue
-- ---------+---------
--  2026-01 | 2098.50
--  2026-02 | 2574.75
--  2026-03 | 2400.00

-- Q3. How old is each book on 15 March 2026? (age + EXTRACT)
SELECT trim(title) AS title, published,
       EXTRACT(YEAR FROM age(DATE '2026-03-15', published))::int AS years_old
FROM bs_books ORDER BY published;
--         title        | published  | years_old
-- ---------------------+------------+----------
--  The Silent River    | 2019-02-20 |         7
--  learning sql basics | 2021-06-10 |         4
--  Mind Over Money     | 2022-01-30 |         4
--  Monsoon Tales       | 2023-07-15 |         2
--  Data at Scale       | 2024-11-05 |         1
```

```sql
DROP TABLE IF EXISTS bs_order_items, bs_orders, bs_books, bs_customers CASCADE;
CREATE TABLE bs_books (book_id int PRIMARY KEY, title text, author text, genre text,
                       price numeric(8,2), published date, details jsonb);
CREATE TABLE bs_customers (customer_id int PRIMARY KEY, full_name text, email text, city text);
CREATE TABLE bs_orders (order_id int PRIMARY KEY, customer_id int REFERENCES bs_customers, order_date date);
CREATE TABLE bs_order_items (order_id int REFERENCES bs_orders, book_id int REFERENCES bs_books,
                             qty int, PRIMARY KEY (order_id, book_id));
INSERT INTO bs_books VALUES
 (1, '  learning sql basics ', 'Asha Rao',   'Tech',    450.00, '2021-06-10', '{"pages":320,"format":"paperback","tags":["sql","beginner"]}'),
 (2, 'The Silent River',       'Ravi Menon', 'Fiction', 299.50, '2019-02-20', '{"pages":210,"format":"ebook","tags":["drama"]}'),
 (3, 'Data at Scale',          'Neha Shah',  'Tech',    899.00, '2024-11-05', '{"pages":540,"format":"hardcover","tags":["sql","big data"]}'),
 (4, 'Monsoon Tales',          'Ravi Menon', 'Fiction', 350.00, '2023-07-15', '{"pages":180,"format":"paperback","tags":["short stories"]}'),
 (5, 'Mind Over Money',        'Karan Gill', 'Finance', 525.75, '2022-01-30', '{"pages":260,"format":"ebook","tags":["investing","beginner"]}');
INSERT INTO bs_customers VALUES
 (1, 'asha patil', 'asha.p@mail.com', 'Pune'), (2, 'RAVI KUMAR', 'ravi.k@mail', 'Delhi'),
 (3, 'Neha Joshi', 'neha.j@mail.com', 'Pune'), (4, 'karan singh', 'karan99@mail.com', 'Mumbai');
INSERT INTO bs_orders VALUES
 (101, 1, '2026-01-05'), (102, 2, '2026-01-18'), (103, 1, '2026-02-02'),
 (104, 3, '2026-02-14'), (105, 4, '2026-03-01'), (106, 3, '2026-03-09');
INSERT INTO bs_order_items VALUES
 (101, 1, 2), (101, 2, 1), (102, 3, 1), (103, 5, 1), (103, 4, 2),
 (104, 1, 1), (104, 3, 1), (105, 2, 3), (106, 5, 2), (106, 1, 1);

-- Q4. Price statistics (statistical functions)
SELECT count(*)                      AS books,
       round(avg(price), 2)          AS avg_price,
       min(price)                    AS cheapest,
       max(price)                    AS dearest,
       round(stddev_pop(price), 2)   AS sd,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY price) AS median
FROM bs_books;
--  books | avg_price | cheapest | dearest |   sd   | median
-- -------+-----------+----------+---------+--------+-------
--      5 |    504.85 |   299.50 |  899.00 | 212.11 |    450

-- Q5. Revenue share by genre (round + window SUM)
SELECT b.genre,
       sum(i.qty)                          AS copies,
       round(sum(i.qty * b.price), 2)      AS revenue,
       round(100.0 * sum(i.qty * b.price) / sum(sum(i.qty * b.price)) OVER (), 1) AS pct
FROM bs_order_items i JOIN bs_books b USING (book_id)
GROUP BY b.genre ORDER BY revenue DESC;
--   genre  | copies | revenue | pct
-- ---------+--------+---------+------
--  Tech    |      6 | 3598.00 | 50.9
--  Fiction |      6 | 1898.00 | 26.8
--  Finance |      3 | 1577.25 | 22.3

-- Q6. Beginner books, from the JSON column
SELECT trim(title) AS title, (details->>'pages')::int AS pages, details->>'format' AS format
FROM bs_books
WHERE details @> '{"tags":["beginner"]}'
ORDER BY title;
--         title        | pages |  format
-- ---------------------+-------+-----------
--  learning sql basics |   320 | paperback
--  Mind Over Money     |   260 | ebook
-- (sort order of text follows the database collation; here lowercase 'l' sorts before 'M')

-- Q7. How many books carry each tag (JSON array -> rows)
SELECT tag, count(*) AS books
FROM bs_books, jsonb_array_elements_text(details->'tags') AS tag
GROUP BY tag ORDER BY books DESC, tag;
--       tag      | books
-- ---------------+-------
--  beginner      |     2
--  sql           |     2
--  big data      |     1
--  drama         |     1
--  investing     |     1
--  short stories |     1
```

```sql
DROP TABLE IF EXISTS bs_order_items, bs_orders, bs_books, bs_customers CASCADE;
CREATE TABLE bs_books (book_id int PRIMARY KEY, title text, author text, genre text,
                       price numeric(8,2), published date, details jsonb);
CREATE TABLE bs_customers (customer_id int PRIMARY KEY, full_name text, email text, city text);
CREATE TABLE bs_orders (order_id int PRIMARY KEY, customer_id int REFERENCES bs_customers, order_date date);
CREATE TABLE bs_order_items (order_id int REFERENCES bs_orders, book_id int REFERENCES bs_books,
                             qty int, PRIMARY KEY (order_id, book_id));
INSERT INTO bs_books VALUES
 (1, '  learning sql basics ', 'Asha Rao',   'Tech',    450.00, '2021-06-10', '{"pages":320}'),
 (2, 'The Silent River',       'Ravi Menon', 'Fiction', 299.50, '2019-02-20', '{"pages":210}'),
 (3, 'Data at Scale',          'Neha Shah',  'Tech',    899.00, '2024-11-05', '{"pages":540}'),
 (4, 'Monsoon Tales',          'Ravi Menon', 'Fiction', 350.00, '2023-07-15', '{"pages":180}'),
 (5, 'Mind Over Money',        'Karan Gill', 'Finance', 525.75, '2022-01-30', '{"pages":260}');
INSERT INTO bs_customers VALUES
 (1, 'asha patil', 'asha.p@mail.com', 'Pune'), (2, 'RAVI KUMAR', 'ravi.k@mail', 'Delhi'),
 (3, 'Neha Joshi', 'neha.j@mail.com', 'Pune'), (4, 'karan singh', 'karan99@mail.com', 'Mumbai');
INSERT INTO bs_orders VALUES
 (101, 1, '2026-01-05'), (102, 2, '2026-01-18'), (103, 1, '2026-02-02'),
 (104, 3, '2026-02-14'), (105, 4, '2026-03-01'), (106, 3, '2026-03-09');

-- Q8. Fix name case and flag bad emails (initcap + regex)
SELECT customer_id, initcap(full_name) AS name, email,
       email ~ '^[^@\s]+@[^@\s]+\.[a-z]{2,}$' AS valid_email
FROM bs_customers ORDER BY customer_id;
--  customer_id |    name     |      email       | valid_email
-- -------------+-------------+------------------+------------
--            1 | Asha Patil  | asha.p@mail.com  | t
--            2 | Ravi Kumar  | ravi.k@mail      | f
--            3 | Neha Joshi  | neha.j@mail.com  | t
--            4 | Karan Singh | karan99@mail.com | t

-- Q9. Days between each customer's first and last order (date minus date)
SELECT c.customer_id, initcap(c.full_name) AS name, count(*) AS orders,
       max(o.order_date) - min(o.order_date) AS days_first_to_last,
       max(o.order_date)                     AS last_order
FROM bs_customers c JOIN bs_orders o USING (customer_id)
GROUP BY c.customer_id, c.full_name ORDER BY c.customer_id;
--  customer_id |    name     | orders | days_first_to_last | last_order
-- -------------+-------------+--------+--------------------+-----------
--            1 | Asha Patil  |      2 |                 28 | 2026-02-02
--            2 | Ravi Kumar  |      1 |                  0 | 2026-01-18
--            3 | Neha Joshi  |      2 |                 23 | 2026-03-09
--            4 | Karan Singh |      1 |                  0 | 2026-03-01

-- Q10. Price bands and price rounded up to the next 100 (CASE + ceil)
SELECT trim(title) AS title, price,
       CASE WHEN price < 400 THEN 'budget' WHEN price < 600 THEN 'mid' ELSE 'premium' END AS band,
       ceil(price / 100) * 100 AS rounded_up_100
FROM bs_books ORDER BY price;
--         title        | price  |  band   | rounded_up_100
-- ---------------------+--------+---------+---------------
--  The Silent River    | 299.50 | budget  |            300
--  Monsoon Tales       | 350.00 | budget  |            400
--  learning sql basics | 450.00 | mid     |            500
--  Mind Over Money     | 525.75 | mid     |            600
--  Data at Scale       | 899.00 | premium |            900
```

---
← [Regular Expressions in SQL](10-regular-expressions-in-sql.md) | [Section overview](README.md) · [Quick view](notes.md)
