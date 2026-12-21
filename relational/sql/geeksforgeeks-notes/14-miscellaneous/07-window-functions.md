# Window Functions
> Part of **Miscellaneous SQL Topics** (GeeksforGeeks SQL tutorial, section 14). Notes are in my own words.


A **window function** calculates a value **using a group of related rows** (the "window") but, unlike `GROUP BY`, it **does not merge the rows**. Every input row stays in the output and gets an extra column.

Uses: per-group totals/averages next to each row, **rankings**, **running totals**, comparing a row with the previous/next one.

## The OVER clause

```sql
-- no-run
function_name(args) OVER (
    PARTITION BY col      -- split rows into groups (optional)
    ORDER BY col          -- order rows inside each group (optional)
    ROWS BETWEEN ...      -- frame: which rows around the current row (optional)
) AS alias
```

- **PARTITION BY** — like `GROUP BY` for the window, but rows are kept. Without it the **whole result** is one window.
- **ORDER BY** — the order inside each window. Needed for ranking, `LAG/LEAD` and running totals.

```
GROUP BY dept                      SUM() OVER (PARTITION BY dept)
dept   total                       name   dept  salary  dept_total
IT     150          vs             Asha   IT    90      150
HR     70                          Ravi   IT    60      150
(rows collapsed)                   Neha   HR    70      70
                                   (rows kept)
```

## Demo table used below

```sql
DROP TABLE IF EXISTS emp CASCADE;
CREATE TABLE emp (name text, age int, dept text, salary int);
INSERT INTO emp VALUES
  ('Asha',  29, 'IT',    90000),
  ('Ravi',  34, 'IT',    75000),
  ('Karan', 26, 'IT',    75000),
  ('Neha',  31, 'HR',    60000),
  ('Meera', 41, 'HR',    52000),
  ('Imran', 38, 'Sales', 48000);

-- Aggregate window functions: department stats on every row
SELECT name, dept, salary,
       ROUND(AVG(salary) OVER (PARTITION BY dept)) AS dept_avg,
       COUNT(*)    OVER (PARTITION BY dept) AS dept_count,
       MAX(salary) OVER (PARTITION BY dept) AS dept_max
FROM emp
ORDER BY dept, salary DESC, name;
--  name  | dept  | salary | dept_avg | dept_count | dept_max
-- -------+-------+--------+----------+------------+----------
--  Neha  | HR    |  60000 |    56000 |          2 |    60000
--  Meera | HR    |  52000 |    56000 |          2 |    60000
--  Asha  | IT    |  90000 |    80000 |          3 |    90000
--  Karan | IT    |  75000 |    80000 |          3 |    90000
--  Ravi  | IT    |  75000 |    80000 |          3 |    90000
--  Imran | Sales |  48000 |    48000 |          1 |    48000
```

## Ranking window functions

| Function | Ties (Ravi and Karan both 75000) | Result in IT |
|---|---|---|
| `ROW_NUMBER()` | always unique, ties broken by the order (or randomly) | 1, 2, 3 |
| `RANK()` | same rank for ties, then a **gap** | 1, 2, 2 → next would be 4 |
| `DENSE_RANK()` | same rank for ties, **no gap** | 1, 2, 2 → next would be 3 |
| `PERCENT_RANK()` | `(rank - 1) / (rows in partition - 1)`, from 0 to 1 | 0, 0.5, 0.5 |
| `NTILE(n)` | splits rows into n nearly equal buckets | bucket 1, 1, 2 ... |

```sql
DROP TABLE IF EXISTS emp CASCADE;
CREATE TABLE emp (name text, age int, dept text, salary int);
INSERT INTO emp VALUES
  ('Asha',29,'IT',90000), ('Ravi',34,'IT',75000), ('Karan',26,'IT',75000),
  ('Neha',31,'HR',60000), ('Meera',41,'HR',52000), ('Imran',38,'Sales',48000);

SELECT name, dept, salary,
       ROW_NUMBER()   OVER w AS row_num,
       RANK()         OVER w AS rnk,
       DENSE_RANK()   OVER w AS dense_rnk,
       ROUND(PERCENT_RANK() OVER w ::numeric, 2) AS pct_rank
FROM emp
WINDOW w AS (PARTITION BY dept ORDER BY salary DESC, name)   -- name = tiebreaker for ROW_NUMBER
ORDER BY dept, row_num;
--  name  | dept  | salary | row_num | rnk | dense_rnk | pct_rank
-- -------+-------+--------+---------+-----+-----------+----------
--  Neha  | HR    |  60000 |       1 |   1 |         1 |     0.00
--  Meera | HR    |  52000 |       2 |   2 |         2 |     1.00
--  Asha  | IT    |  90000 |       1 |   1 |         1 |     0.00
--  Karan | IT    |  75000 |       2 |   2 |         2 |     0.50
--  Ravi  | IT    |  75000 |       3 |   3 |         3 |     1.00
--  Imran | Sales |  48000 |       1 |   1 |         1 |     0.00
```

Careful: because I put `name` in the window's `ORDER BY`, Karan and Ravi are **no longer a tie** for `RANK`. To see the gap, rank by salary only:

```sql
DROP TABLE IF EXISTS emp CASCADE;
CREATE TABLE emp (name text, dept text, salary int);
INSERT INTO emp VALUES
  ('Asha','IT',90000), ('Ravi','IT',75000), ('Karan','IT',75000), ('Dev','IT',70000);

SELECT name, salary,
       RANK()       OVER (ORDER BY salary DESC) AS rnk,
       DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rnk,
       ROUND(PERCENT_RANK() OVER (ORDER BY salary DESC)::numeric, 2) AS pct_rank,
       NTILE(2)     OVER (ORDER BY salary DESC, name) AS half
FROM emp
ORDER BY salary DESC, name;
--  name  | salary | rnk | dense_rnk | pct_rank | half
-- -------+--------+-----+-----------+----------+------
--  Asha  |  90000 |   1 |         1 |     0.00 |    1
--  Karan |  75000 |   2 |         2 |     0.33 |    1
--  Ravi  |  75000 |   2 |         2 |     0.33 |    2
--  Dev   |  70000 |   4 |         3 |     1.00 |    2
```

`RANK` jumps 2 → **4** (gap). `DENSE_RANK` goes 2 → **3** (no gap). A partition with only **one row** gets `PERCENT_RANK = 0` (Imran above).

## LAG, LEAD, running totals and frames (my addition beyond the page's list)

- `LAG(col, n)` — value from **n rows before** (default 1).
- `LEAD(col, n)` — value from **n rows after**.
- `SUM(col) OVER (ORDER BY ...)` — **running total**.
- **Frame** — `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` = a moving window of 3 rows.

```sql
DROP TABLE IF EXISTS daily_sales CASCADE;
CREATE TABLE daily_sales (shop text, day date, amount int);
INSERT INTO daily_sales VALUES
  ('Pune',  '2026-12-01', 100), ('Pune',  '2026-12-02', 150),
  ('Pune',  '2026-12-03', 120), ('Pune',  '2026-12-04', 200),
  ('Delhi', '2026-12-01', 300), ('Delhi', '2026-12-02', 250);

SELECT shop, day, amount,
       LAG(amount)  OVER (PARTITION BY shop ORDER BY day) AS prev_day,
       LEAD(amount) OVER (PARTITION BY shop ORDER BY day) AS next_day,
       amount - LAG(amount) OVER (PARTITION BY shop ORDER BY day) AS change,
       SUM(amount)  OVER (PARTITION BY shop ORDER BY day) AS running_total,
       ROUND(AVG(amount) OVER (PARTITION BY shop ORDER BY day
                               ROWS BETWEEN 2 PRECEDING AND CURRENT ROW), 1) AS moving_avg3
FROM daily_sales
ORDER BY shop, day;
--  shop  |    day     | amount | prev_day | next_day | change | running_total | moving_avg3
-- -------+------------+--------+----------+----------+--------+---------------+-------------
--  Delhi | 2026-12-01 |    300 |          |      250 |        |           300 |       300.0
--  Delhi | 2026-12-02 |    250 |      300 |          |    -50 |           550 |       275.0
--  Pune  | 2026-12-01 |    100 |          |      150 |        |           100 |       100.0
--  Pune  | 2026-12-02 |    150 |      100 |      120 |     50 |           250 |       125.0
--  Pune  | 2026-12-03 |    120 |      150 |      200 |    -30 |           370 |       123.3
--  Pune  | 2026-12-04 |    200 |      120 |          |     80 |           570 |       156.7
```

Frame words: `UNBOUNDED PRECEDING` (start of partition), `n PRECEDING`, `CURRENT ROW`, `n FOLLOWING`, `UNBOUNDED FOLLOWING`. With `ORDER BY` and no frame, the default is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` — that's why `SUM` becomes a running total. (Tied `ORDER BY` values are treated as one peer group under `RANGE`; use `ROWS` if you want strict row-by-row.)

## Top-N per group — the most common interview use (my addition)

You can't put a window function in `WHERE`; wrap it in a subquery/CTE.

```sql
DROP TABLE IF EXISTS emp CASCADE;
CREATE TABLE emp (name text, dept text, salary int);
INSERT INTO emp VALUES
  ('Asha','IT',90000), ('Ravi','IT',75000), ('Karan','IT',75000),
  ('Neha','HR',60000), ('Meera','HR',52000), ('Imran','Sales',48000);

SELECT dept, name, salary
FROM (
    SELECT *, DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS dr
    FROM emp
) t
WHERE dr = 1
ORDER BY dept;
--  dept  | name  | salary
-- -------+-------+--------
--  HR    | Neha  |  60000
--  IT    | Asha  |  90000
--  Sales | Imran |  48000
```

## Fixing common mistakes

1. **Partition carefully** — forget `PARTITION BY` and the whole table becomes one window (a company-wide average instead of per department).
2. **Check ORDER BY** — it decides ranking order and what "previous row" means; missing it makes `LAG`/running totals meaningless.
3. **Performance** — on big tables an index on `(partition_col, order_col)` helps the sort.

**One line to remember:** `func() OVER (PARTITION BY group ORDER BY col)` — calculates across related rows but keeps every row.

---
← [Transactions](06-transactions.md) | [Section overview](README.md) · [Quick view](notes.md) | [Cursors](08-cursors.md) →
