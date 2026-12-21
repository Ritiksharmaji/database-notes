# SQL UPDATE with JOIN
> Part of **SQL Joins** (GeeksforGeeks SQL tutorial, section 9). Notes are in my own words.

Sometimes the new value for a row lives in **another table**. "UPDATE with JOIN" changes rows of one table using matching rows from another — for syncing data, fixing values, or applying rates.

The page shows the **SQL Server** form. Each database writes it differently:

```sql
-- no-run
-- SQL Server (T-SQL)
UPDATE e
SET    salary = e.salary + d.bonus
FROM   employee AS e
JOIN   department AS d ON e.dept_id = d.dept_id;

-- general T-SQL shape
UPDATE target
SET    target.col = source.col
FROM   target
INNER JOIN source ON target.id = source.id
WHERE  condition;

-- MySQL
UPDATE employee e
JOIN   department d ON e.dept_id = d.dept_id
SET    e.salary = e.salary + d.bonus;
```

Parts:
| Part | Meaning |
|---|---|
| target table | the table being changed |
| source table | holds the new values |
| `SET` | which columns change |
| `INNER JOIN ... ON` | which rows match (only matched rows change) |
| `WHERE` | optional extra limit |

## PostgreSQL: `UPDATE ... FROM`
Postgres puts the **source** in `FROM` and the join condition in `WHERE`. Do **not** repeat the target table in FROM (that would make a cross join with itself).
```sql
DROP TABLE IF EXISTS emp, dept CASCADE;
CREATE TABLE dept (dept_id int PRIMARY KEY, dept_name text, bonus int);
CREATE TABLE emp (emp_id int PRIMARY KEY, name text, dept_id int, salary int);
INSERT INTO dept VALUES (10,'Sales',5000), (20,'IT',8000), (30,'HR',3000);
INSERT INTO emp VALUES (1,'Asha',10,50000), (2,'Ravi',20,60000), (3,'Neha',20,65000), (4,'Karan',NULL,40000);

UPDATE emp e
SET    salary = e.salary + d.bonus
FROM   dept d
WHERE  e.dept_id = d.dept_id;

SELECT emp_id, name, salary FROM emp ORDER BY emp_id;
--  emp_id | name  | salary
-- --------+-------+--------
--       1 | Asha  |  55000
--       2 | Ravi  |  68000
--       3 | Neha  |  73000
--       4 | Karan |  40000      <- no department, not touched
```

## Update two columns, only for some rows
```sql
DROP TABLE IF EXISTS products, price_list CASCADE;
CREATE TABLE products (code int PRIMARY KEY, price int, stock int);
CREATE TABLE price_list (code int PRIMARY KEY, price int, stock int);
INSERT INTO products VALUES (11,100,5), (21,200,8), (31,300,2), (41,400,9);
INSERT INTO price_list VALUES (11,110,50), (21,220,80), (31,330,20);

UPDATE products p
SET    price = pl.price,
       stock = pl.stock
FROM   price_list pl
WHERE  p.code = pl.code
  AND  p.code IN (21, 31);

SELECT * FROM products ORDER BY code;
--  code | price | stock
-- ------+-------+-------
--    11 |   100 |     5      <- matches but not in (21, 31)
--    21 |   220 |    80
--    31 |   330 |    20
--    41 |   400 |     9      <- no match
```

## UPDATE with LEFT JOIN (default for "no match")
SQL Server can write `UPDATE ... FROM t1 LEFT JOIN t2 ... SET col = ISNULL(t2.col, 0)`, so rows **without** a match also change (to a default).
```sql
-- no-run
-- SQL Server
UPDATE p
SET    p.price = ISNULL(pl.price, 0)
FROM   products p
LEFT JOIN price_list pl ON p.code = pl.code;
```
In Postgres the target cannot be the left side of an outer join in `UPDATE ... FROM`. Two easy ways:
```sql
DROP TABLE IF EXISTS products, price_list CASCADE;
CREATE TABLE products (code int PRIMARY KEY, price int, stock int);
CREATE TABLE price_list (code int PRIMARY KEY, price int, stock int);
INSERT INTO products VALUES (11,100,5), (21,200,8), (31,300,2), (41,400,9);
INSERT INTO price_list VALUES (11,110,50), (21,220,80), (31,330,20);

-- Way 1: correlated subquery + coalesce (ISNULL -> coalesce)
UPDATE products p
SET price = coalesce((SELECT pl.price FROM price_list pl WHERE pl.code = p.code), 0);

SELECT code, price FROM products ORDER BY code;
--  code | price
-- ------+-------
--    11 |   110
--    21 |   220
--    31 |   330
--    41 |     0      <- no match -> default 0
```
```sql
DROP TABLE IF EXISTS products, price_list CASCADE;
CREATE TABLE products (code int PRIMARY KEY, price int, stock int);
CREATE TABLE price_list (code int PRIMARY KEY, price int, stock int);
INSERT INTO products VALUES (11,100,5), (21,200,8), (31,300,2), (41,400,9);
INSERT INTO price_list VALUES (11,110,50), (21,220,80), (31,330,20);

-- Way 2: do the LEFT JOIN inside FROM and link back by primary key
UPDATE products p
SET    price = coalesce(src.new_price, 0)
FROM  (SELECT p2.code, pl.price AS new_price
       FROM products p2 LEFT JOIN price_list pl ON pl.code = p2.code) AS src
WHERE  src.code = p.code;

SELECT code, price FROM products ORDER BY code;
--  code | price
-- ------+-------
--    11 |   110
--    21 |   220
--    31 |   330
--    41 |     0
```
A RIGHT JOIN can do the same job by swapping the table order, but LEFT JOIN is easier to read.

**Watch out (my addition):** if the source has **two** matching rows for one target row, Postgres picks one of them unpredictably. Make sure the join key is unique in the source.

---
← [SQL Self Join](07-sql-self-join.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL DELETE JOIN](09-sql-delete-join.md) →
