# Built-in Functions
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 12. Notes are in my own words.

## ===== Kinds of built-in functions (quick start) =====
PostgreSQL ships with hundreds of ready-made functions. In this section they fall into four groups:

| Group | Works on | Returns | Examples here |
|---|---|---|---|
| **Aggregate** | **many rows** (a group) | **one value per group** | `AVG`, `COUNT`, `MAX`, `MIN`, `SUM`, `string_agg`, `array_agg` |
| **Window** | many rows, but **keeps every row** | one value **per row** | `ROW_NUMBER` |
| **Date/time** | dates, times, timestamps | date/number/interval | `CURRENT_DATE`, `EXTRACT`, `date_trunc`, `age` |
| **String** | text | text | `CONCAT`, `FORMAT`, `UPPER`, `LOWER`, `REPLACE` |

How an aggregate fits into a query (order Postgres follows):
```
FROM / JOIN  ->  WHERE (filter rows)  ->  GROUP BY (make groups)
             ->  aggregate per group  ->  HAVING (filter groups)  ->  SELECT  ->  ORDER BY
```
So: **`WHERE` cannot use an aggregate** (groups don't exist yet); **`HAVING` can**.

### Finding functions from psql (my addition)
```bash
psql -d mydb -c '\df upper'          # show the function signature(s): name, result type, argument types
psql -d mydb -c '\df *trunc*'        # pattern search: date_trunc, trunc, ...
psql -d mydb -c '\dfa avg'           # \dfa = aggregate functions only (one row per input type)
```
`\df` shows **result data type** and **argument data types**, e.g. `upper | text | text`.

## ===== AVG() =====
**`AVG(expression)`** is an **aggregate** function that returns the **arithmetic mean** (sum ÷ count) of a numeric column.

- It **skips NULLs**: they are left out of both the sum and the count.
- Use it for simple statistics, alone or with `GROUP BY` and `HAVING`.

### Syntax
```sql
-- no-run
AVG(expression)              -- expression = numeric column or calculation
AVG(DISTINCT expression)     -- average of the distinct values only (my addition)
```

### Examples
Sample table used for AVG (my own data):
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
  emp_id     int PRIMARY KEY,
  name       text NOT NULL,
  department text NOT NULL,
  salary     int
);
INSERT INTO employees VALUES
  (1, 'Asha',  'Sales', 52000),
  (2, 'Ravi',  'Sales', 61000),
  (3, 'Neha',  'IT',    75000),
  (4, 'Karan', 'IT',    68000),
  (5, 'Divya', 'HR',    45000),
  (6, 'Arjun', 'HR',    NULL);      -- salary not decided yet

-- Example 1: average salary of everybody
SELECT AVG(salary) AS average_salary FROM employees;
--    average_salary
-- --------------------
--  60200.000000000000
-- (5 salaries: 301000 / 5. Arjun's NULL is ignored, not counted as 0.)

-- Make it readable with round() and a cast (my addition)
SELECT round(AVG(salary), 2) AS avg_2dp,
       AVG(salary)::int      AS avg_int
FROM employees;
--  avg_2dp  | avg_int
-- ----------+---------
--  60200.00 |   60200

-- Example 2: AVG with GROUP BY -> one average per department
SELECT department, round(AVG(salary), 2) AS average_salary
FROM employees
GROUP BY department
ORDER BY department;
--  department | average_salary
-- ------------+----------------
--  HR         |       45000.00
--  IT         |       71500.00
--  Sales      |       56500.00

-- Example 3: AVG with WHERE -> only Sales rows are averaged
SELECT AVG(salary) AS average_salary
FROM employees
WHERE department = 'Sales';
--    average_salary
-- --------------------
--  56500.000000000000

-- Example 4: AVG with HAVING -> keep departments whose average > 55000
SELECT department, round(AVG(salary), 2) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 55000
ORDER BY department;
--  department | average_salary
-- ------------+----------------
--  IT         |       71500.00
--  Sales      |       56500.00
```
How Example 4 works:
1. `GROUP BY` makes 3 groups: HR, IT, Sales.
2. `AVG` is computed for each group: 45000, 71500, 56500.
3. `HAVING` drops HR (45000 is not > 55000).

### Things to know (my addition)
| Situation | Result |
|---|---|
| Input type `int`/`bigint`/`numeric` | Result is **`numeric`** (exact, many decimals) |
| Input type `real`/`double precision` | Result is `double precision` |
| All values NULL, or no rows | Result is **NULL** (not 0) |
| Want NULL treated as 0 | `AVG(COALESCE(salary, 0))` |

```sql
DROP TABLE IF EXISTS scores CASCADE;
CREATE TABLE scores (student text, marks int);
INSERT INTO scores VALUES ('Asha', 80), ('Ravi', 80), ('Neha', 50), ('Karan', NULL);

SELECT AVG(marks)                       AS avg_normal,     -- (80+80+50)/3
       AVG(DISTINCT marks)              AS avg_distinct,   -- (80+50)/2
       AVG(COALESCE(marks, 0))          AS avg_null_as_0,  -- (80+80+50+0)/4
       pg_typeof(AVG(marks))            AS result_type
FROM scores;
--      avg_normal      |    avg_distinct     |    avg_null_as_0    | result_type
-- ---------------------+---------------------+---------------------+-------------
--  70.0000000000000000 | 65.0000000000000000 | 52.5000000000000000 | numeric

SELECT AVG(marks) AS avg_of_nobody FROM scores WHERE student = 'Nobody';
--  avg_of_nobody
-- ---------------
--
-- (one row, value NULL)
```

**One line to remember:** `AVG` = sum of non-NULL values ÷ count of non-NULL values; wrap it in `round(..., 2)` for display.

See also: [SQL functions notes](../../../sql/geeksforgeeks-notes/08-sql-functions/notes.md)

## ===== COUNT() =====
**`COUNT()`** is an aggregate that returns **how many** rows (or non-NULL values) there are. Very common with `WHERE`, `GROUP BY` and `HAVING`.

Uses:
- Count all rows of a table.
- Count rows that match a condition.
- Summarise data per group (`GROUP BY`) and keep only some groups (`HAVING`).

### Syntax
| Form | Counts |
|---|---|
| `COUNT(*)` | **every row**, even rows full of NULLs |
| `COUNT(column)` | only rows where `column` is **not NULL** |
| `COUNT(DISTINCT column)` | number of **different** non-NULL values (my addition) |

The result type is **`bigint`**, and `COUNT` never returns NULL — an empty set gives **0** (my addition).

### Examples
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (
  student_id int PRIMARY KEY,
  name       text NOT NULL,
  course     text NOT NULL,
  marks      int
);
INSERT INTO students VALUES
  (1, 'Asha',  'Computer Science', 88),
  (2, 'Ravi',  'Computer Science', 74),
  (3, 'Neha',  'Physics',          91),
  (4, 'Karan', 'Computer Science', NULL),   -- exam not taken yet
  (5, 'Divya', 'Maths',            67);

-- Example 1: count all rows
SELECT COUNT(*) AS total_students FROM students;
--  total_students
-- ----------------
--               5

-- Example 2: count a column -> NULL marks are skipped
SELECT COUNT(marks) AS students_with_marks FROM students;
--  students_with_marks
-- ---------------------
--                    4

-- Example 3: COUNT with GROUP BY -> students per course
SELECT course, COUNT(*) AS total_students
FROM students
GROUP BY course
ORDER BY course;
--       course      | total_students
-- ------------------+----------------
--  Computer Science |              3
--  Maths            |              1
--  Physics          |              1

-- Example 4: COUNT with HAVING -> only courses with more than one student
SELECT course, COUNT(*) AS total_students
FROM students
GROUP BY course
HAVING COUNT(*) > 1;
--       course      | total_students
-- ------------------+----------------
--  Computer Science |              3
```

More forms (my addition):
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id int PRIMARY KEY, course text, marks int);
INSERT INTO students VALUES
  (1, 'Computer Science', 88), (2, 'Computer Science', 74), (3, 'Physics', 91),
  (4, 'Computer Science', NULL), (5, 'Maths', 67);

SELECT COUNT(DISTINCT course)            AS different_courses,
       COUNT(*) - COUNT(marks)           AS missing_marks,
       COUNT(*) FILTER (WHERE marks >= 75) AS scored_75_plus
FROM students;
--  different_courses | missing_marks | scored_75_plus
-- -------------------+---------------+----------------
--                  3 |             1 |              2

SELECT COUNT(*) AS nobody FROM students WHERE course = 'History';
--  nobody
-- --------
--       0
```

**One line to remember:** `COUNT(*)` counts rows; `COUNT(col)` counts non-NULL values; empty input gives 0.

## ===== MAX() =====
**`MAX(column)`** returns the **largest** value in a column. It ignores NULLs and works on **numbers, dates and text**.

- For dates it gives the **latest** date; for text the **last** value in sort order.
- With `GROUP BY` it gives the maximum **per group**.

### Syntax
```sql
-- no-run
SELECT MAX(column_name) FROM table_name [WHERE ...] [GROUP BY ...];
```

### Examples
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
  emp_id     int PRIMARY KEY,
  name       text NOT NULL,
  department text NOT NULL,
  salary     int,
  joined_on  date
);
INSERT INTO employees VALUES
  (1, 'Asha',  'Sales', 52000, '2021-04-12'),
  (2, 'Ravi',  'Sales', 61000, '2023-07-01'),
  (3, 'Neha',  'IT',    75000, '2020-01-20'),
  (4, 'Karan', 'IT',    68000, '2024-02-15'),
  (5, 'Divya', 'HR',    45000, '2022-09-05');

-- Example 1: highest salary in the whole table
SELECT MAX(salary) AS highest_salary FROM employees;
--  highest_salary
-- ----------------
--           75000

-- Example 2: highest salary in each department
SELECT department, MAX(salary) AS highest_salary
FROM employees
GROUP BY department
ORDER BY department;
--  department | highest_salary
-- ------------+----------------
--  HR         |          45000
--  IT         |          75000
--  Sales      |          61000

-- On a date and a text column (my addition)
SELECT MAX(joined_on) AS newest_joiner_date,
       MAX(name)      AS last_name_alphabetically
FROM employees;
--  newest_joiner_date | last_name_alphabetically
-- --------------------+--------------------------
--  2024-02-15         | Ravi
```

### WHO has the max? (my addition)
`MAX` returns only the value. To get the **whole row**, use a subquery, or `ORDER BY ... DESC LIMIT 1`, or Postgres's **`DISTINCT ON`** for "top row per group".
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, department text, salary int);
INSERT INTO employees VALUES
  (1, 'Asha', 'Sales', 52000), (2, 'Ravi', 'Sales', 61000), (3, 'Neha', 'IT', 75000),
  (4, 'Karan', 'IT', 68000), (5, 'Divya', 'HR', 45000);

-- whole table
SELECT name, salary FROM employees
WHERE salary = (SELECT MAX(salary) FROM employees);
--  name | salary
-- ------+--------
--  Neha |  75000

-- top earner in each department
SELECT DISTINCT ON (department) department, name, salary
FROM employees
ORDER BY department, salary DESC;
--  department | name  | salary
-- ------------+-------+--------
--  HR         | Divya |  45000
--  IT         | Neha  |  75000
--  Sales      | Ravi  |  61000
```

**One line to remember:** `MAX` gives the biggest value (latest date, last text); to get the row, compare with a subquery or use `DISTINCT ON`.

## ===== MIN() =====
**`MIN(column)`** returns the **smallest** value in a column. Same rules as `MAX`, in reverse: ignores NULLs, works on numbers, dates and text, often used with `GROUP BY`.

Common uses:
- Find the **earliest** date (first order, first login).
- Find the minimum value **per group**.
- Build summary reports with other aggregates.

### Syntax
```sql
-- no-run
SELECT MIN(column_name) FROM table_name [GROUP BY column];
```
- `MIN()` – returns the smallest value.
- `column_name` – the column to look at.
- `GROUP BY` – optional; makes groups first, then `MIN` runs per group.

### Working
```
products                         MIN(price) per category
+-----------+-------------+-------+        +-------------+-------+
| name      | category    | price |        | category    | min   |
+-----------+-------------+-------+        +-------------+-------+
| Keyboard  | Accessories |  1200 | --+    | Accessories |   450 |
| Mouse     | Accessories |   450 | --+--> | Laptops     | 42000 |
| Notebook  | Laptops     | 55000 | --+    +-------------+-------+
| Ultrabook | Laptops     | 42000 | --+
+-----------+-------------+-------+
```

### Examples
```sql
DROP TABLE IF EXISTS products CASCADE;
CREATE TABLE products (
  product_id   int PRIMARY KEY,
  product_name text NOT NULL,
  category     text NOT NULL,
  price        numeric(10,2) NOT NULL
);
INSERT INTO products VALUES
  (1, 'Keyboard',  'Accessories',  1200),
  (2, 'Mouse',     'Accessories',   450),
  (3, 'Notebook',  'Laptops',     55000),
  (4, 'Ultrabook', 'Laptops',     42000),
  (5, 'Earbuds',   'Audio',        1800),
  (6, 'Speaker',   'Audio',        3500);

-- Example 1: lowest price overall
SELECT MIN(price) AS minimum_price FROM products;
--  minimum_price
-- ---------------
--         450.00

-- Example 2: lowest price in each category
SELECT category, MIN(price) AS minimum_price
FROM products
GROUP BY category
ORDER BY category;
--   category   | minimum_price
-- -------------+---------------
--  Accessories |        450.00
--  Audio       |       1800.00
--  Laptops     |      42000.00

-- Example 3: alphabetically first product name
SELECT MIN(product_name) AS first_product FROM products;
--  first_product
-- ---------------
--  Earbuds
```
Note (my addition): text comparison follows the column's **collation**. With most collations `'apple'` and `'Apple'` sort close together; with the `"C"` collation all capitals come before all small letters. Compare `MIN(x COLLATE "C")` if you need byte order.

**One line to remember:** `MIN` gives the smallest value — lowest number, earliest date, first text.

## ===== SUM() =====
**`SUM(column)`** adds up all **non-NULL** values of a numeric column.

Uses:
- Total of a numeric column (total sales, total marks).
- Totals per group with `GROUP BY`.
- Summary/report queries.

### Syntax
```sql
-- no-run
SELECT SUM(column_name) FROM table_name;
```
- `SUM()` – adds the non-NULL values.
- `column_name` – the numeric column to add.
- `table_name` – where the values come from.

### Examples
```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (
  sale_id  int PRIMARY KEY,
  item     text NOT NULL,
  category text NOT NULL,
  amount   numeric(10,2)
);
INSERT INTO sales VALUES
  (1, 'Rice 5kg',   'Grocery',     450.00),
  (2, 'Dal 1kg',    'Grocery',     160.00),
  (3, 'Kettle',     'Electronics', 1299.00),
  (4, 'Bulb',       'Electronics', 99.50),
  (5, 'Notebook',   'Stationery',  60.00),
  (6, 'Pen (free)', 'Stationery',  NULL);

-- Example 1: total sales amount
SELECT SUM(amount) AS total_sales FROM sales;
--  total_sales
-- -------------
--      2068.50

-- Example 2: total per category
SELECT category, SUM(amount) AS total_sales
FROM sales
GROUP BY category
ORDER BY category;
--   category   | total_sales
-- -------------+-------------
--  Electronics |     1398.50
--  Grocery     |      610.00
--  Stationery  |       60.00
```

### SUM and NULL (my addition)
- NULL values are **skipped** (Pen above adds nothing).
- If **every** value is NULL, or there are **no rows**, `SUM` returns **NULL**, not 0. Wrap it: **`COALESCE(SUM(x), 0)`**.
- `SUM` of `int` returns `bigint`; of `bigint` returns `numeric` (so it doesn't overflow).
```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (sale_id int, category text, amount numeric(10,2));
INSERT INTO sales VALUES (1, 'Grocery', 450), (2, 'Toys', NULL);

SELECT SUM(amount)              AS toys_raw,
       COALESCE(SUM(amount), 0) AS toys_safe
FROM sales WHERE category = 'Toys';
--  toys_raw | toys_safe
-- ----------+-----------
--           |         0

SELECT pg_typeof(SUM(1::int)) AS sum_int_type, pg_typeof(SUM(1::bigint)) AS sum_bigint_type;
--  sum_int_type | sum_bigint_type
-- --------------+-----------------
--  bigint       | numeric
```

**One line to remember:** `SUM` adds non-NULL values; use `COALESCE(SUM(x), 0)` when "nothing" should mean 0.

## ===== ROW_NUMBER() =====
**`ROW_NUMBER()`** is a **window function**. It gives each row of the result a **unique running number** (1, 2, 3, ...) in the order you choose. Unlike aggregates, **rows are not collapsed** — every row stays and gets a number.

Common uses: **ranking**, **pagination**, and **finding duplicate rows**.

### Syntax
```sql
-- no-run
SELECT ROW_NUMBER() OVER ([PARTITION BY column_name] ORDER BY column_name)
FROM table_name;
```
- `ROW_NUMBER()` – gives the running number.
- `OVER (...)` – defines the **window** (which rows, in which order).
- `PARTITION BY` – optional; splits rows into groups and **restarts numbering at 1** in each group.
- `ORDER BY` – decides which row gets 1, 2, 3...

### Example table and examples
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

### The three uses in practice (my addition)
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

### ROW_NUMBER vs RANK vs DENSE_RANK (my addition)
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

## ===== CURRENT_DATE =====
**`CURRENT_DATE`** returns **today's date** (type `date`, no time part), as seen in the session's **time zone** (`SHOW timezone;`). It needs no arguments and **no parentheses**.

Key points:
- Gives only the date, **no time of day**.
- Handy for filtering, comparing and doing date arithmetic in queries.

### Syntax
```sql
-- no-run
SELECT CURRENT_DATE;
```

#### Example 1: show today's date
```sql
SELECT CURRENT_DATE            AS today,
       pg_typeof(CURRENT_DATE) AS type;
-- result: one row. "today" is the current date in YYYY-MM-DD form
-- (for example the day you run it), "type" is: date
```
The value changes every day, so I don't write a fixed output. It stays the **same for the whole transaction** (my addition): all calls inside one `BEGIN ... COMMIT` see the date the transaction started.

#### Example 2: upcoming appointments
To keep the output stable, the sample rows are stored **relative to today** (`CURRENT_DATE ± n`).
```sql
DROP TABLE IF EXISTS appointments CASCADE;
CREATE TABLE appointments (
  appt_id          int PRIMARY KEY,
  patient_name     text NOT NULL,
  doctor_name      text NOT NULL,
  appointment_date date NOT NULL
);
INSERT INTO appointments VALUES
  (1, 'Asha',  'Dr. Mehta', CURRENT_DATE - 3),   -- 3 days ago
  (2, 'Ravi',  'Dr. Rao',   CURRENT_DATE),       -- today
  (3, 'Neha',  'Dr. Mehta', CURRENT_DATE + 2),   -- in 2 days
  (4, 'Karan', 'Dr. Iyer',  CURRENT_DATE + 10);  -- in 10 days

SELECT patient_name, doctor_name, appointment_date - CURRENT_DATE AS days_from_today
FROM appointments
WHERE appointment_date > CURRENT_DATE
ORDER BY appointment_date;
--  patient_name | doctor_name | days_from_today
-- --------------+-------------+-----------------
--  Neha         | Dr. Mehta   |               2
--  Karan        | Dr. Iyer    |              10
```
`>` is **strict**, so Ravi's appointment **today** is not included. Use `>=` to include today.

### More ways to use it (my addition)
```sql
DROP TABLE IF EXISTS tasks CASCADE;
CREATE TABLE tasks (
  task_id    int PRIMARY KEY,
  title      text NOT NULL,
  created_on date NOT NULL DEFAULT CURRENT_DATE,     -- filled in automatically
  due_on     date
);
INSERT INTO tasks (task_id, title, due_on) VALUES
  (1, 'Pay fees',      CURRENT_DATE + 7),
  (2, 'Submit report', CURRENT_DATE - 1);

SELECT title,
       created_on = CURRENT_DATE                  AS created_today,
       due_on - created_on                        AS days_given,     -- date - date = integer days
       CASE WHEN due_on < CURRENT_DATE THEN 'overdue' ELSE 'open' END AS state
FROM tasks ORDER BY task_id;
--      title     | created_today | days_given |  state
-- ---------------+---------------+------------+---------
--  Pay fees      | t             |          7 | open
--  Submit report | t             |         -1 | overdue
```

| Expression | Type | Example meaning |
|---|---|---|
| `CURRENT_DATE` | `date` | today |
| `CURRENT_DATE + 7` | `date` | a week from today |
| `CURRENT_DATE - date '2026-01-01'` | `integer` | days since 1 Jan 2026 |
| `CURRENT_DATE + interval '1 month'` | `timestamp` | one month ahead, at 00:00 |
| `CURRENT_TIMESTAMP` / `now()` | `timestamptz` | date **and** time, with time zone |
| `LOCALTIMESTAMP` | `timestamp` | date and time, no zone |
| `CURRENT_TIME` | `timetz` | time of day only |
| `clock_timestamp()` | `timestamptz` | real wall-clock time, changes **during** a statement |

**One line to remember:** `CURRENT_DATE` is today's `date` (no time, no brackets); `date ± integer` moves by days.

## ===== EXTRACT() =====
**`EXTRACT(field FROM source)`** pulls **one part** out of a date, time, timestamp or interval — the year, month, day, hour, and so on. Great for filtering, grouping and analysing by period.

### Syntax
```sql
-- no-run
SELECT EXTRACT(field FROM source);
```
- `field` – which part: `YEAR`, `MONTH`, `DAY`, `HOUR`, `MINUTE`, `SECOND` (and more, see table).
- `source` – a `date`, `time`, `timestamp`, `timestamptz` or `interval` value.

Since PostgreSQL 14, `EXTRACT` returns type **`numeric`** (my addition).

### Examples
```sql
DROP TABLE IF EXISTS events CASCADE;
CREATE TABLE events (
  event_id   int PRIMARY KEY,
  event_name text NOT NULL,
  event_date timestamp NOT NULL
);
INSERT INTO events VALUES
  (1, 'Tech Fest',      '2026-02-14 10:30:00'),
  (2, 'Sports Day',     '2026-02-28 08:00:00'),
  (3, 'Alumni Meet',    '2025-12-20 18:45:00'),
  (4, 'Hackathon',      '2026-03-07 09:15:30');

-- Example 1: year of each event
SELECT event_name, EXTRACT(YEAR FROM event_date) AS event_year
FROM events ORDER BY event_id;
--  event_name  | event_year
-- -------------+------------
--  Tech Fest   |       2026
--  Sports Day  |       2026
--  Alumni Meet |       2025
--  Hackathon   |       2026

-- Example 2: month of each event
SELECT event_name, EXTRACT(MONTH FROM event_date) AS event_month
FROM events ORDER BY event_id;
--  event_name  | event_month
-- -------------+-------------
--  Tech Fest   |           2
--  Sports Day  |           2
--  Alumni Meet |          12
--  Hackathon   |           3

-- Group by a part (my addition): events per month of 2026
SELECT EXTRACT(MONTH FROM event_date) AS month, COUNT(*) AS events
FROM events
WHERE EXTRACT(YEAR FROM event_date) = 2026
GROUP BY 1 ORDER BY 1;
--  month | events
-- -------+--------
--      2 |      2
--      3 |      1
```

### All the common fields (my addition)
```sql
SELECT EXTRACT(YEAR    FROM ts) AS year,
       EXTRACT(QUARTER FROM ts) AS quarter,
       EXTRACT(MONTH   FROM ts) AS month,
       EXTRACT(DAY     FROM ts) AS day,
       EXTRACT(HOUR    FROM ts) AS hour,
       EXTRACT(MINUTE  FROM ts) AS minute,
       EXTRACT(SECOND  FROM ts) AS second
FROM (SELECT timestamp '2026-03-07 09:15:30.25' AS ts) t;
--  year | quarter | month | day | hour | minute |  second
-- ------+---------+-------+-----+------+--------+-----------
--  2026 |       1 |     3 |   7 |    9 |     15 | 30.250000

SELECT EXTRACT(DOW    FROM d) AS dow,      -- 0 = Sunday ... 6 = Saturday
       EXTRACT(ISODOW FROM d) AS isodow,   -- 1 = Monday ... 7 = Sunday
       EXTRACT(DOY    FROM d) AS doy,      -- day of year
       EXTRACT(WEEK   FROM d) AS iso_week,
       EXTRACT(EPOCH  FROM d) AS epoch     -- seconds since 1970-01-01 00:00 UTC
FROM (SELECT date '2026-03-07' AS d) t;
--  dow | isodow | doy | iso_week |   epoch
-- -----+--------+-----+----------+------------
--    6 |      6 |  66 |       10 | 1772841600

SELECT EXTRACT(DAY  FROM interval '3 days 4 hours') AS days,
       EXTRACT(HOUR FROM interval '3 days 4 hours') AS hours;
--  days | hours
-- ------+-------
--     3 |     4
```
| Field | Meaning |
|---|---|
| `YEAR`, `QUARTER`, `MONTH`, `DAY` | calendar parts |
| `HOUR`, `MINUTE`, `SECOND` | clock parts (`SECOND` keeps fractions) |
| `DOW` / `ISODOW` | day of week (Sun=0 / Mon=1) |
| `DOY` | day of year (1–366) |
| `WEEK` | ISO week number |
| `EPOCH` | seconds since 1970-01-01 UTC |
| `CENTURY`, `DECADE`, `MILLENNIUM`, `MILLISECONDS`, `MICROSECONDS`, `TIMEZONE` | less common parts |

`date_part('month', ts)` is the older function form of the same thing (returns `double precision`).

**One line to remember:** `EXTRACT(part FROM value)` returns one number (year, month, hour...) from a date/time.

## ===== CONCAT() =====
**`CONCAT()`** joins **two or more strings** into one. Typical use: building a full name, an address line or a label from several columns.

### Syntax
```sql
-- no-run
SELECT CONCAT(string_1, string_2, ...);
```
`string_1, string_2, ...` can be text literals, columns, or any values (numbers and dates are turned into text automatically).

### Examples
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
  emp_id     int PRIMARY KEY,
  first_name text NOT NULL,
  last_name  text NOT NULL,
  department text NOT NULL
);
INSERT INTO employees VALUES
  (1, 'Asha',  'Rao',   'Sales'),
  (2, 'Ravi',  'Kumar', 'IT'),
  (3, 'Neha',  'Singh', 'HR');

-- Example 1: first + last name
SELECT CONCAT(first_name, ' ', last_name) AS full_name
FROM employees ORDER BY emp_id;
--   full_name
-- -------------
--  Asha Rao
--  Ravi Kumar
--  Neha Singh

-- Example 2: several columns and literals
SELECT CONCAT(first_name, ' ', last_name, ' - ', department) AS employee_details
FROM employees ORDER BY emp_id;
--  employee_details
-- -------------------
--  Asha Rao - Sales
--  Ravi Kumar - IT
--  Neha Singh - HR
```

#### Example 3: CONCAT with NULL
```sql
DROP TABLE IF EXISTS contacts CASCADE;
CREATE TABLE contacts (
  contact_id int PRIMARY KEY,
  name       varchar(50),
  email      varchar(100),
  phone      varchar(20)
);
INSERT INTO contacts VALUES
  (1, 'Karan Mehta', 'karan@mail.in', '98200 11111'),
  (2, 'Divya Shah',  'divya@mail.in', NULL),
  (3, 'Arjun Nair',  'arjun@mail.in', '98200 33333');

SELECT CONCAT(name, ' (', email, ') ', phone) AS contact_info
FROM contacts ORDER BY contact_id;
--                contact_info
-- -------------------------------------------
--  Karan Mehta (karan@mail.in) 98200 11111
--  Divya Shah (divya@mail.in)
--  Arjun Nair (arjun@mail.in) 98200 33333
```
`CONCAT` **treats NULL as an empty string**, so Divya's row is still built (just without the phone).

### CONCAT vs `||` vs CONCAT_WS (my addition)
| Way | NULL inside | Separator |
|---|---|---|
| `CONCAT(a, b, c)` | NULL is **ignored** | none, you add it yourself |
| `a \|\| b \|\| c` | **whole result becomes NULL** | none |
| `CONCAT_WS(sep, a, b, c)` | NULL is skipped **and so is its separator** | `sep` put **between** values |

```sql
SELECT CONCAT('Divya', ' ', NULL, 'Shah')       AS with_concat,
       'Divya' || ' ' || NULL || 'Shah'          AS with_pipes,
       CONCAT_WS(', ', 'Flat 4', NULL, 'Pune')   AS with_ws,
       'Order #' || 42                           AS pipes_number;
--  with_concat | with_pipes |   with_ws    | pipes_number
-- -------------+------------+--------------+--------------
--  Divya Shah  |            | Flat 4, Pune | Order #42
```
`with_pipes` is NULL (shown blank). Use `||` when you *want* NULL to spread; use `CONCAT`/`CONCAT_WS` when you want missing parts quietly dropped.

**One line to remember:** `CONCAT` ignores NULLs, `||` turns the whole thing NULL, `CONCAT_WS` adds a separator only between non-NULL parts.

## ===== FORMAT() =====
**`FORMAT(format_string, value_1, value_2, ...)`** builds a string from a **template** with **placeholders**, a bit like `printf` in C. Useful for messages, custom output and **building dynamic SQL safely**.

### Syntax
```sql
-- no-run
SELECT FORMAT(format_string, value_1, value_2, ...);
```
- `format_string` – the template text containing specifiers like `%s`.
- `value_1, value_2, ...` – values that fill the placeholders, in order.

### Common format specifiers
| Specifier | Inserts the value as | Example output for `O'Brien` |
|---|---|---|
| `%s` | plain **string** (NULL → empty string) | `O'Brien` |
| `%I` | SQL **identifier** (table/column name), double-quoted **only if needed** | `"O'Brien"` |
| `%L` | SQL **literal**, single-quoted and escaped (NULL → `NULL` without quotes) | `'O''Brien'` |
| `%%` | a literal `%` sign (my addition) | `%` |

#### Example: format a simple string
```sql
SELECT FORMAT('Welcome to %s!', 'PostgreSQL') AS msg;
--          msg
-- ----------------------
--  Welcome to PostgreSQL!
```

### Working: FORMAT with table data
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (
  customer_id int PRIMARY KEY,
  first_name  text NOT NULL,
  last_name   text NOT NULL,
  city        text
);
INSERT INTO customers VALUES
  (101, 'Asha',  'Rao',   'Pune'),
  (102, 'Ravi',  'Kumar', 'Delhi'),
  (103, 'Neha',  'Singh', NULL);

-- each %s is replaced by the next argument
SELECT FORMAT('%s %s', first_name, last_name) AS full_name
FROM customers ORDER BY customer_id;
--  full_name
-- ------------
--  Asha Rao
--  Ravi Kumar
--  Neha Singh

-- NULL with %s becomes an empty string (my addition)
SELECT FORMAT('%s lives in [%s]', first_name, city) AS line
FROM customers ORDER BY customer_id;
--          line
-- ----------------------
--  Asha lives in [Pune]
--  Ravi lives in [Delhi]
--  Neha lives in []
```

### Position specifiers (`%1$s`, `%2$s`)
`%n$s` means "use argument number **n**". This lets you **reuse** an argument or change the order.
```sql
SELECT FORMAT('%1$s bought a %2$s. %1$s gave it 5 stars.', 'Karan', 'tablet') AS review;
--                      review
-- -------------------------------------------------
--  Karan bought a tablet. Karan gave it 5 stars.
```

### Building a dynamic SQL statement
```sql
SELECT FORMAT('SELECT * FROM %I WHERE customer_id = %L;', 'customers', 101)    AS q1,
       FORMAT('SELECT * FROM %I WHERE name = %L;', 'Order Items', 'O''Brien') AS q2;
--                         q1                         |                          q2
-- ----------------------------------------------------+------------------------------------------------------
--  SELECT * FROM customers WHERE customer_id = '101'; | SELECT * FROM "Order Items" WHERE name = 'O''Brien';
```
- `%I` left `customers` alone (a normal name) but **double-quoted** `"Order Items"` (it has a space).
- `%L` wrapped the value in single quotes and **doubled** the inner quote. This is what protects you from **SQL injection** when building SQL text.

Running the built SQL with `EXECUTE` in PL/pgSQL (my addition):
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, first_name text);
INSERT INTO customers VALUES (101, 'Asha'), (102, 'Ravi');

DO $$
DECLARE
  tbl  text := 'customers';
  n    bigint;
BEGIN
  EXECUTE FORMAT('SELECT COUNT(*) FROM %I WHERE customer_id >= %L', tbl, 102) INTO n;
  RAISE NOTICE 'rows found: %', n;
END $$;
-- NOTICE:  rows found: 1
```

### Width and flags (my addition)
`%[position][flags][width]type`. Width pads the value with spaces; the `-` flag makes it **left-aligned**.
```sql
SELECT FORMAT('|%10s|', 'Asha')  AS right_aligned,
       FORMAT('|%-10s|', 'Asha') AS left_aligned,
       FORMAT('%s%% done', 75)   AS percent;
--  right_aligned | left_aligned | percent
-- ---------------+--------------+----------
--  |      Asha|  | |Asha      | | 75% done
```

**One line to remember:** `FORMAT` fills `%s` (text), `%I` (identifier) and `%L` (literal) placeholders; `%I`/`%L` make dynamic SQL safe.

## ===== UPPER() =====
**`UPPER(string)`** returns the string with every lowercase letter turned into **uppercase**.

Uses:
- **Standardise** text so it looks consistent (codes, brand names).
- **Case-insensitive** comparisons: compare `UPPER(col)` with an uppercase value.

### Syntax
```sql
-- no-run
UPPER(string)      -- string = text literal or column
```

### Example table and examples
```sql
DROP TABLE IF EXISTS product CASCADE;
CREATE TABLE product (
  product_id   int PRIMARY KEY,
  product_name text NOT NULL,
  brand        text NOT NULL
);
INSERT INTO product VALUES
  (1, 'inspiron 15',   'Dell'),
  (2, 'ThinkPad e14',  'lenovo'),
  (3, 'latitude 7440', 'DELL'),
  (4, 'Pavilion x360', 'hp'),
  (5, 'vostro 3520',   'dell');

-- Example 1: product names in capitals
SELECT UPPER(product_name) AS upper_product_name
FROM product ORDER BY product_name;
--  upper_product_name
-- --------------------
--  INSPIRON 15
--  LATITUDE 7440
--  PAVILION X360
--  THINKPAD E14
--  VOSTRO 3520

-- Example 2: brand names in capitals
SELECT UPPER(brand) AS upper_brand
FROM product ORDER BY brand, product_id;
--  upper_brand
-- -------------
--  DELL
--  DELL
--  DELL
--  HP
--  LENOVO

-- Example 3: UPPER in WHERE -> finds Dell however it was typed
SELECT product_name, brand
FROM product
WHERE UPPER(brand) = 'DELL'
ORDER BY product_id;
--  product_name  | brand
-- ---------------+-------
--  inspiron 15   | Dell
--  latitude 7440 | DELL
--  vostro 3520   | dell
```
Without `UPPER`, `WHERE brand = 'DELL'` would find only one row.

### Related (my addition)
```sql
SELECT INITCAP('pavilion x360 by hp') AS title_case,       -- first letter of each word capital
       'Dell' ILIKE 'dell'               AS ilike_match;     -- Postgres-only case-insensitive LIKE
--      title_case      | ilike_match
-- ---------------------+-------------
--  Pavilion X360 By Hp | t
```
Speed tip: `WHERE UPPER(brand) = 'DELL'` cannot use a normal index on `brand`. Create an **expression index** `CREATE INDEX ON product (UPPER(brand));` (see section 13).

**One line to remember:** `UPPER` turns letters into capitals; `UPPER(col) = 'X'` gives a case-insensitive match.

## ===== LOWER() =====
**`LOWER(string)`** returns the string with every uppercase letter turned into **lowercase**, following the database's **locale** rules.

Uses: the same two as `UPPER` — making text consistent (emails, usernames) and **case-insensitive** searches.

### Syntax
```sql
-- no-run
LOWER(string)      -- string can be char, varchar or text (literal or column)
```

#### Example
```sql
SELECT LOWER('PostgreSQL') AS lower_text;
--  lower_text
-- ------------
--  postgresql
```

### Working: with a table
```sql
DROP TABLE IF EXISTS books CASCADE;
CREATE TABLE books (
  book_id    int PRIMARY KEY,
  book_title text NOT NULL,
  category   text NOT NULL
);
INSERT INTO books VALUES
  (1, 'Learning SQL',         'Programming'),
  (2, 'The Alchemist',        'Fiction'),
  (3, 'Clean Code',           'PROGRAMMING'),
  (4, 'Python Crash Course',  'programming'),
  (5, 'Wings of Fire',        'Biography');

-- Convert book titles to lowercase
SELECT LOWER(book_title) AS lower_book_title
FROM books ORDER BY book_title;
--   lower_book_title
-- ---------------------
--  clean code
--  learning sql
--  python crash course
--  the alchemist
--  wings of fire

-- LOWER in WHERE: case-insensitive category search
SELECT book_title, category
FROM books
WHERE LOWER(category) = 'programming'
ORDER BY book_id;
--      book_title      |  category
-- ---------------------+-------------
--  Learning SQL        | Programming
--  Clean Code          | PROGRAMMING
--  Python Crash Course | programming
```

### Keep data clean at insert time (my addition)
Instead of lowering on every search, store the normalised value and enforce it:
```sql
DROP TABLE IF EXISTS app_users CASCADE;
CREATE TABLE app_users (
  user_id int PRIMARY KEY,
  email   text NOT NULL
);
CREATE UNIQUE INDEX idx_app_users_email_ci ON app_users (LOWER(email));   -- unique ignoring case

INSERT INTO app_users VALUES (1, 'Asha.Rao@Mail.in');
INSERT INTO app_users VALUES (2, 'asha.rao@mail.in') ON CONFLICT DO NOTHING;  -- same email, other case
SELECT COUNT(*) AS users FROM app_users;
--  users
-- -------
--      1
```

**One line to remember:** `LOWER` turns letters into small letters; pair `LOWER(col)` with an expression index for fast case-insensitive search.

## ===== REPLACE() =====
**`REPLACE(string, from_substring, to_substring)`** returns a copy of `string` with **every** occurrence of `from_substring` swapped for `to_substring`.

Uses:
- Change text in query output **without changing the stored data**.
- **Clean and format** strings (remove dashes, fix spellings).
- Fix repeated text in many rows at once (with `UPDATE`).

### Syntax
```sql
-- no-run
REPLACE(string, from_substring, to_substring)
```
- `string` – the original text.
- `from_substring` – the text to look for.
- `to_substring` – the text to put in its place (use `''` to delete).

### Examples
```sql
-- Example 1: replace a word in a literal
SELECT REPLACE('Hello World', 'World', 'PostgreSQL') AS updated_text;
--     updated_text
-- ------------------
--  Hello PostgreSQL
```

```sql
-- Example 2: replace text in a column
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE courses (
  course_id   int PRIMARY KEY,
  course_name varchar(100) NOT NULL,
  instructor  varchar(50)  NOT NULL
);
INSERT INTO courses VALUES
  (1, 'SQL Basics',       'Asha'),
  (2, 'SQL Joins Deep Dive', 'Ravi'),
  (3, 'SQL for Analysts',  'Neha');

SELECT course_name, REPLACE(course_name, 'SQL', 'PostgreSQL') AS updated_course
FROM courses ORDER BY course_id;
--      course_name     |       updated_course
-- ---------------------+----------------------------
--  SQL Basics          | PostgreSQL Basics
--  SQL Joins Deep Dive | PostgreSQL Joins Deep Dive
--  SQL for Analysts    | PostgreSQL for Analysts
```

```sql
-- Example 3: every occurrence is replaced
SELECT REPLACE('2026-03-07', '-', '/') AS formatted_date,
       REPLACE('98-200-11-111', '-', '') AS digits_only;
--  formatted_date | digits_only
-- ----------------+-------------
--  2026/03/07     | 9820011111
```

### Changing stored data with UPDATE (my addition)
`SELECT REPLACE(...)` only changes the output. To change the table, use it in `UPDATE`:
```sql
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE courses (course_id int PRIMARY KEY, course_name text);
INSERT INTO courses VALUES (1, 'SQL Basics'), (2, 'Intro to Python'), (3, 'SQL for Analysts');

UPDATE courses
SET course_name = REPLACE(course_name, 'SQL', 'PostgreSQL')
WHERE course_name LIKE '%SQL%'
RETURNING course_id, course_name;
--  course_id |       course_name
-- -----------+-------------------------
--          1 | PostgreSQL Basics
--          3 | PostgreSQL for Analysts
```

### Case sensitivity, regexp_replace, translate (my addition)
`REPLACE` is **case-sensitive**. For patterns or case-insensitive replacement use **`regexp_replace`**; for one-character-to-one-character swaps use **`translate`**.
```sql
SELECT REPLACE('sql, SQL, Sql', 'SQL', 'PG')                  AS replace_cs,
       regexp_replace('sql, SQL, Sql', 'sql', 'PG', 'gi')     AS regexp_ci,
       regexp_replace('Phone: 98-200 11 111', '[^0-9]', '', 'g') AS only_digits,
       translate('2026-03-07', '-', '.')                       AS translated;
--    replace_cs   | regexp_ci  | only_digits |  translated
-- ----------------+------------+-------------+--------------
--  sql, PG, Sql   | PG, PG, PG | 9820011111  | 2026.03.07
```
In `regexp_replace`, flag **`g`** = all matches (default is only the first), **`i`** = ignore case.

**One line to remember:** `REPLACE(s, from, to)` swaps every exact (case-sensitive) match; use `regexp_replace` for patterns.

## ===== Aggregate FILTER clause (my addition) =====
`aggregate(...) FILTER (WHERE condition)` makes **one** aggregate look only at the rows that pass the condition. Many conditional counts/sums in **one pass**, without `CASE` tricks. (Standard SQL; supported in Postgres, not in MySQL.)
```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, city text, status text, amount numeric(8,2));
INSERT INTO orders VALUES
  (1, 'Pune',  'delivered', 500), (2, 'Pune',  'cancelled', 300),
  (3, 'Delhi', 'delivered', 800), (4, 'Delhi', 'delivered', 200),
  (5, 'Pune',  'delivered', 450), (6, 'Delhi', 'cancelled', 900);

SELECT city,
       COUNT(*)                                            AS all_orders,
       COUNT(*)    FILTER (WHERE status = 'cancelled')     AS cancelled,
       SUM(amount) FILTER (WHERE status = 'delivered')     AS delivered_revenue
FROM orders
GROUP BY city ORDER BY city;
--  city  | all_orders | cancelled | delivered_revenue
-- -------+------------+-----------+-------------------
--  Delhi |          3 |         1 |           1000.00
--  Pune  |          3 |         1 |            950.00
```
The same with `CASE` (works everywhere, but longer): `SUM(CASE WHEN status = 'delivered' THEN amount END)`.

## ===== string_agg and array_agg (my addition) =====
Both are aggregates that **collect** a group's values instead of doing math.

| Function | Returns | Example result |
|---|---|---|
| `string_agg(expr, separator [ORDER BY ...])` | one `text` | `Asha, Neha, Ravi` |
| `array_agg(expr [ORDER BY ...])` | a Postgres **array** | `{Asha,Neha,Ravi}` |

```sql
DROP TABLE IF EXISTS enrollments CASCADE;
CREATE TABLE enrollments (student text, course text);
INSERT INTO enrollments VALUES
  ('Ravi', 'DBMS'), ('Asha', 'DBMS'), ('Neha', 'DBMS'),
  ('Asha', 'Java'), ('Karan', 'Java'), ('Asha', 'DBMS');   -- duplicate row

SELECT course,
       string_agg(student, ', ' ORDER BY student)          AS students_text,
       string_agg(DISTINCT student, ', ' ORDER BY student) AS distinct_text,
       array_agg(DISTINCT student ORDER BY student)        AS students_array
FROM enrollments
GROUP BY course ORDER BY course;
--  course |     students_text      |  distinct_text   |  students_array
-- --------+------------------------+------------------+------------------
--  DBMS   | Asha, Asha, Neha, Ravi | Asha, Neha, Ravi | {Asha,Neha,Ravi}
--  Java   | Asha, Karan            | Asha, Karan      | {Asha,Karan}

-- arrays can be used further: size, first element, membership
SELECT course,
       cardinality(array_agg(DISTINCT student))          AS how_many,
       (array_agg(student ORDER BY student))[1]          AS first_alpha,
       'Neha' = ANY (array_agg(student))                 AS has_neha
FROM enrollments
GROUP BY course ORDER BY course;
--  course | how_many | first_alpha | has_neha
-- --------+----------+-------------+----------
--  DBMS   |        3 | Asha        | t
--  Java   |        2 | Asha        | f
```
With `DISTINCT`, the `ORDER BY` inside the aggregate must use the same expression as the argument.

## ===== date_trunc and age() (my addition) =====
### date_trunc(unit, value)
**Rounds a timestamp DOWN** to the start of a unit (`'year'`, `'quarter'`, `'month'`, `'week'`, `'day'`, `'hour'`, `'minute'`...). Perfect for "per month" or "per day" reports, because the result is still a real timestamp (sorts correctly, keeps the year).
```sql
SELECT date_trunc('year',  ts) AS to_year,
       date_trunc('month', ts) AS to_month,
       date_trunc('week',  ts) AS to_week,     -- weeks start on Monday
       date_trunc('hour',  ts) AS to_hour
FROM (SELECT timestamp '2026-03-07 09:15:30' AS ts) t;
--        to_year       |      to_month       |       to_week       |       to_hour
-- ---------------------+---------------------+---------------------+---------------------
--  2026-01-01 00:00:00 | 2026-03-01 00:00:00 | 2026-03-02 00:00:00 | 2026-03-07 09:00:00

DROP TABLE IF EXISTS payments CASCADE;
CREATE TABLE payments (pay_id int, paid_at timestamp, amount numeric(8,2));
INSERT INTO payments VALUES
  (1, '2026-01-05 10:00', 1000), (2, '2026-01-28 16:30', 500),
  (3, '2026-02-02 09:00', 750),  (4, '2025-02-10 12:00', 300);

SELECT date_trunc('month', paid_at)::date AS month, SUM(amount) AS total
FROM payments
GROUP BY 1 ORDER BY 1;
--    month    |  total
-- ------------+---------
--  2025-02-01 |  300.00
--  2026-01-01 | 1500.00
--  2026-02-01 |  750.00
```
Compare: `EXTRACT(MONTH ...)` would put Feb 2025 and Feb 2026 in the **same** group (month = 2). `date_trunc` keeps them apart.

### age(a, b) and age(a)
`age(later, earlier)` returns the difference as a **"symbolic" interval** in years, months and days. `age(x)` alone means `age(CURRENT_DATE, x)` (so its output changes every day).
```sql
SELECT age(date '2026-12-21', date '2000-05-15')                     AS full_age,
       EXTRACT(YEAR FROM age(date '2026-12-21', date '2000-05-15'))  AS years_only,
       date '2026-12-21' - date '2000-05-15'                         AS days_between;
--         full_age        | years_only | days_between
-- ------------------------+------------+--------------
--  26 years 7 mons 6 days |         26 |         9716

DROP TABLE IF EXISTS members CASCADE;
CREATE TABLE members (name text, born date);
INSERT INTO members VALUES ('Asha', '2001-12-22'), ('Ravi', '1998-03-10'), ('Neha', '2008-12-21');

-- age on a fixed "as of" date, and who is 18+
SELECT name,
       EXTRACT(YEAR FROM age(date '2026-12-21', born)) AS age_years,
       age(date '2026-12-21', born) >= interval '18 years'  AS adult
FROM members ORDER BY born;
--  name | age_years | adult
-- ------+-----------+-------
--  Ravi |        28 | t
--  Asha |        24 | t
--  Neha |        18 | t
```
Asha turns 25 on 22 Dec, so on 21 Dec 2026 she is still 24 — `age()` handles birthdays correctly, unlike `days / 365`. For a live report write `age(born)` (relative to today).

| Want | Use |
|---|---|
| Group by month (keeping the year) | `date_trunc('month', ts)` |
| Just the month number | `EXTRACT(MONTH FROM ts)` |
| Someone's age / tenure | `age(later, earlier)` |
| Exact number of days | `date2 - date1` |

## ===== Mini project: coaching-centre fee report =====
My own small schema: students, batches and fee payments for a coaching centre. All dates are fixed, so the outputs never change. "Today" in this project is **2026-12-21**.

```sql
DROP TABLE IF EXISTS fee_payments, cc_students, batches CASCADE;

CREATE TABLE batches (
  batch_id   int PRIMARY KEY,
  batch_name text NOT NULL,
  fee        numeric(8,2) NOT NULL
);
CREATE TABLE cc_students (
  student_id int PRIMARY KEY,
  first_name text NOT NULL,
  last_name  text NOT NULL,
  email      text NOT NULL,
  born       date NOT NULL,
  batch_id   int REFERENCES batches
);
CREATE TABLE fee_payments (
  pay_id     int PRIMARY KEY,
  student_id int REFERENCES cc_students,
  paid_at    timestamp NOT NULL,
  amount     numeric(8,2) NOT NULL,
  mode       text NOT NULL            -- 'upi', 'cash', 'card'
);

INSERT INTO batches VALUES
  (1, 'jee morning', 30000), (2, 'NEET evening', 28000), (3, 'sql weekend', 8000);

INSERT INTO cc_students VALUES
  (1, 'Asha',  'Rao',   'ASHA.RAO@mail.in',  '2008-04-11', 1),
  (2, 'Ravi',  'Kumar', 'ravi.k@mail.in',    '2007-12-25', 1),
  (3, 'Neha',  'Singh', 'Neha.S@Mail.in',    '2008-07-02', 2),
  (4, 'Karan', 'Mehta', 'karan.m@mail.in',   '1999-01-30', 3),
  (5, 'Divya', 'Shah',  'divya-shah@mail.in','2008-12-22', 2),
  (6, 'Arjun', 'Nair',  'arjun.n@mail.in',   '2001-06-06', 3);

INSERT INTO fee_payments VALUES
  (1, 1, '2026-10-03 10:15', 15000, 'upi'),
  (2, 1, '2026-11-04 11:00', 15000, 'upi'),
  (3, 2, '2026-10-05 09:30', 10000, 'cash'),
  (4, 3, '2026-10-10 17:45', 14000, 'card'),
  (5, 3, '2026-12-01 18:10', 14000, 'upi'),
  (6, 4, '2026-11-20 08:05',  8000, 'upi'),
  (7, 5, '2026-12-15 19:00',  7000, 'cash'),
  (8, 2, '2026-12-02 09:40',  5000, 'upi');

-- Q1. Clean display names and emails (CONCAT, UPPER/INITCAP, LOWER)
SELECT CONCAT(first_name, ' ', UPPER(last_name)) AS display_name,
       LOWER(email)                              AS email_clean,
       INITCAP(b.batch_name)                     AS batch
FROM cc_students s JOIN batches b USING (batch_id)
ORDER BY student_id;
--  display_name |    email_clean     |    batch
-- --------------+--------------------+--------------
--  Asha RAO     | asha.rao@mail.in   | Jee Morning
--  Ravi KUMAR   | ravi.k@mail.in     | Jee Morning
--  Neha SINGH   | neha.s@mail.in     | Neet Evening
--  Karan MEHTA  | karan.m@mail.in    | Sql Weekend
--  Divya SHAH   | divya-shah@mail.in | Neet Evening
--  Arjun NAIR   | arjun.n@mail.in    | Sql Weekend

-- Q2. Fee status per student: paid, due (SUM, COALESCE, FORMAT)
SELECT s.first_name,
       b.fee,
       COALESCE(SUM(p.amount), 0)          AS paid,
       b.fee - COALESCE(SUM(p.amount), 0)  AS due,
       FORMAT('%s has paid %s%% of the fee', s.first_name,
              round(100 * COALESCE(SUM(p.amount), 0) / b.fee)) AS note
FROM cc_students s
JOIN batches b USING (batch_id)
LEFT JOIN fee_payments p USING (student_id)
GROUP BY s.student_id, s.first_name, b.fee
ORDER BY s.student_id;
--  first_name |   fee    |   paid   |   due    |              note
-- ------------+----------+----------+----------+--------------------------------
--  Asha       | 30000.00 | 30000.00 |     0.00 | Asha has paid 100% of the fee
--  Ravi       | 30000.00 | 15000.00 | 15000.00 | Ravi has paid 50% of the fee
--  Neha       | 28000.00 | 28000.00 |     0.00 | Neha has paid 100% of the fee
--  Karan      |  8000.00 |  8000.00 |     0.00 | Karan has paid 100% of the fee
--  Divya      | 28000.00 |  7000.00 | 21000.00 | Divya has paid 25% of the fee
--  Arjun      |  8000.00 |        0 |  8000.00 | Arjun has paid 0% of the fee

-- Q3. Batch summary (COUNT, AVG, MIN, MAX, FILTER)
SELECT b.batch_name,
       COUNT(DISTINCT s.student_id)                     AS students,
       COUNT(p.pay_id)                                  AS payments,
       COALESCE(SUM(p.amount), 0)                       AS collected,
       round(AVG(p.amount), 2)                          AS avg_payment,
       MIN(p.paid_at)::date                             AS first_payment,
       MAX(p.paid_at)::date                             AS last_payment,
       COUNT(p.pay_id) FILTER (WHERE p.mode = 'upi')    AS upi_payments
FROM batches b
LEFT JOIN cc_students s USING (batch_id)
LEFT JOIN fee_payments p USING (student_id)
GROUP BY b.batch_id, b.batch_name
ORDER BY b.batch_id;
--   batch_name  | students | payments | collected | avg_payment | first_payment | last_payment | upi_payments
-- --------------+----------+----------+-----------+-------------+---------------+--------------+--------------
--  jee morning  |        2 |        4 |  45000.00 |    11250.00 | 2026-10-03    | 2026-12-02   |            3
--  NEET evening |        2 |        3 |  35000.00 |    11666.67 | 2026-10-10    | 2026-12-15   |            1
--  sql weekend  |        2 |        1 |   8000.00 |     8000.00 | 2026-11-20    | 2026-11-20   |            1

-- Q4. Monthly collection (date_trunc) and a month label (to_char)
SELECT date_trunc('month', paid_at)::date      AS month,
       to_char(date_trunc('month', paid_at), 'Mon YYYY') AS label,
       SUM(amount)                             AS collected,
       string_agg(DISTINCT mode, '/' ORDER BY mode) AS modes
FROM fee_payments
GROUP BY 1, 2 ORDER BY 1;
--    month    |  label   | collected |     modes
-- ------------+----------+-----------+---------------
--  2026-10-01 | Oct 2026 |  39000.00 | card/cash/upi
--  2026-11-01 | Nov 2026 |  23000.00 | upi
--  2026-12-01 | Dec 2026 |  26000.00 | cash/upi

-- Q5. Each student's latest payment (ROW_NUMBER)
SELECT first_name, paid_at::date AS last_paid, amount
FROM (SELECT s.first_name, p.paid_at, p.amount,
             ROW_NUMBER() OVER (PARTITION BY p.student_id ORDER BY p.paid_at DESC) AS rn
      FROM fee_payments p JOIN cc_students s USING (student_id)) t
WHERE rn = 1
ORDER BY first_name;
--  first_name | last_paid  |  amount
-- ------------+------------+----------
--  Asha       | 2026-11-04 | 15000.00
--  Divya      | 2026-12-15 |  7000.00
--  Karan      | 2026-11-20 |  8000.00
--  Neha       | 2026-12-01 | 14000.00
--  Ravi       | 2026-12-02 |  5000.00
-- (Arjun has no payments, so he has no row here.)

-- Q6. Age of each student on 2026-12-21 and adult flag (age, EXTRACT)
SELECT first_name,
       age(date '2026-12-21', born)                     AS exact_age,
       EXTRACT(YEAR FROM age(date '2026-12-21', born))  AS years,
       EXTRACT(YEAR FROM age(date '2026-12-21', born)) >= 18 AS adult
FROM cc_students ORDER BY born DESC;
--  first_name |        exact_age         | years | adult
-- ------------+--------------------------+-------+-------
--  Divya      | 17 years 11 mons 30 days |    17 | f
--  Neha       | 18 years 5 mons 19 days  |    18 | t
--  Asha       | 18 years 8 mons 10 days  |    18 | t
--  Ravi       | 18 years 11 mons 27 days |    18 | t
--  Arjun      | 25 years 6 mons 15 days  |    25 | t
--  Karan      | 27 years 10 mons 22 days |    27 | t
-- (Divya turns 18 tomorrow, 2026-12-22, so she is not yet an adult.)

-- Q7. Students per batch as a list (string_agg, array_agg)
SELECT b.batch_name,
       string_agg(s.first_name, ', ' ORDER BY s.first_name) AS names,
       array_agg(s.student_id ORDER BY s.student_id)        AS ids
FROM batches b JOIN cc_students s USING (batch_id)
GROUP BY b.batch_id, b.batch_name ORDER BY b.batch_id;
--   batch_name  |    names     |  ids
-- --------------+--------------+-------
--  jee morning  | Asha, Ravi   | {1,2}
--  NEET evening | Divya, Neha  | {3,5}
--  sql weekend  | Arjun, Karan | {4,6}

-- Q8. Students with nothing paid yet, and a reminder line (REPLACE, FORMAT)
SELECT FORMAT('Dear %s, fee of Rs %s for %s is pending.',
              s.first_name, b.fee, REPLACE(INITCAP(b.batch_name), ' ', '-')) AS reminder
FROM cc_students s JOIN batches b USING (batch_id)
WHERE NOT EXISTS (SELECT 1 FROM fee_payments p WHERE p.student_id = s.student_id)
ORDER BY s.student_id;
--                          reminder
-- -----------------------------------------------------------
--  Dear Arjun, fee of Rs 8000.00 for Sql-Weekend is pending.
```

What each query practises:
| Query | Functions |
|---|---|
| Q1 | `CONCAT`, `UPPER`, `LOWER`, `INITCAP` |
| Q2 | `SUM`, `COALESCE`, `FORMAT` (with `%%`), `round` |
| Q3 | `COUNT(DISTINCT)`, `COUNT(col)`, `SUM`, `AVG`, `MIN`, `MAX`, `FILTER` |
| Q4 | `date_trunc`, `to_char`, `string_agg(DISTINCT ...)` |
| Q5 | `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ... DESC)` |
| Q6 | `age`, `EXTRACT` |
| Q7 | `string_agg`, `array_agg` |
| Q8 | `FORMAT`, `REPLACE`, `INITCAP`, `NOT EXISTS` |

Note `COUNT(p.pay_id)` (not `COUNT(*)`) in Q3: after a `LEFT JOIN`, a student with no payments still produces one row with NULL `pay_id`; `COUNT(*)` would count it, `COUNT(p.pay_id)` does not.

### One line to remember
Aggregates (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, plus `FILTER`, `string_agg`, `array_agg`) squeeze many rows into one value per group, `ROW_NUMBER` numbers rows without squeezing them, date functions (`CURRENT_DATE`, `EXTRACT`, `date_trunc`, `age`) slice time, and string functions (`CONCAT`, `FORMAT`, `UPPER`, `LOWER`, `REPLACE`) shape text.

## Practice questions

**1.** A `marks` column has values 90, 70, NULL, 80. What do `COUNT(*)`, `COUNT(marks)`, `SUM(marks)` and `AVG(marks)` return?

<details><summary>Answer</summary>

`COUNT(*)` = **4** (all rows), `COUNT(marks)` = **3** (NULL skipped), `SUM(marks)` = **240**, `AVG(marks)` = 240 / 3 = **80** (shown as `80.0000000000000000`). The NULL is ignored, not treated as 0.
</details>

**2.** Write a query that returns the **2 highest-paid** employees in **each** department.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (name text, department text, salary int);
INSERT INTO employees VALUES
  ('Asha', 'IT', 70000), ('Ravi', 'IT', 82000), ('Neha', 'IT', 64000),
  ('Karan', 'HR', 50000), ('Divya', 'HR', 55000);

SELECT department, name, salary
FROM (SELECT *, ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS rn
      FROM employees) t
WHERE rn <= 2
ORDER BY department, salary DESC;
--  department | name  | salary
-- ------------+-------+--------
--  HR         | Divya |  55000
--  HR         | Karan |  50000
--  IT         | Ravi  |  82000
--  IT         | Asha  |  70000
```
`WHERE rn <= 2` must be in the outer query, because window functions are computed after `WHERE`.
</details>

**3.** What is the result of each: `CONCAT('A', NULL, 'B')`, `'A' || NULL || 'B'`, `CONCAT_WS('-', 'A', NULL, 'B')`?

<details><summary>Answer</summary>

`'AB'`, `NULL`, `'A-B'`. `CONCAT` and `CONCAT_WS` skip NULLs; `||` returns NULL if any part is NULL.
</details>

**4.** You need total sales per month across two years. Why is `GROUP BY EXTRACT(MONTH FROM sold_at)` wrong, and what should you use?

<details><summary>Answer</summary>

`EXTRACT(MONTH ...)` returns only 1–12, so January 2025 and January 2026 fall into the **same** group. Use `GROUP BY date_trunc('month', sold_at)` (keeps the year), or group by both `EXTRACT(YEAR ...)` and `EXTRACT(MONTH ...)`.
</details>
