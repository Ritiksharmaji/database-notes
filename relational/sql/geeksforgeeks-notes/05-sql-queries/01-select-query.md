# SELECT Query
> Part of **SQL Queries** (GeeksforGeeks SQL tutorial, section 5). Notes are in my own words.

`SELECT` **reads** data from one or more tables and returns it as a **result set** (rows and columns). It never changes the table.

What `SELECT` can do:
- Return **all columns** with `*`, or **only the columns you name**.
- **Filter** rows with `WHERE` and **sort** them with `ORDER BY`.
- **Group** rows (`GROUP BY`), **filter groups** (`HAVING`) and **combine tables** (`JOIN`).

## Syntax
```sql
-- no-run
SELECT column1, column2, ...
FROM table_name;
```
- `column1, column2` – the columns you want back.
- `table_name` – the table to read from.

Full order of clauses (my addition – the order you must **write** them):
```
SELECT  ->  FROM  ->  WHERE  ->  GROUP BY  ->  HAVING  ->  ORDER BY  ->  LIMIT
```

## Demo table + all eight examples
One block, so every query uses the same data.
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    first_name  VARCHAR(30),
    last_name   VARCHAR(30),
    age         INT,
    country     VARCHAR(30)
);
INSERT INTO customers VALUES
    (1, 'Asha',  'Rao',    21, 'India'),
    (2, 'Ravi',  'Kumar',  34, 'India'),
    (3, 'Neha',  'Gupta',  21, 'Nepal'),
    (4, 'Karan', 'Mehta',  45, 'UAE'),
    (5, 'Meera', 'Iyer',   29, 'India'),
    (6, 'Vikram','Singh',  38, 'Nepal');

-- Intro: two columns
SELECT customer_id, first_name FROM customers WHERE customer_id <= 2;
--  customer_id | first_name
-- -------------+------------
--            1 | Asha
--            2 | Ravi

-- Example 1: specific columns
SELECT first_name, last_name FROM customers WHERE customer_id <= 3;
--  first_name | last_name
-- ------------+-----------
--  Asha       | Rao
--  Ravi       | Kumar
--  Neha       | Gupta

-- Example 2: all columns with *
SELECT * FROM customers WHERE customer_id = 4;
--  customer_id | first_name | last_name | age | country
-- -------------+------------+-----------+-----+---------
--            4 | Karan      | Mehta     |  45 | UAE

-- Example 3: WHERE filters rows
SELECT first_name FROM customers WHERE age = 21;
--  first_name
-- ------------
--  Asha
--  Neha

-- Example 4: GROUP BY + COUNT(*) with an alias
SELECT country, COUNT(*) AS customer_count
FROM customers GROUP BY country ORDER BY country;
--  country | customer_count
-- ---------+----------------
--  India   |              3
--  Nepal   |              2
--  UAE     |              1

-- Example 5: DISTINCT removes repeated values
SELECT DISTINCT country FROM customers ORDER BY country;
--  country
-- ---------
--  India
--  Nepal
--  UAE

-- Example 6: HAVING filters groups (after GROUP BY)
SELECT country, COUNT(*) AS customer_count
FROM customers GROUP BY country
HAVING COUNT(*) >= 2 ORDER BY country;
--  country | customer_count
-- ---------+----------------
--  India   |              3
--  Nepal   |              2

-- Example 7: ORDER BY ... DESC (oldest first)
SELECT first_name, age FROM customers ORDER BY age DESC;
--  first_name | age
-- ------------+-----
--  Karan      |  45
--  Vikram     |  38
--  Ravi       |  34
--  Meera      |  29
--  Asha       |  21
--  Neha       |  21

-- Example 8: LIMIT returns only the first N rows
SELECT customer_id, first_name FROM customers ORDER BY customer_id LIMIT 3;
--  customer_id | first_name
-- -------------+------------
--            1 | Asha
--            2 | Ravi
--            3 | Neha
```

**WHERE vs HAVING:** `WHERE` filters **single rows before** grouping. `HAVING` filters **groups after** grouping, so it can use `COUNT`, `SUM` etc.

## LIMIT in other databases (my addition)
`LIMIT` is not in every database.
```sql
-- no-run
-- SQL Server
SELECT TOP 3 customer_id, first_name FROM customers ORDER BY customer_id;

-- Oracle 12c+ / standard SQL (PostgreSQL also accepts this)
SELECT customer_id, first_name FROM customers ORDER BY customer_id
FETCH FIRST 3 ROWS ONLY;
```

| Database | First 3 rows |
|---|---|
| PostgreSQL / MySQL / SQLite | `LIMIT 3` |
| SQL Server | `SELECT TOP 3 ...` |
| Oracle 12c+ / standard | `FETCH FIRST 3 ROWS ONLY` |

Tip: always use `ORDER BY` with `LIMIT`. Without it, "first 3" has no fixed meaning.

## In short
SELECT reads data: choose columns, filter with WHERE, group with GROUP BY/HAVING, sort with ORDER BY, cut with LIMIT.

---
[Section overview](README.md) · [Quick view](notes.md) | [INSERT INTO Statement](02-insert-into-statement.md) →
