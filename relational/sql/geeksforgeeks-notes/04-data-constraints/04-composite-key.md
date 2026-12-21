# Composite Key
> Part of **Data Constraints** (GeeksforGeeks SQL tutorial, section 4). Notes are in my own words.

A **composite key** is a primary key made of **two or more columns**. Each column alone may repeat, but the **combination** must be unique (and none of the columns may be NULL).

```
order_id | product_id      combination      ok?
---------+-----------
  501    |   1             (501, 1)          yes
  501    |   2             (501, 2)          yes  -> 501 repeats, product differs
  502    |   1             (502, 1)          yes  -> product 1 repeats, order differs
  501    |   1             (501, 1)          NO   -> same pair again
```

## Syntax
```sql
-- no-run
CREATE TABLE table_name (
    column_1 data_type,
    column_2 data_type,
    ...
    PRIMARY KEY (column_1, column_2)
);
```

## Example 1: order lines
```sql
DROP TABLE IF EXISTS order_items CASCADE;
CREATE TABLE order_items (
    order_id   INT,
    product_id INT,
    quantity   INT,
    price      NUMERIC(10,2),
    PRIMARY KEY (order_id, product_id)
);

INSERT INTO order_items VALUES
    (501, 1, 2, 250.00),
    (501, 2, 1, 999.00),
    (502, 1, 5, 250.00);

DO $$
BEGIN
    INSERT INTO order_items VALUES (501, 1, 3, 250.00);
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "order_items_pkey"

SELECT * FROM order_items ORDER BY order_id, product_id;
--  order_id | product_id | quantity | price
-- ----------+------------+----------+--------
--       501 |          1 |        2 | 250.00
--       501 |          2 |        1 | 999.00
--       502 |          1 |        5 | 250.00
```

## Example 2: students identified by roll number + mobile
```sql
DROP TABLE IF EXISTS class_student CASCADE;
CREATE TABLE class_student (
    roll_no INT,
    name    VARCHAR(30),
    class   VARCHAR(10),
    section CHAR(1),
    mobile  VARCHAR(10),
    PRIMARY KEY (roll_no, mobile)
);

INSERT INTO class_student VALUES
    (1, 'Asha',  '10', 'A', '9876500001'),
    (1, 'Ravi',  '10', 'B', '9876500002'),   -- roll 1 again, other mobile: ok
    (2, 'Neha',  '10', 'A', '9876500003'),
    (3, 'Karan', '10', 'B', '9876500004');

SELECT count(*) FROM class_student;
-- result: 4
```

Dialect note: in MySQL (default mode) you may see strings in double quotes like `"ASHA"`. In standard SQL and PostgreSQL, double quotes mean a **column/table name**, so always use **single quotes** for text.
```sql
-- no-run
-- MySQL only (default sql_mode): double-quoted string
INSERT INTO class_student VALUES (4, "Meera", "10", "A", "9876500005");
-- PostgreSQL: ERROR:  column "Meera" does not exist
```

## In short
Composite key = one PK, many columns; uniqueness is checked on the **whole tuple**.

---
← [FOREIGN KEY Constraint](03-foreign-key-constraint.md) | [Section overview](README.md) · [Quick view](notes.md) | [UNIQUE Constraint](05-unique-constraint.md) →
