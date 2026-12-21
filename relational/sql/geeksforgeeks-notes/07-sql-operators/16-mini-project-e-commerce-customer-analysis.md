# Mini project: E-Commerce Customer Analysis
> Part of **SQL Operators** (GeeksforGeeks SQL tutorial, section 7). Notes are in my own words.

My own small online-shop schema. Goal: use this section's operators (`CASE`, `IN`, `BETWEEN`, `LIKE`, `IS NULL`, `EXISTS`, `ALL`, `UNION`, `INTERSECT`, `EXCEPT`, `<>`) to understand customers.

```
 customers (customer_id PK, name, city, signup_date, referral_code NULL)
     |1
     +----< orders (order_id PK, customer_id FK, order_date, status, amount)
                    status: delivered | cancelled | returned
```

```sql
DROP TABLE IF EXISTS orders, customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, name text, city text,
                        signup_date date, referral_code text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int REFERENCES customers,
                     order_date date, status text, amount int);
INSERT INTO customers VALUES
 (1,'Asha','Pune','2024-01-05','REF10'),(2,'Ravi','Delhi','2024-02-11',NULL),
 (3,'Neha','Mumbai','2024-03-20','REF22'),(4,'Karan','Pune','2024-04-02',NULL),
 (5,'Meera','Delhi','2024-05-15','REF10'),(6,'Arjun','Bengaluru','2024-06-01',NULL);
INSERT INTO orders VALUES
 (1001,1,'2024-06-02','delivered',2500),(1002,1,'2024-06-20','delivered',1200),
 (1003,2,'2024-06-05','cancelled',800), (1004,3,'2024-06-07','delivered',5400),
 (1005,3,'2024-07-01','returned',1500), (1006,3,'2024-07-15','delivered',3200),
 (1007,5,'2024-07-03','delivered',600), (1008,2,'2024-07-18','delivered',950);

-- Q1. Segment customers by delivered spend (CASE + LEFT JOIN)
SELECT c.name,
       COALESCE(SUM(CASE WHEN o.status = 'delivered' THEN o.amount END), 0) AS spend,
       CASE
           WHEN COALESCE(SUM(CASE WHEN o.status = 'delivered' THEN o.amount END), 0) >= 5000 THEN 'Gold'
           WHEN COALESCE(SUM(CASE WHEN o.status = 'delivered' THEN o.amount END), 0) >= 1000 THEN 'Silver'
           WHEN COALESCE(SUM(CASE WHEN o.status = 'delivered' THEN o.amount END), 0) > 0 THEN 'Bronze'
           ELSE 'Inactive'
       END AS segment
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.customer_id
GROUP BY c.customer_id, c.name
ORDER BY spend DESC, c.name;
--  Neha  | 8600 | Gold
--  Asha  | 3700 | Silver
--  Ravi  |  950 | Bronze
--  Meera |  600 | Bronze
--  Arjun |    0 | Inactive
--  Karan |    0 | Inactive

-- Q2. Customers who never ordered (NOT EXISTS)
SELECT name FROM customers AS c
WHERE NOT EXISTS (SELECT 1 FROM orders AS o WHERE o.customer_id = c.customer_id)
ORDER BY name;
--  Arjun
--  Karan

-- Q3. Mid-size orders in June 2024 (BETWEEN on dates and on amounts)
SELECT order_id, order_date, amount FROM orders
WHERE order_date BETWEEN '2024-06-01' AND '2024-06-30'
  AND amount BETWEEN 1000 AND 3000
ORDER BY order_id;
--  1001 | 2024-06-02 | 2500
--  1002 | 2024-06-20 | 1200

-- Q4. Pune or Delhi customers who joined without a referral (IN + IS NULL)
SELECT name, city FROM customers
WHERE city IN ('Pune', 'Delhi') AND referral_code IS NULL
ORDER BY name;
--  Karan | Pune
--  Ravi  | Delhi

-- Q5. Customers who had BOTH a delivered order AND a problem order (INTERSECT)
SELECT customer_id FROM orders WHERE status = 'delivered'
INTERSECT
SELECT customer_id FROM orders WHERE status IN ('cancelled', 'returned')
ORDER BY customer_id;
--  2      (Ravi)
--  3      (Neha)

-- Q6. Customers who ordered and never had a problem (EXCEPT)
SELECT customer_id FROM orders
EXCEPT
SELECT customer_id FROM orders WHERE status <> 'delivered'
ORDER BY customer_id;
--  1      (Asha)
--  5      (Meera)

-- Q7. Orders bigger than EVERY order placed by a Delhi customer (> ALL)
SELECT order_id, amount FROM orders
WHERE amount > ALL (SELECT o.amount FROM orders AS o
                    JOIN customers AS c ON c.customer_id = o.customer_id
                    WHERE c.city = 'Delhi')
ORDER BY order_id;
-- Delhi amounts: 800, 950, 600 -> must be > 950
--  1001 | 2500
--  1002 | 1200
--  1004 | 5400
--  1005 | 1500
--  1006 | 3200

-- Q8. Marketing list: REF1x referrals OR anyone with an order of 5000+ (LIKE + UNION)
SELECT name FROM customers WHERE referral_code LIKE 'REF1%'
UNION
SELECT c.name FROM customers AS c
WHERE EXISTS (SELECT 1 FROM orders AS o WHERE o.customer_id = c.customer_id AND o.amount >= 5000)
ORDER BY name;
--  Asha
--  Meera
--  Neha

-- Q9. Problem rate per city (CASE inside aggregates)
SELECT c.city,
       COUNT(*) AS orders,
       SUM(CASE WHEN o.status <> 'delivered' THEN 1 ELSE 0 END) AS problems,
       ROUND(100.0 * SUM(CASE WHEN o.status <> 'delivered' THEN 1 ELSE 0 END) / COUNT(*), 2) AS problem_pct
FROM orders AS o
JOIN customers AS c ON c.customer_id = o.customer_id
GROUP BY c.city
ORDER BY problem_pct DESC, c.city;
--  Delhi  | 3 | 1 | 33.33
--  Mumbai | 3 | 1 | 33.33
--  Pune   | 2 | 0 |  0.00
```

What I practised: `CASE` for segments and rates (Q1, Q9), `NOT EXISTS` for "never did X" (Q2), set operators to compare groups of customers (Q5, Q6, Q8), and `> ALL` against a subquery (Q7).

---
← [NULL traps (my addition)](15-null-traps.md) | [Section overview](README.md) · [Quick view](notes.md)
