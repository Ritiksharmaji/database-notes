# CHECK Constraint
> Part of **Constraints** (GeeksforGeeks PostgreSQL tutorial, section 9). Notes are in my own words.


A **CHECK** constraint holds a **boolean condition**. A row is accepted only if the condition is **true** (or **NULL**, see below). It can be on **one column** or on the **whole table** (using several columns).

Why use it:
- Stops bad values (negative price, age 300) at the database level.
- Keeps data correct even if an app has a bug.
- Works for a single column or across columns of the same row.

## Syntax

```sql
-- no-run
-- syntax template: column-level, inside CREATE TABLE
CREATE TABLE table_name (
    column_name data_type CHECK (condition)
);

-- table-level, can use several columns
CREATE TABLE table_name (
    col_a data_type,
    col_b data_type,
    CONSTRAINT constraint_name CHECK (condition on col_a and col_b)
);

-- add later
ALTER TABLE table_name
ADD CONSTRAINT constraint_name CHECK (condition);
```

## Example setup: a canteen items table

```sql
DROP TABLE IF EXISTS canteen_items CASCADE;

CREATE TABLE canteen_items (
    item_id   INT,
    item_name VARCHAR(50),
    price     NUMERIC CHECK (price > 0),
    stock     INT     CHECK (stock >= 0)
);

INSERT INTO canteen_items VALUES
    (1, 'Samosa',      15, 40),
    (2, 'Tea',         10, 100),
    (3, 'Sandwich',    35, 20),
    (4, 'Cold coffee', 45, 12),
    (5, 'Poha',        25, 30);

SELECT * FROM canteen_items ORDER BY item_id;
-- result:
--  item_id |  item_name  | price | stock
-- ---------+-------------+-------+-------
--        1 | Samosa      |    15 |    40
--        2 | Tea         |    10 |   100
--        3 | Sandwich    |    35 |    20
--        4 | Cold coffee |    45 |    12
--        5 | Poha        |    25 |    30
```

## Example 1 and 2: valid and invalid inserts

```sql
DROP TABLE IF EXISTS canteen_items CASCADE;
CREATE TABLE canteen_items (
    item_id INT, item_name VARCHAR(50),
    price NUMERIC CHECK (price > 0),
    stock INT     CHECK (stock >= 0)
);

-- Example 1: price > 0 and stock >= 0, so both checks pass
INSERT INTO canteen_items VALUES (6, 'Idli', 30, 25);

-- Example 2: negative price
DO $$
BEGIN
    INSERT INTO canteen_items VALUES (7, 'Dosa', -40, 5);
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  new row for relation "canteen_items" violates check constraint "canteen_items_price_check"

-- stock below zero, through UPDATE this time
DO $$
BEGIN
    UPDATE canteen_items SET stock = stock - 30 WHERE item_id = 6;
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  new row for relation "canteen_items" violates check constraint "canteen_items_stock_check"

SELECT * FROM canteen_items;
-- result:
--  item_id | item_name | price | stock
-- ---------+-----------+-------+-------
--        6 | Idli      |    30 |    25
```

Default CHECK names are `<table>_<column>_check`.

Side note: the setup table has **no primary key**, so nothing stops two rows with the same `item_id`. A CHECK only tests the row's own values, it never compares with other rows. Use PRIMARY KEY / UNIQUE for that.

## Example 3: Add a CHECK to an existing table

```sql
DROP TABLE IF EXISTS canteen_orders CASCADE;

CREATE TABLE canteen_orders (
    order_id     INT PRIMARY KEY,
    student_name VARCHAR(50),
    quantity     INT
);
INSERT INTO canteen_orders VALUES (1, 'Karan', 2);

ALTER TABLE canteen_orders
ADD CONSTRAINT chk_quantity CHECK (quantity > 0);

DO $$
BEGIN
    INSERT INTO canteen_orders VALUES (2, 'Asha', 0);
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  new row for relation "canteen_orders" violates check constraint "chk_quantity"
```

(my addition) When you `ADD CONSTRAINT ... CHECK`, Postgres **checks every existing row**. If an old row breaks the rule, the `ALTER` fails with `check constraint "chk_quantity" of relation "canteen_orders" is violated by some row`. Fix the data first, or use `NOT VALID` (later in this file).

## Table-level CHECK (several columns)

```sql
DROP TABLE IF EXISTS exam_slots CASCADE;

CREATE TABLE exam_slots (
    slot_id   INT PRIMARY KEY,
    starts_at TIME NOT NULL,
    ends_at   TIME NOT NULL,
    max_marks INT,
    pass_mark INT,
    CONSTRAINT chk_time_order CHECK (ends_at > starts_at),
    CONSTRAINT chk_pass_le_max CHECK (pass_mark <= max_marks)
);

INSERT INTO exam_slots VALUES (1, '09:00', '12:00', 100, 35);

DO $$
BEGIN
    INSERT INTO exam_slots VALUES (2, '14:00', '13:00', 100, 35);
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  new row for relation "exam_slots" violates check constraint "chk_time_order"
```

## CHECK and NULL (my addition)

A CHECK fails only when the condition is **false**. `NULL > 0` is **unknown**, not false, so a NULL **passes**. Add `NOT NULL` if the value is required.

```sql
DROP TABLE IF EXISTS fees CASCADE;
CREATE TABLE fees (student TEXT, amount NUMERIC CHECK (amount > 0));
INSERT INTO fees VALUES ('Neha', NULL);      -- accepted!
SELECT student, amount IS NULL AS amount_is_null FROM fees;
-- result:
--  student | amount_is_null
-- ---------+----------------
--  Neha    | t
```

**In short:** CHECK = "this row must make the condition true". Name your checks so error messages make sense, and remember NULL slips through.

---

---
← [FOREIGN KEY](02-foreign-key.md) | [Section overview](README.md) · [Quick view](notes.md) | [UNIQUE Constraint](04-unique-constraint.md) →
