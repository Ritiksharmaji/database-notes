# Strategies for Schema Design
> Part of **Relational Model and Functional Dependencies** (GeeksforGeeks DBMS tutorial, section 3). Notes are in my own words.

**Schema design** = planning how tables, columns, relationships and rules are organised, so the database is **robust, scalable and efficient**.

## Design strategies
| Strategy | Idea | Example (college system) |
|---|---|---|
| **Top-down** | start with a high-level view, refine step by step | start with `Person`, `Course`; add attributes; split `Person` into `Student`, `Teacher` (specialization) |
| **Bottom-up** | start with basic pieces (attributes), build up | group roll_no, name into `Student`; emp_no, name into `Teacher`; then generalize both into `Person` |
| **Inside-out** | a kind of bottom-up: start with the **most central** concepts and grow outward | start with `Student`, then add `Course`, `Enrolment`, `Fee`, `Hostel` around it |
| **Mixed** | split requirements top-down into parts, design each part bottom-up, then **merge** the part-schemas | academics team and hostel team design separately, then integrate |

## Steps to create a database
1. **Define purpose and scope** – what data, how it is used, which queries will run.
2. **Normalize** – organise into tables to cut redundancy, protect integrity, avoid anomalies.
3. **Choose data types carefully** – numbers for calculations, DATE/TIMESTAMP for dates and sorting.
4. **Set up relationships** – foreign keys link related rows and keep tables consistent.
5. **Apply constraints** – uniqueness, valid values, etc.
6. **Optimize for performance** – indexes, partitioning, right data types.
7. Good design needs you to understand the **data**, its **use** and **best practices**.

## Design techniques compared
| Technique | Advantages | Disadvantages |
|---|---|---|
| **Normalization** | less redundancy, better consistency, fewer anomalies, fewer updates needed | more tables, more joins, can be slower |
| **Denormalization** | fewer joins, simpler reads, often faster queries | risk of inconsistent data, more storage |
| **Vertical partitioning** (split **columns**) | less disk I/O (read only needed columns), simpler tables | more tables; queries needing many columns get slower |
| **Horizontal partitioning** (split **rows**) | less data scanned, big tables easier to manage, scales better | more complex schema; queries across partitions slower |

```
Vertical partitioning                    Horizontal partitioning
student(roll, name, city, photo, bio)    orders (all years)
   -> student_core(roll, name, city)        -> orders_2025  (rows of 2025)
   -> student_media(roll, photo, bio)       -> orders_2026  (rows of 2026)
```

```sql
-- (my addition) horizontal partitioning in PostgreSQL by year
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (
  order_id   INT,
  order_date DATE NOT NULL,
  amount     NUMERIC(8,2)
) PARTITION BY RANGE (order_date);
CREATE TABLE orders_2025 PARTITION OF orders FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
CREATE TABLE orders_2026 PARTITION OF orders FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');
INSERT INTO orders VALUES (1, '2025-05-10', 500), (2, '2026-02-01', 750), (3, '2026-08-15', 250);
SELECT tableoid::regclass AS partition, COUNT(*) AS rows
FROM orders GROUP BY 1 ORDER BY 1;
-- partition   | rows
-- orders_2025 |    1
-- orders_2026 |    2
```

## Constraints used in design
| Constraint | Guarantees | Example |
|---|---|---|
| **PRIMARY KEY** | every row is uniquely identifiable | unique student id |
| **FOREIGN KEY** | value must exist in another table | an order item must point to a real order |
| **UNIQUE** | no duplicate values | one account per email |
| **NOT NULL** | value must be given | every employee has a last name |
| **CHECK** | value meets a condition | age at least 18 |
| **DEFAULT** | value used when none is given | new order status = 'PLACED' |

```sql
-- All six constraints together
DROP TABLE IF EXISTS order_item CASCADE;
DROP TABLE IF EXISTS customer_order CASCADE;
DROP TABLE IF EXISTS customer CASCADE;
CREATE TABLE customer (
  cust_id   INT PRIMARY KEY,                          -- PRIMARY KEY
  email     VARCHAR(50) UNIQUE NOT NULL,              -- UNIQUE + NOT NULL
  last_name VARCHAR(30) NOT NULL,
  age       INT CHECK (age >= 18)                     -- CHECK
);
CREATE TABLE customer_order (
  order_id INT PRIMARY KEY,
  cust_id  INT NOT NULL REFERENCES customer(cust_id), -- FOREIGN KEY
  status   VARCHAR(15) NOT NULL DEFAULT 'PLACED'      -- DEFAULT
);
CREATE TABLE order_item (
  order_id INT REFERENCES customer_order(order_id),
  item     VARCHAR(30),
  qty      INT CHECK (qty > 0),
  PRIMARY KEY (order_id, item)
);
INSERT INTO customer VALUES (1, 'asha@mail.com', 'Patil', 24);
INSERT INTO customer_order (order_id, cust_id) VALUES (5001, 1);   -- status not given
INSERT INTO order_item VALUES (5001, 'Notebook', 3);
SELECT o.order_id, c.last_name, o.status, i.item, i.qty
FROM customer_order o
JOIN customer c ON c.cust_id = o.cust_id
JOIN order_item i ON i.order_id = o.order_id;
-- order_id | last_name | status | item     | qty
--     5001 | Patil     | PLACED | Notebook |   3
```

```sql
-- no-run (each fails against the tables above)
INSERT INTO customer VALUES (2, 'ravi@mail.com', 'Shah', 15);
-- ERROR:  new row for relation "customer" violates check constraint "customer_age_check"
INSERT INTO customer VALUES (3, 'asha@mail.com', 'Rao', 30);
-- ERROR:  duplicate key value violates unique constraint "customer_email_key"
INSERT INTO customer_order (order_id, cust_id) VALUES (5002, 99);
-- ERROR:  insert or update on table "customer_order" violates foreign key constraint "customer_order_cust_id_fkey"
```

**In short:** pick a strategy (top-down, bottom-up, inside-out, mixed), follow the 6 steps, balance normalization vs speed, and enforce rules with constraints.

---
← [Mapping from ER Model to Relational Model](08-mapping-from-er-model-to-relational-model.md) | [Section overview](README.md) · [Quick view](notes.md) | [Schema Integration](10-schema-integration.md) →
