# INTERSECT Operator
> Part of **SQL Operators** (GeeksforGeeks SQL tutorial, section 7). Notes are in my own words.

**INTERSECT** returns only rows that appear in **both** query results (set intersection, A ∩ B). Duplicates are removed. It is useful to find **overlap** between two tables or two queries.

```
      A                 B
   +-------+       +-------+
   |  1  2 | 3  4  | 5     |      A = {1,2,3,4}, B = {3,4,5}
   +-------+-------+-------+      A INTERSECT B = {3,4}
           (overlap)
```

## Syntax
```sql
-- no-run
SELECT column1, column2 FROM table1 WHERE condition
INTERSECT
SELECT column1, column2 FROM table2 WHERE condition;
```

## Intro example
```sql
DROP TABLE IF EXISTS emp_1, emp_2 CASCADE;
CREATE TABLE emp_1 (name text);
CREATE TABLE emp_2 (name text);
INSERT INTO emp_1 VALUES ('Asha'),('Ravi'),('Neha');
INSERT INTO emp_2 VALUES ('Neha'),('Karan'),('Asha');

SELECT name FROM emp_1
INTERSECT
SELECT name FROM emp_2
ORDER BY name;
--  Asha
--  Neha
```

## Examples with customers and orders
```sql
DROP TABLE IF EXISTS customers, orders CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, first_name text, city text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, amount int);
INSERT INTO customers VALUES
 (1,'Asha','Pune'),(2,'Ravi','Delhi'),(3,'Neha','Mumbai'),(4,'Karan','Pune'),(5,'Kavya','Delhi');
INSERT INTO orders VALUES (101,1,500),(102,3,1200),(103,1,300),(104,5,800);

-- 1) customers who also appear in orders
SELECT customer_id FROM customers
INTERSECT
SELECT customer_id FROM orders
ORDER BY customer_id;
--  1
--  3
--  5

-- 2) with BETWEEN: ids 1..4 that placed orders
SELECT customer_id FROM customers WHERE customer_id BETWEEN 1 AND 4
INTERSECT
SELECT customer_id FROM orders
ORDER BY customer_id;
--  1
--  3

-- 3) with LIKE: first name starts with K and placed an order
SELECT customer_id FROM customers WHERE first_name LIKE 'K%'
INTERSECT
SELECT customer_id FROM orders;
--  5      (Kavya; Karan has no orders)
```

## Notes
- Both `SELECT`s need the **same number of columns** with compatible types.
- On very large tables it can be slow; **indexes** on the compared columns help.
- **NULLs are treated as equal** here (a NULL in both sides appears once in the result).
- If a database has no `INTERSECT` (older MySQL before 8.0.31), use an **INNER JOIN** (my addition: add `DISTINCT`, because a join can repeat rows).

```sql
DROP TABLE IF EXISTS customers, orders CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, first_name text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int);
INSERT INTO customers VALUES (1,'Asha'),(2,'Ravi'),(3,'Neha');
INSERT INTO orders VALUES (101,1),(102,3),(103,1);

-- INTERSECT alternative with a join
SELECT DISTINCT c.customer_id
FROM customers AS c
JOIN orders AS o ON o.customer_id = c.customer_id
ORDER BY c.customer_id;
--  1
--  3

-- NULLs match each other in INTERSECT
SELECT NULL::int AS v INTERSECT SELECT NULL::int;
--  (one row containing NULL)
```

**In short:** INTERSECT = rows present in both results.

---
← [ALL and ANY Operators](11-all-and-any-operators.md) | [Section overview](README.md) · [Quick view](notes.md) | [EXISTS Operator](13-exists-operator.md) →
