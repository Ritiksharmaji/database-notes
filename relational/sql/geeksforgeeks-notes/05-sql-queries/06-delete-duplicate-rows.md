# Delete Duplicate Rows
> Part of **SQL Queries** (GeeksforGeeks SQL tutorial, section 5). Notes are in my own words.

**Duplicate rows** are rows that repeat the same data. They usually come from **import mistakes** or a **missing constraint** (no UNIQUE / PK on the right columns).

Why they hurt:
- **wrong results** (counts and sums too high),
- **wasted storage**,
- **slower queries**.

Useful tools: `COUNT()` with `GROUP BY`, and the window function `ROW_NUMBER()`.

In the examples, a "duplicate" means: **same `first_name` and same `country`**. We **keep the row with the smallest `customer_id`** and delete the others.

## Step 1: find the duplicates
```sql
DROP TABLE IF EXISTS customer CASCADE;
CREATE TABLE customer (customer_id INT PRIMARY KEY, first_name VARCHAR(30), country VARCHAR(30));
INSERT INTO customer VALUES
    (1, 'Asha', 'India'), (2, 'Ravi', 'India'), (3, 'Asha', 'India'),
    (4, 'Neha', 'Nepal'), (5, 'Ravi', 'India'), (6, 'Asha', 'India'),
    (7, 'Asha', 'Nepal');

SELECT first_name, country, COUNT(*) AS times
FROM customer
GROUP BY first_name, country
HAVING COUNT(*) > 1
ORDER BY first_name;
--  first_name | country | times
-- ------------+---------+-------
--  Asha       | India   |     3
--  Ravi       | India   |     2
```

Which rows each method keeps:
```
 id | first_name | country   group (Asha, India): ids 1, 3, 6 -> keep 1, delete 3, 6
----+------------+---------  group (Ravi, India): ids 2, 5    -> keep 2, delete 5
  1 | Asha       | India     (Neha, Nepal) and (Asha, Nepal) appear once -> keep
  2 | Ravi       | India
  3 | Asha       | India     <- delete
  4 | Neha       | Nepal
  5 | Ravi       | India     <- delete
  6 | Asha       | India     <- delete
  7 | Asha       | Nepal
```
Every method below should leave ids **1, 2, 4, 7**.

## Method 1: GROUP BY + MIN()
Keep the smallest id of each group; delete every id that is **not** one of those.
```sql
DROP TABLE IF EXISTS customer CASCADE;
CREATE TABLE customer (customer_id INT PRIMARY KEY, first_name VARCHAR(30), country VARCHAR(30));
INSERT INTO customer VALUES
    (1, 'Asha', 'India'), (2, 'Ravi', 'India'), (3, 'Asha', 'India'),
    (4, 'Neha', 'Nepal'), (5, 'Ravi', 'India'), (6, 'Asha', 'India'),
    (7, 'Asha', 'Nepal');

DELETE FROM customer
WHERE customer_id NOT IN (
    SELECT MIN(customer_id)
    FROM customer
    GROUP BY first_name, country
);

SELECT customer_id FROM customer ORDER BY customer_id;
-- result: 1, 2, 4, 7
```
MySQL note: MySQL does not let you read the same table in a subquery of a DELETE (error 1093); there you wrap the subquery in another `SELECT ... FROM (...) AS t`.

## Method 2: ROW_NUMBER()
`ROW_NUMBER()` numbers the rows **inside each group** (1, 2, 3...). Row 1 is the one we keep; any row with number **> 1** is a duplicate.
```sql
DROP TABLE IF EXISTS customer CASCADE;
CREATE TABLE customer (customer_id INT PRIMARY KEY, first_name VARCHAR(30), country VARCHAR(30));
INSERT INTO customer VALUES
    (1, 'Asha', 'India'), (2, 'Ravi', 'India'), (3, 'Asha', 'India'),
    (4, 'Neha', 'Nepal'), (5, 'Ravi', 'India'), (6, 'Asha', 'India'),
    (7, 'Asha', 'Nepal');

-- look first
SELECT customer_id, first_name, country,
       ROW_NUMBER() OVER (PARTITION BY first_name, country ORDER BY customer_id) AS rn
FROM customer
ORDER BY first_name, country, rn;
--  customer_id | first_name | country | rn
-- -------------+------------+---------+----
--            1 | Asha       | India   |  1
--            3 | Asha       | India   |  2
--            6 | Asha       | India   |  3
--            7 | Asha       | Nepal   |  1
--            4 | Neha       | Nepal   |  1
--            2 | Ravi       | India   |  1
--            5 | Ravi       | India   |  2

-- then delete rn > 1
DELETE FROM customer
WHERE customer_id IN (
    SELECT customer_id
    FROM (SELECT customer_id,
                 ROW_NUMBER() OVER (PARTITION BY first_name, country ORDER BY customer_id) AS rn
          FROM customer) AS numbered
    WHERE rn > 1
);

SELECT customer_id FROM customer ORDER BY customer_id;
-- result: 1, 2, 4, 7
```

## Method 3: CTE (Common Table Expression)
Same idea, but the "find duplicates" part is given a name with `WITH`, which reads more clearly.
```sql
DROP TABLE IF EXISTS customer CASCADE;
CREATE TABLE customer (customer_id INT PRIMARY KEY, first_name VARCHAR(30), country VARCHAR(30));
INSERT INTO customer VALUES
    (1, 'Asha', 'India'), (2, 'Ravi', 'India'), (3, 'Asha', 'India'),
    (4, 'Neha', 'Nepal'), (5, 'Ravi', 'India'), (6, 'Asha', 'India'),
    (7, 'Asha', 'Nepal');

WITH duplicate_rows AS (
    SELECT customer_id,
           ROW_NUMBER() OVER (PARTITION BY first_name, country ORDER BY customer_id) AS rn
    FROM customer
)
DELETE FROM customer
WHERE customer_id IN (SELECT customer_id FROM duplicate_rows WHERE rn > 1)
RETURNING customer_id AS deleted_id;
--  deleted_id
-- ------------
--           3
--           5
--           6
```
SQL Server lets you delete **through** the CTE directly (`WITH d AS (...) DELETE FROM d WHERE rn > 1;`). PostgreSQL does not, so we join back by id as above.

## Method 4: temporary table (keep one row per group)
1. Copy one row per group into a temp table.
2. Empty the original table.
3. Copy the rows back.
```sql
-- no-run
-- MySQL style
DROP TEMPORARY TABLE IF EXISTS unique_customers;
CREATE TEMPORARY TABLE unique_customers AS
SELECT MIN(customer_id) AS customer_id, first_name, country
FROM customer GROUP BY first_name, country;
```
PostgreSQL version (no `TEMPORARY` in `DROP`):
```sql
DROP TABLE IF EXISTS customer CASCADE;
CREATE TABLE customer (customer_id INT PRIMARY KEY, first_name VARCHAR(30), country VARCHAR(30));
INSERT INTO customer VALUES
    (1, 'Asha', 'India'), (2, 'Ravi', 'India'), (3, 'Asha', 'India'),
    (4, 'Neha', 'Nepal'), (5, 'Ravi', 'India'), (6, 'Asha', 'India'),
    (7, 'Asha', 'Nepal');

DROP TABLE IF EXISTS unique_customers;
CREATE TEMPORARY TABLE unique_customers AS
SELECT MIN(customer_id) AS customer_id, first_name, country
FROM customer
GROUP BY first_name, country;

TRUNCATE customer;
INSERT INTO customer SELECT * FROM unique_customers;
DROP TABLE unique_customers;

SELECT customer_id FROM customer ORDER BY customer_id;
-- result: 1, 2, 4, 7
```

## Method 5: DISTINCT + INSERT INTO (fully identical rows)
When the rows are **completely identical** (no id column to tell them apart), `SELECT DISTINCT` builds the clean set.
```sql
DROP TABLE IF EXISTS visit CASCADE;
CREATE TABLE visit (first_name VARCHAR(30), country VARCHAR(30));
INSERT INTO visit VALUES ('Asha','India'), ('Asha','India'), ('Ravi','India'),
                         ('Ravi','India'), ('Ravi','India'), ('Neha','Nepal');

DROP TABLE IF EXISTS visit_clean;
CREATE TEMPORARY TABLE visit_clean AS SELECT DISTINCT * FROM visit;
TRUNCATE visit;
INSERT INTO visit SELECT * FROM visit_clean;

SELECT * FROM visit ORDER BY first_name;
--  first_name | country
-- ------------+---------
--  Asha       | India
--  Neha       | Nepal
--  Ravi       | India
```

## Bonus: PostgreSQL `ctid` (my addition)
Every PostgreSQL row has a hidden physical address `ctid`, so you can remove identical rows **without** an id and without a temp table.
```sql
DROP TABLE IF EXISTS visit CASCADE;
CREATE TABLE visit (first_name VARCHAR(30), country VARCHAR(30));
INSERT INTO visit VALUES ('Asha','India'), ('Asha','India'), ('Ravi','India'), ('Ravi','India');

DELETE FROM visit a
USING visit b
WHERE a.ctid > b.ctid
  AND a.first_name = b.first_name
  AND a.country    = b.country;

SELECT count(*) FROM visit;
-- result: 2
```
After cleaning, add a `UNIQUE (first_name, country)` constraint so duplicates cannot come back.

## Benefits of removing duplicates
- **Data integrity** – reports and counts are correct.
- **Performance** – less data to scan.
- **Storage** – space is freed.

## In short
Find duplicates with `GROUP BY ... HAVING COUNT(*) > 1`; keep one per group (MIN id or ROW_NUMBER = 1) and delete the rest; then add a UNIQUE constraint.

---
← [DELETE Statement](05-delete-statement.md) | [Section overview](README.md) · [Quick view](notes.md) | [Dynamic SQL](07-dynamic-sql.md) →
