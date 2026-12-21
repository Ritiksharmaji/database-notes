# EXISTS Operator
> Part of **SQL Operators** (GeeksforGeeks SQL tutorial, section 7). Notes are in my own words.

**EXISTS** checks whether a subquery returns **at least one row**. It returns TRUE or FALSE (never UNKNOWN). It is usually written with a **correlated subquery** — a subquery that refers to the current row of the outer query.

## Syntax
```sql
-- no-run
SELECT column_name(s)
FROM table_name
WHERE EXISTS (SELECT 1 FROM other_table WHERE condition);
```
- **EXISTS** – the boolean check.
- **subquery** – the inner `SELECT`; what it selects does not matter (`SELECT 1` is common), only whether a row exists.
- **condition** – usually links the inner row to the outer row.

```
 for each customer row (outer)
     run the subquery: "is there an order with this customer_id?"
        yes -> keep the customer
        no  -> skip it
```

## Examples
```sql
DROP TABLE IF EXISTS orders, customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, fname text, lname text, website text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, amount int);
INSERT INTO customers VALUES
 (401,'Asha','Rao','abc.com'),(402,'Ravi','Shah','xyz.com'),
 (403,'Neha','Iyer','abc.com'),(404,'Karan','Mehta','pqr.com');
INSERT INTO orders VALUES (1,401,500),(2,403,900),(3,401,200),(4,402,700);

-- basic: customers who placed at least one order
SELECT fname FROM customers AS c
WHERE EXISTS (SELECT 1 FROM orders AS o WHERE o.customer_id = c.customer_id)
ORDER BY customer_id;
--  Asha
--  Ravi
--  Neha

-- 1) EXISTS on the same table: customers whose website is shared with another customer
SELECT c1.* FROM customers AS c1
WHERE EXISTS (SELECT 1 FROM customers AS c2
              WHERE c2.website = c1.website AND c2.customer_id <> c1.customer_id)
ORDER BY customer_id;
--  401 | Asha | Rao  | abc.com
--  403 | Neha | Iyer | abc.com

-- 2) NOT EXISTS: customers with no orders
SELECT lname, fname FROM customers AS c
WHERE NOT EXISTS (SELECT 1 FROM orders AS o WHERE o.customer_id = c.customer_id);
--  Mehta | Karan
```
```sql
DROP TABLE IF EXISTS orders, customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, fname text, lname text, website text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, amount int);
INSERT INTO customers VALUES
 (401,'Asha','Rao','abc.com'),(402,'Ravi','Shah','xyz.com'),
 (403,'Neha','Iyer','abc.com'),(404,'Karan','Mehta','pqr.com');
INSERT INTO orders VALUES (1,401,500),(2,403,900),(3,401,200),(4,402,700);

-- 3) EXISTS in DELETE: remove orders of customers whose website is abc.com
DELETE FROM orders AS o
WHERE EXISTS (SELECT 1 FROM customers AS c
              WHERE c.customer_id = o.customer_id AND c.website = 'abc.com');
SELECT * FROM orders;
--  4 | 402 | 700

-- 4) EXISTS in UPDATE: change the last name of customer 401
UPDATE customers AS c SET lname = 'Rao-Kumar'
WHERE EXISTS (SELECT 1 FROM customers AS c2
              WHERE c2.customer_id = c.customer_id AND c2.customer_id = 401);
SELECT customer_id, fname, lname FROM customers WHERE customer_id = 401;
--  401 | Asha | Rao-Kumar
-- (this subquery only re-checks the same row, so plain WHERE customer_id = 401 does the same job)
```

## EXISTS vs IN (my addition)
| | EXISTS | IN |
|---|---|---|
| Checks | does any matching row exist? | is the value in this list? |
| NULL in subquery | no effect | `NOT IN` breaks (returns nothing) |
| Stops early | yes, at the first match | builds the list |
| Best for | "has related rows" / anti-join with `NOT EXISTS` | short fixed lists |

**In short:** `EXISTS` asks "is there at least one row?"; `NOT EXISTS` is the safe "has none".

---
← [INTERSECT Operator](12-intersect-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [CASE Statement](14-case-statement.md) →
