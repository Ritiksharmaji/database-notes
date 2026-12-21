# Alternate Key
> Part of **Data Constraints** (GeeksforGeeks SQL tutorial, section 4). Notes are in my own words.

First, a **candidate key** is any column (or minimal set of columns) that **could** uniquely identify a row. A table may have several.

- One candidate key is **chosen** as the **primary key**.
- Every other candidate key is an **alternate key**.
- In SQL there is no `ALTERNATE KEY` keyword. You **make** an alternate key with `UNIQUE` (usually plus `NOT NULL`).

```
            Candidate keys of bank_customer
     +---------------+---------------+---------------+
     | customer_id   | email         | pan_no        |
     +---------------+---------------+---------------+
            |                |               |
       chosen as PK          +------ not chosen ------+
            |                          |
       PRIMARY KEY              ALTERNATE KEYS (UNIQUE)
```

Choosing which candidate becomes the PK is a **design decision** (usually the short, stable, never-changing one).

## Syntax
```sql
-- no-run
CREATE TABLE table_name (
    col1 data_type PRIMARY KEY,   -- primary key
    col2 data_type UNIQUE,        -- alternate key
    col3 data_type UNIQUE,        -- alternate key
    col4 data_type
);
```

## Example 1: one PK and two alternate keys
```sql
DROP TABLE IF EXISTS bank_customer CASCADE;
CREATE TABLE bank_customer (
    customer_id INT PRIMARY KEY,
    full_name   VARCHAR(50) NOT NULL,
    email       VARCHAR(100) UNIQUE,      -- alternate key
    pan_no      CHAR(10)     UNIQUE,      -- alternate key
    city        VARCHAR(30)
);
INSERT INTO bank_customer VALUES
    (1, 'Asha Rao',   'asha@mail.com', 'ABCDE1234F', 'Pune'),
    (2, 'Karan Shah', 'karan@mail.com','PQRSX5678K', 'Surat');

-- any of the three keys finds exactly one row
SELECT customer_id, full_name FROM bank_customer WHERE pan_no = 'PQRSX5678K';
--  customer_id | full_name
-- -------------+------------
--            2 | Karan Shah
```

## Example 2: alternate keys in related tables
```sql
DROP TABLE IF EXISTS orders, product CASCADE;
CREATE TABLE product (
    product_id   INT PRIMARY KEY,
    product_code VARCHAR(10) UNIQUE NOT NULL,   -- alternate key
    name         VARCHAR(40)
);
CREATE TABLE orders (
    order_id     INT PRIMARY KEY,
    order_number VARCHAR(12) UNIQUE NOT NULL,   -- alternate key
    product_id   INT REFERENCES product (product_id)
);
INSERT INTO product VALUES (1, 'KB-01', 'Keyboard'), (2, 'MS-02', 'Mouse');
INSERT INTO orders  VALUES (900, 'ORD-2026-01', 1), (901, 'ORD-2026-02', 2);

SELECT o.order_number, p.product_code, p.name
FROM orders o JOIN product p USING (product_id)
ORDER BY o.order_number;
--  order_number | product_code |   name
-- --------------+--------------+----------
--  ORD-2026-01  | KB-01        | Keyboard
--  ORD-2026-02  | MS-02        | Mouse
```

## Primary key vs alternate key
| Point | Primary key | Alternate key |
|---|---|---|
| Unique? | yes | yes |
| NULL allowed? | no | yes (unless you add NOT NULL) |
| Role | the main id of the row | a second way to find the row |
| Comes from | the chosen candidate key | the candidate keys not chosen |
| How many per table | exactly one | zero, one or many |
| SQL keyword | `PRIMARY KEY` | `UNIQUE` |

## In short
Candidate keys = all possible ids. Primary = the one you picked. Alternate = the rest, enforced with UNIQUE.

---
← [UNIQUE Constraint](05-unique-constraint.md) | [Section overview](README.md) · [Quick view](notes.md) | [CHECK Constraint](07-check-constraint.md) →
