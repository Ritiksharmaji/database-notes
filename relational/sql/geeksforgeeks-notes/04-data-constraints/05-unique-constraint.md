# UNIQUE Constraint
> Part of **Data Constraints** (GeeksforGeeks SQL tutorial, section 4). Notes are in my own words.

A **UNIQUE** constraint stops **duplicate values** in a column (or in a group of columns). Unlike a primary key, it **allows NULL**.

Key points:
- Works on **one column** or a **combination** of columns.
- A table can have **many** UNIQUE constraints (but only one PK).
- Can be added or removed later with `ALTER TABLE`.
- Most databases build an index behind it; how exactly depends on the database (PostgreSQL always creates a unique index).

## NULL handling
- Only **non-NULL** values must be different.
- **Many NULLs are allowed**, because one NULL is never "equal" to another NULL.
- **(my addition)** SQL Server is the exception: a plain UNIQUE column allows only **one** NULL. PostgreSQL 15+ lets you choose with `UNIQUE NULLS NOT DISTINCT`.

## Syntax
```sql
-- no-run
-- column level
CREATE TABLE table_name (
    col1 data_type UNIQUE,
    col2 data_type
);

-- table level, several columns together
CREATE TABLE table_name (
    col1 data_type,
    col2 data_type,
    UNIQUE (col1, col2)
);
```

## Example A: many NULLs ok, duplicate value not ok
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (
    staff_id INT,
    email    VARCHAR(100) UNIQUE
);

INSERT INTO staff VALUES (1, NULL), (2, NULL), (3, NULL);   -- all accepted
INSERT INTO staff VALUES (4, 'asha@mail.com');

DO $$
BEGIN
    INSERT INTO staff VALUES (5, 'asha@mail.com');
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "staff_email_key"

SELECT count(*) AS total, count(email) AS with_email FROM staff;
--  total | with_email
-- -------+------------
--      4 |          1
```

## Example 1: single-column UNIQUE next to a PK
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name        VARCHAR(40),
    email       VARCHAR(100) UNIQUE,
    country     VARCHAR(30)
);
INSERT INTO customers VALUES (1, 'Ravi', 'ravi@mail.com', 'India'),
                             (2, 'Neha', 'neha@mail.com', 'India');

DO $$
BEGIN
    INSERT INTO customers VALUES (3, 'Ravi K', 'ravi@mail.com', 'UAE');
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "customers_email_key"
```

## Example 2: multi-column UNIQUE
Rule: *a customer may not order the same product twice*. The same product for a different customer is fine.
```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (
    order_id    INT PRIMARY KEY,
    customer_id INT,
    product_id  INT,
    order_date  DATE,
    UNIQUE (customer_id, product_id)
);
INSERT INTO orders VALUES (1, 100, 7, '2026-01-05'),
                          (2, 101, 7, '2026-01-06'),   -- same product, other customer: ok
                          (3, 100, 8, '2026-01-07');   -- same customer, other product: ok

DO $$
BEGIN
    INSERT INTO orders VALUES (4, 100, 7, '2026-02-01');
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "orders_customer_id_product_id_key"
```

## Add, check and drop a UNIQUE constraint (my addition)
The page says it can be added/removed with ALTER TABLE but does not show it.
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (customer_id INT PRIMARY KEY, phone VARCHAR(15));

ALTER TABLE customers ADD CONSTRAINT uq_phone UNIQUE (phone);

-- check which constraints exist
SELECT conname, contype
FROM pg_constraint
WHERE conrelid = 'customers'::regclass
ORDER BY conname;
--      conname     | contype
-- -----------------+---------
--  customers_pkey  | p
--  uq_phone        | u

ALTER TABLE customers DROP CONSTRAINT uq_phone;
INSERT INTO customers VALUES (1, '999'), (2, '999');   -- now allowed
SELECT count(*) FROM customers;
-- result: 2
```

## In short
UNIQUE = no duplicates, NULLs allowed, many per table.

---
← [Composite Key](04-composite-key.md) | [Section overview](README.md) · [Quick view](notes.md) | [Alternate Key](06-alternate-key.md) →
