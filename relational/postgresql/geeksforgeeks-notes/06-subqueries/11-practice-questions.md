# Practice questions
> Part of **Subqueries** (GeeksforGeeks PostgreSQL tutorial, section 6). Notes are in my own words.

**1.** Find products priced higher than **every** product in the 'Stationery' category, in two different ways.
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS products CASCADE;
CREATE TABLE products (product_id int PRIMARY KEY, name text, category text, price int);
INSERT INTO products VALUES
  (1, 'Pen', 'Stationery', 20), (2, 'Notebook', 'Stationery', 60),
  (3, 'Lamp', 'Home', 900), (4, 'Mug', 'Home', 50);

SELECT name FROM products
WHERE price > ALL (SELECT price FROM products WHERE category = 'Stationery')
ORDER BY product_id;
--  name
-- ------
--  Lamp

SELECT name FROM products
WHERE price > (SELECT MAX(price) FROM products WHERE category = 'Stationery')
ORDER BY product_id;
--  name
-- ------
--  Lamp
```
Both give Lamp. They differ only when the category has **no** products: `> ALL (empty)` is TRUE (every product returned), `> (SELECT MAX ...)` is `> NULL` (nothing returned).
</details>

**2.** `SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders);` returns nothing, even though some customers clearly have no orders. What is the likely cause and the fix?
<details><summary>Answer</summary>

`orders.customer_id` contains at least one **NULL**. `id NOT IN (..., NULL)` is never TRUE, so no row passes. Fix with `NOT EXISTS`:

```sql
DROP TABLE IF EXISTS customers CASCADE;
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE customers (id int PRIMARY KEY, name text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int);
INSERT INTO customers VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha');
INSERT INTO orders VALUES (10, 1), (11, NULL);

SELECT name FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)
ORDER BY id;
--  name
-- ------
--  Ravi
--  Neha
```
(Or add `WHERE customer_id IS NOT NULL` inside the NOT IN subquery.)
</details>

**3.** Is this subquery correlated? `SELECT name FROM employees WHERE dept_id IN (SELECT dept_id FROM departments WHERE location = 'Pune');`
<details><summary>Answer</summary>

No. The inner query uses only `departments` columns and can run on its own, once. It is a **multi-row, non-correlated** subquery. It would be correlated only if it referred to an outer column such as `employees.salary`.
</details>

**4.** Write "the latest 2 orders of each customer" in Postgres.
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS customers CASCADE;
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, name text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, ordered_on date);
INSERT INTO customers VALUES (1, 'Asha'), (2, 'Ravi');
INSERT INTO orders VALUES
  (1, 1, '2026-01-01'), (2, 1, '2026-02-01'), (3, 1, '2026-03-01'),
  (4, 2, '2026-01-15');

SELECT c.name, o.order_id, o.ordered_on
FROM customers c
CROSS JOIN LATERAL (
  SELECT order_id, ordered_on FROM orders
  WHERE orders.customer_id = c.customer_id
  ORDER BY ordered_on DESC LIMIT 2
) AS o
ORDER BY c.name, o.ordered_on DESC;
--  name | order_id | ordered_on
-- ------+----------+------------
--  Asha |        3 | 2026-03-01
--  Asha |        2 | 2026-02-01
--  Ravi |        4 | 2026-01-15
```
`LATERAL` lets the subquery use `c.customer_id`, and `LIMIT 2` picks two rows per customer.
</details>

---
← [Mini project: Online course platform](10-mini-project-online-course-platform.md) | [Section overview](README.md) · [Quick view](notes.md)
