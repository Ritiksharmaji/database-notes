# ROW_NUMBER()
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

**`ROW_NUMBER()`** is a **window function**. It gives each row of the result a **unique running number** (1, 2, 3, ...) in the order you choose. Unlike aggregates, **rows are not collapsed** — every row stays and gets a number.

Common uses: **ranking**, **pagination**, and **finding duplicate rows**.

## Syntax
```sql
-- no-run
SELECT ROW_NUMBER() OVER ([PARTITION BY column_name] ORDER BY column_name)
FROM table_name;
```
- `ROW_NUMBER()` – gives the running number.
- `OVER (...)` – defines the **window** (which rows, in which order).
- `PARTITION BY` – optional; splits rows into groups and **restarts numbering at 1** in each group.
- `ORDER BY` – decides which row gets 1, 2, 3...

## Example table and examples
```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (
  order_id      int PRIMARY KEY,
  customer_name text NOT NULL,
  city          text NOT NULL,
  order_amount  numeric(10,2) NOT NULL
);
INSERT INTO orders VALUES
  (101, 'Asha',  'Pune',  2500),
  (102, 'Ravi',  'Delhi', 4200),
  (103, 'Neha',  'Pune',  3900),
  (104, 'Karan', 'Delhi', 1800),
  (105, 'Divya', 'Pune',  1200),
  (106, 'Arjun', 'Delhi', 5100);

-- Example 1: number all orders from biggest to smallest
SELECT order_id, customer_name, order_amount,
       ROW_NUMBER() OVER (ORDER BY order_amount DESC) AS row_num
FROM orders;
--  order_id | customer_name | order_amount | row_num
-- ----------+---------------+--------------+---------
--       106 | Arjun         |      5100.00 |       1
--       102 | Ravi          |      4200.00 |       2
--       103 | Neha          |      3900.00 |       3
--       101 | Asha          |      2500.00 |       4
--       104 | Karan         |      1800.00 |       5
--       105 | Divya         |      1200.00 |       6

-- Example 2: numbering restarts for every city
SELECT customer_name, city, order_amount,
       ROW_NUMBER() OVER (PARTITION BY city ORDER BY order_amount DESC) AS row_num
FROM orders;
--  customer_name | city  | order_amount | row_num
-- ---------------+-------+--------------+---------
--  Arjun         | Delhi |      5100.00 |       1
--  Ravi          | Delhi |      4200.00 |       2
--  Karan         | Delhi |      1800.00 |       3
--  Neha          | Pune  |      3900.00 |       1
--  Asha          | Pune  |      2500.00 |       2
--  Divya         | Pune  |      1200.00 |       3
```
- `PARTITION BY city` **resets** the counter for each city.
- `ORDER BY order_amount DESC` decides the numbering **inside** each city.

```
PARTITION BY city, ORDER BY amount DESC
 Delhi: 5100 -> 1 | 4200 -> 2 | 1800 -> 3
 Pune : 3900 -> 1 | 2500 -> 2 | 1200 -> 3
```

## The three uses in practice (my addition)
```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, customer_name text, city text, order_amount numeric(10,2));
INSERT INTO orders VALUES
  (101, 'Asha', 'Pune', 2500), (102, 'Ravi', 'Delhi', 4200), (103, 'Neha', 'Pune', 3900),
  (104, 'Karan', 'Delhi', 1800), (105, 'Divya', 'Pune', 1200), (106, 'Arjun', 'Delhi', 5100),
  (107, 'Asha', 'Pune', 2500);   -- accidental duplicate of 101

-- 1) Top-1 per city (window results can only be filtered in an outer query)
SELECT city, customer_name, order_amount
FROM (SELECT *, ROW_NUMBER() OVER (PARTITION BY city ORDER BY order_amount DESC) AS rn
      FROM orders) t
WHERE rn = 1
ORDER BY city;
--  city  | customer_name | order_amount
-- -------+---------------+--------------
--  Delhi | Arjun         |      5100.00
--  Pune  | Neha          |      3900.00

-- 2) Pagination: page 2 with 3 rows per page (rows 4..6)
SELECT order_id, order_amount
FROM (SELECT order_id, order_amount, ROW_NUMBER() OVER (ORDER BY order_id) AS rn FROM orders) t
WHERE rn BETWEEN 4 AND 6
ORDER BY rn;
--  order_id | order_amount
-- ----------+--------------
--       104 |      1800.00
--       105 |      1200.00
--       106 |      5100.00

-- 3) Duplicates: same customer+city+amount -> every copy after the first gets rn > 1
SELECT order_id, customer_name, order_amount
FROM (SELECT *, ROW_NUMBER() OVER (PARTITION BY customer_name, city, order_amount
                                   ORDER BY order_id) AS rn
      FROM orders) t
WHERE rn > 1;
--  order_id | customer_name | order_amount
-- ----------+---------------+--------------
--       107 | Asha          |      2500.00

-- delete them
DELETE FROM orders WHERE order_id IN (
  SELECT order_id FROM (SELECT order_id, ROW_NUMBER() OVER (PARTITION BY customer_name, city, order_amount
                                                            ORDER BY order_id) AS rn FROM orders) t
  WHERE rn > 1);
SELECT COUNT(*) AS orders_left FROM orders;
--  orders_left
-- -------------
--            6
```

## ROW_NUMBER vs RANK vs DENSE_RANK (my addition)
They differ only on **ties**:
```sql
DROP TABLE IF EXISTS results CASCADE;
CREATE TABLE results (student text, marks int);
INSERT INTO results VALUES ('Asha', 95), ('Ravi', 90), ('Neha', 90), ('Karan', 85);

SELECT student, marks,
       ROW_NUMBER() OVER (ORDER BY marks DESC, student) AS row_number,
       RANK()       OVER (ORDER BY marks DESC)          AS rank,
       DENSE_RANK() OVER (ORDER BY marks DESC)          AS dense_rank
FROM results
ORDER BY marks DESC, student;
--  student | marks | row_number | rank | dense_rank
-- ---------+-------+------------+------+------------
--  Asha    |    95 |          1 |    1 |          1
--  Neha    |    90 |          2 |    2 |          2
--  Ravi    |    90 |          3 |    2 |          2
--  Karan   |    85 |          4 |    4 |          3
```
| Function | On a tie | Gaps after a tie? |
|---|---|---|
| `ROW_NUMBER` | Different numbers (arbitrary unless you add a tie-breaker column) | – |
| `RANK` | Same number | **Yes** (1, 2, 2, **4**) |
| `DENSE_RANK` | Same number | **No** (1, 2, 2, **3**) |

Tip: always add a **tie-breaker** column (like `student` above) to `ROW_NUMBER`'s `ORDER BY`, otherwise the numbering of tied rows can change between runs.

**One line to remember:** `ROW_NUMBER() OVER (PARTITION BY g ORDER BY x)` numbers rows 1, 2, 3 inside each group — great for top-N, paging and de-duplication.

---
← [SUM()](06-sum.md) | [Section overview](README.md) · [Quick view](notes.md) | [CURRENT_DATE](08-current-date.md) →
