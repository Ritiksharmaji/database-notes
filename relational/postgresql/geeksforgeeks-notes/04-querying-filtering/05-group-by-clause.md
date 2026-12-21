# GROUP BY Clause
> Part of **Querying and Filtering Data** (GeeksforGeeks PostgreSQL tutorial, section 4). Notes are in my own words.

**GROUP BY** puts rows that have the **same value(s)** in the chosen column(s) into one **group**. Then an **aggregate function** gives **one summary value per group**.

Key points:
- Each group becomes **one row** in the result.
- Used with aggregate functions: `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`.

## Syntax
```sql
-- no-run
SELECT column_1, aggregate_function(column_2)
FROM   table_name
GROUP BY column_1;
```
- `GROUP BY column_1` - rows with the same `column_1` value are merged into one group.
- `aggregate_function()` - a calculation (count, sum, average, min, max) done once **per group**.

How the rows are grouped:
```
sales rows                         GROUP BY region            SUM(amount)
North  Asha   1200  ┐
North  Karan  1100  ├──────────>   North  [1200,1100,250]  -> 2550
North  Asha    250  ┘
South  Ravi    300  ┐
South  Ravi    500  ├──────────>   South  [300,500,800]    -> 1600
South  Diya    800  ┘
East   Neha    700  ┐
East   Neha    600  ┘──────────>   East   [700,600]        -> 1300
```

## Examples
```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (
  sale_id       int PRIMARY KEY,
  region        text,
  sales_person  text,
  amount        int
);
INSERT INTO sales VALUES
  (1, 'North', 'Asha',  1200),
  (2, 'South', 'Ravi',   300),
  (3, 'North', 'Karan', 1100),
  (4, 'East',  'Neha',   700),
  (5, 'South', 'Ravi',   500),
  (6, 'North', 'Asha',   250),
  (7, 'East',  'Neha',   600),
  (8, 'South', 'Diya',   800);

-- Example 1: GROUP BY with no aggregate = one row per distinct value (like DISTINCT)
SELECT region FROM sales GROUP BY region ORDER BY region;
--  region
-- --------
--  East
--  North
--  South

-- Example 2: total sales per region, biggest first
SELECT region, SUM(amount) AS total_sales
FROM sales
GROUP BY region
ORDER BY total_sales DESC;
--  region | total_sales
-- --------+-------------
--  North  |        2550
--  South  |        1600
--  East   |        1300

-- Example 3: number of sales per person
SELECT sales_person, COUNT(*) AS sale_count
FROM sales
GROUP BY sales_person
ORDER BY sales_person;
--  sales_person | sale_count
-- --------------+------------
--  Asha         |          2
--  Diya         |          1
--  Karan        |          1
--  Neha         |          2
--  Ravi         |          2

-- Example 4: group by two columns = one group per (region, person) pair
SELECT region, sales_person, SUM(amount) AS total_sales
FROM sales
GROUP BY region, sales_person
ORDER BY region, sales_person;
--  region | sales_person | total_sales
-- --------+--------------+-------------
--  East   | Neha         |        1300
--  North  | Asha         |        1450
--  North  | Karan        |        1100
--  South  | Diya         |         800
--  South  | Ravi         |         800
```

## All five aggregates in one query
```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (sale_id int PRIMARY KEY, region text, sales_person text, amount int);
INSERT INTO sales VALUES
  (1, 'North', 'Asha', 1200), (2, 'South', 'Ravi', 300), (3, 'North', 'Karan', 1100),
  (4, 'East',  'Neha',  700), (5, 'South', 'Ravi', 500), (6, 'North', 'Asha',   250),
  (7, 'East',  'Neha',  600), (8, 'South', 'Diya', 800);

SELECT region,
       COUNT(*)              AS n,
       SUM(amount)           AS total,
       ROUND(AVG(amount), 2) AS average,
       MIN(amount)           AS smallest,
       MAX(amount)           AS biggest
FROM sales
GROUP BY region
ORDER BY region;
--  region | n | total | average | smallest | biggest
-- --------+---+-------+---------+----------+---------
--  East   | 2 |  1300 |  650.00 |      600 |     700
--  North  | 3 |  2550 |  850.00 |      250 |    1200
--  South  | 3 |  1600 |  533.33 |      300 |     800
```

## The GROUP BY rule (my addition)
Every column in SELECT must either be **in the GROUP BY** or be **inside an aggregate**. Otherwise Postgres does not know which of the many values in the group to show.

```sql
-- no-run
SELECT region, sales_person, SUM(amount) FROM sales GROUP BY region;
-- ERROR:  column "sales.sales_person" must appear in the GROUP BY clause or be used in an aggregate function
```
(Exception: if you group by a table's **primary key**, Postgres allows the other columns of that table, because they are fixed by the key.)

## FILTER: conditional aggregates (my addition)
Postgres lets you put a small `WHERE` on each aggregate with `FILTER (WHERE ...)`. One pass over the table, many different counts.

```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (sale_id int PRIMARY KEY, region text, sales_person text, amount int);
INSERT INTO sales VALUES
  (1, 'North', 'Asha', 1200), (2, 'South', 'Ravi', 300), (3, 'North', 'Karan', 1100),
  (4, 'East',  'Neha',  700), (5, 'South', 'Ravi', 500), (6, 'North', 'Asha',   250),
  (7, 'East',  'Neha',  600), (8, 'South', 'Diya', 800);

SELECT region,
       COUNT(*)                                   AS all_sales,
       COUNT(*)    FILTER (WHERE amount >= 700)   AS big_sales,
       SUM(amount) FILTER (WHERE amount < 700)    AS small_total
FROM sales
GROUP BY region
ORDER BY region;
--  region | all_sales | big_sales | small_total
-- --------+-----------+-----------+-------------
--  East   |         2 |         1 |         600
--  North  |         3 |         2 |         250
--  South  |         3 |         1 |         800
```

In short: GROUP BY turns many rows into one row per group, and aggregates summarise each group.

---
← [ORDER BY Clause](04-order-by-clause.md) | [Section overview](README.md) · [Quick view](notes.md) | [HAVING Clause](06-having-clause.md) →
