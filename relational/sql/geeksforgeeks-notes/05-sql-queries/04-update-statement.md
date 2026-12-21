# UPDATE Statement
> Part of **SQL Queries** (GeeksforGeeks SQL tutorial, section 5). Notes are in my own words.

`UPDATE` **changes values in rows that already exist**. The `WHERE` clause decides **which rows** change.

## Syntax
```sql
-- no-run
UPDATE table_name
SET column1 = value1, column2 = value2
WHERE condition;
```
- `table_name` – the table to change.
- `SET` – which columns get which new values (separate them with **commas**).
- `WHERE` – which rows to change. **Leave it out and every row changes.**

## Examples
```sql
DROP TABLE IF EXISTS customer CASCADE;
CREATE TABLE customer (
    customer_id   INT PRIMARY KEY,
    customer_name VARCHAR(30),
    last_name     VARCHAR(30),
    phone         VARCHAR(15),
    country       VARCHAR(30),
    age           INT
);
INSERT INTO customer VALUES
    (1, 'Asha',  'Rao',   '9000000001', 'India', 22),
    (2, 'Ravi',  'Kumar', '9000000002', 'India', 30),
    (3, 'Neha',  'Gupta', '9000000003', 'Nepal', 27);

-- Example 1: one column, one row
UPDATE customer SET age = 25 WHERE customer_name = 'Neha';
SELECT customer_name, age FROM customer WHERE customer_id = 3;
--  customer_name | age
-- ---------------+-----
--  Neha          |  25

-- Example 2: several columns at once
UPDATE customer SET customer_name = 'Asha R', country = 'UAE' WHERE customer_id = 1;
SELECT customer_id, customer_name, country FROM customer WHERE customer_id = 1;
--  customer_id | customer_name | country
-- -------------+---------------+---------
--            1 | Asha R        | UAE

-- (my addition) the new value can use the old one
UPDATE customer SET age = age + 1 WHERE country = 'India';
SELECT customer_name, age FROM customer WHERE country = 'India';
--  customer_name | age
-- ---------------+-----
--  Ravi          |  31

-- Example 3: NO WHERE -> every row changes (common mistake!)
UPDATE customer SET customer_name = 'Mike';
SELECT customer_id, customer_name FROM customer ORDER BY customer_id;
--  customer_id | customer_name
-- -------------+---------------
--            1 | Mike
--            2 | Mike
--            3 | Mike
```

Safe habit:
1. First run a `SELECT ... WHERE <same condition>` to see which rows will change.
2. Run the `UPDATE` with that `WHERE`.
3. Run a `SELECT` again to confirm.
4. (my addition) For risky changes, do it inside `BEGIN; ... ROLLBACK;` / `COMMIT;`.

## In short
UPDATE = SET new values WHERE condition. No WHERE = all rows.

---
← [Insert Multiple Rows](03-insert-multiple-rows.md) | [Section overview](README.md) · [Quick view](notes.md) | [DELETE Statement](05-delete-statement.md) →
