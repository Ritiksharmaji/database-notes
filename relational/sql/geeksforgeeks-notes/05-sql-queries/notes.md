# SQL Queries
> Source topics: GeeksforGeeks SQL tutorial, section 5. Notes are in my own words.

This section is about the four everyday statements (**CRUD**):

| Letter | Meaning | SQL statement |
|---|---|---|
| C | Create rows | `INSERT` |
| R | Read rows | `SELECT` |
| U | Update rows | `UPDATE` |
| D | Delete rows | `DELETE` |

Plus two extras: **deleting duplicate rows** and **dynamic SQL** (building a query as text at run time).

`INSERT`, `UPDATE` and `DELETE` are **DML** (Data Manipulation Language) commands. `SELECT` is often called **DQL** (Data Query Language).

## ===== SELECT Query =====
`SELECT` **reads** data from one or more tables and returns it as a **result set** (rows and columns). It never changes the table.

What `SELECT` can do:
- Return **all columns** with `*`, or **only the columns you name**.
- **Filter** rows with `WHERE` and **sort** them with `ORDER BY`.
- **Group** rows (`GROUP BY`), **filter groups** (`HAVING`) and **combine tables** (`JOIN`).

### Syntax
```sql
-- no-run
SELECT column1, column2, ...
FROM table_name;
```
- `column1, column2` – the columns you want back.
- `table_name` – the table to read from.

Full order of clauses (my addition – the order you must **write** them):
```
SELECT  ->  FROM  ->  WHERE  ->  GROUP BY  ->  HAVING  ->  ORDER BY  ->  LIMIT
```

### Demo table + all eight examples
One block, so every query uses the same data.
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    first_name  VARCHAR(30),
    last_name   VARCHAR(30),
    age         INT,
    country     VARCHAR(30)
);
INSERT INTO customers VALUES
    (1, 'Asha',  'Rao',    21, 'India'),
    (2, 'Ravi',  'Kumar',  34, 'India'),
    (3, 'Neha',  'Gupta',  21, 'Nepal'),
    (4, 'Karan', 'Mehta',  45, 'UAE'),
    (5, 'Meera', 'Iyer',   29, 'India'),
    (6, 'Vikram','Singh',  38, 'Nepal');

-- Intro: two columns
SELECT customer_id, first_name FROM customers WHERE customer_id <= 2;
--  customer_id | first_name
-- -------------+------------
--            1 | Asha
--            2 | Ravi

-- Example 1: specific columns
SELECT first_name, last_name FROM customers WHERE customer_id <= 3;
--  first_name | last_name
-- ------------+-----------
--  Asha       | Rao
--  Ravi       | Kumar
--  Neha       | Gupta

-- Example 2: all columns with *
SELECT * FROM customers WHERE customer_id = 4;
--  customer_id | first_name | last_name | age | country
-- -------------+------------+-----------+-----+---------
--            4 | Karan      | Mehta     |  45 | UAE

-- Example 3: WHERE filters rows
SELECT first_name FROM customers WHERE age = 21;
--  first_name
-- ------------
--  Asha
--  Neha

-- Example 4: GROUP BY + COUNT(*) with an alias
SELECT country, COUNT(*) AS customer_count
FROM customers GROUP BY country ORDER BY country;
--  country | customer_count
-- ---------+----------------
--  India   |              3
--  Nepal   |              2
--  UAE     |              1

-- Example 5: DISTINCT removes repeated values
SELECT DISTINCT country FROM customers ORDER BY country;
--  country
-- ---------
--  India
--  Nepal
--  UAE

-- Example 6: HAVING filters groups (after GROUP BY)
SELECT country, COUNT(*) AS customer_count
FROM customers GROUP BY country
HAVING COUNT(*) >= 2 ORDER BY country;
--  country | customer_count
-- ---------+----------------
--  India   |              3
--  Nepal   |              2

-- Example 7: ORDER BY ... DESC (oldest first)
SELECT first_name, age FROM customers ORDER BY age DESC;
--  first_name | age
-- ------------+-----
--  Karan      |  45
--  Vikram     |  38
--  Ravi       |  34
--  Meera      |  29
--  Asha       |  21
--  Neha       |  21

-- Example 8: LIMIT returns only the first N rows
SELECT customer_id, first_name FROM customers ORDER BY customer_id LIMIT 3;
--  customer_id | first_name
-- -------------+------------
--            1 | Asha
--            2 | Ravi
--            3 | Neha
```

**WHERE vs HAVING:** `WHERE` filters **single rows before** grouping. `HAVING` filters **groups after** grouping, so it can use `COUNT`, `SUM` etc.

### LIMIT in other databases (my addition)
`LIMIT` is not in every database.
```sql
-- no-run
-- SQL Server
SELECT TOP 3 customer_id, first_name FROM customers ORDER BY customer_id;

-- Oracle 12c+ / standard SQL (PostgreSQL also accepts this)
SELECT customer_id, first_name FROM customers ORDER BY customer_id
FETCH FIRST 3 ROWS ONLY;
```

| Database | First 3 rows |
|---|---|
| PostgreSQL / MySQL / SQLite | `LIMIT 3` |
| SQL Server | `SELECT TOP 3 ...` |
| Oracle 12c+ / standard | `FETCH FIRST 3 ROWS ONLY` |

Tip: always use `ORDER BY` with `LIMIT`. Without it, "first 3" has no fixed meaning.

### In short
SELECT reads data: choose columns, filter with WHERE, group with GROUP BY/HAVING, sort with ORDER BY, cut with LIMIT.

## ===== INSERT INTO Statement =====
`INSERT INTO` **adds new rows** to a table. You can:
- add **one row** or **many rows**,
- fill **all columns** or **only some**,
- give the values **directly**, or **copy** them from another table with a `SELECT`.

### 1. Insert into all columns
Values must be in the **same order** as the columns were created.
```sql
-- no-run
INSERT INTO table_name VALUES (value_1, value_2, value_3, ...);
```
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (
    roll_no INT PRIMARY KEY,
    name    VARCHAR(30),
    city    VARCHAR(30),
    phone   VARCHAR(15),
    age     INT
);
INSERT INTO student VALUES (1, 'Asha', 'Pune', 'XXXXXXXXXX', 19);

SELECT * FROM student;
--  roll_no | name | city |   phone    | age
-- ---------+------+------+------------+-----
--        1 | Asha | Pune | XXXXXXXXXX |  19
```

### 2. Insert into specific columns
You list the columns. Columns you skip get their **default** (here `NULL`, because there is no DEFAULT).
```sql
-- no-run
INSERT INTO table_name (col_1, col_2, col_3) VALUES (value_1, value_2, value_3);
```
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (
    roll_no INT PRIMARY KEY,
    name    VARCHAR(30),
    city    VARCHAR(30),
    phone   VARCHAR(15),
    age     INT
);
INSERT INTO student (roll_no, name, age) VALUES (2, 'Ravi', 20);

SELECT * FROM student;
--  roll_no | name | city | phone | age
-- ---------+------+------+-------+-----
--        2 | Ravi |      |       |  20
```

Tip (my addition): **always list the columns** in real code. If someone adds a column to the table later, an INSERT without a column list breaks.

### 3. Copy rows from another table: INSERT INTO ... SELECT
Instead of `VALUES`, put a `SELECT`. Every row the SELECT returns is inserted.

| Method | Syntax |
|---|---|
| All columns | `INSERT INTO target SELECT * FROM source;` |
| Some columns | `INSERT INTO target (c1, c2) SELECT c1, c2 FROM source;` |
| Only some rows | `INSERT INTO target SELECT * FROM source WHERE condition;` |

```sql
DROP TABLE IF EXISTS student, old_student CASCADE;
CREATE TABLE old_student (roll_no INT, name VARCHAR(30), city VARCHAR(30), phone VARCHAR(15), age INT);
CREATE TABLE student     (roll_no INT, name VARCHAR(30), city VARCHAR(30), phone VARCHAR(15), age INT);
INSERT INTO old_student VALUES
    (11, 'Neha',  'Delhi',  '9000000011', 22),
    (12, 'Karan', 'Surat',  '9000000012', 19),
    (13, 'Meera', 'Mumbai', '9000000013', 24);

-- Method 1: copy everything
INSERT INTO student SELECT * FROM old_student;
SELECT count(*) FROM student;
-- result: 3

-- Method 2: copy only name and age (other columns become NULL)
TRUNCATE student;
INSERT INTO student (name, age) SELECT name, age FROM old_student;
SELECT roll_no, name, age FROM student ORDER BY name;
--  roll_no | name  | age
-- ---------+-------+-----
--          | Karan |  19
--          | Meera |  24
--          | Neha  |  22

-- Method 3: copy only students older than 20
TRUNCATE student;
INSERT INTO student SELECT * FROM old_student WHERE age > 20;
SELECT name, age FROM student ORDER BY name;
--  name  | age
-- -------+-----
--  Meera |  24
--  Neha  |  22
```

### In short
`INSERT INTO t VALUES (...)` for new data, `INSERT INTO t SELECT ...` to copy data from a query.

## ===== Insert Multiple Rows =====
`INSERT INTO` (a DML command) can add **several rows in one statement**. This is shorter and faster than one INSERT per row (one round trip to the server instead of many).

### Way 1: many tuples in one VALUES list
```sql
-- no-run
INSERT INTO table_name (col1, col2, col3)
VALUES (v1, v2, v3),
       (v1, v2, v3),
       (v1, v2, v3);
```
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
    employee_id   INT PRIMARY KEY,
    employee_name VARCHAR(40),
    age           INT,
    department    VARCHAR(30)
);
INSERT INTO employees (employee_id, employee_name, age, department) VALUES
    (1, 'Asha',  27, 'Engineering'),
    (2, 'Ravi',  33, 'Marketing'),
    (3, 'Neha',  41, 'Sales'),
    (4, 'Karan', 36, 'Human Resources');

SELECT * FROM employees ORDER BY employee_id;
--  employee_id | employee_name | age |   department
-- -------------+---------------+-----+-----------------
--            1 | Asha          |  27 | Engineering
--            2 | Ravi          |  33 | Marketing
--            3 | Neha          |  41 | Sales
--            4 | Karan         |  36 | Human Resources
```

### Way 2: INSERT INTO ... SELECT (many rows from a query)
Useful to **copy**, **filter** or **transform** data while inserting:
- no need to type the values by hand,
- you can insert **only rows that match a condition**.
```sql
DROP TABLE IF EXISTS employees, new_employees CASCADE;
CREATE TABLE employees     (employee_id INT PRIMARY KEY, employee_name VARCHAR(40), age INT, department VARCHAR(30));
CREATE TABLE new_employees (employee_id INT PRIMARY KEY, employee_name VARCHAR(40), age INT, department VARCHAR(30));
INSERT INTO new_employees VALUES
    (10, 'Meera',  28, 'Sales'),
    (11, 'Vikram', 39, 'Engineering'),
    (12, 'Pooja',  45, 'Finance');

INSERT INTO employees (employee_id, employee_name, age, department)
SELECT employee_id, upper(employee_name), age, department    -- transform while copying
FROM new_employees
WHERE age > 30;

SELECT * FROM employees ORDER BY employee_id;
--  employee_id | employee_name | age | department
-- -------------+---------------+-----+-------------
--           11 | VIKRAM        |  39 | Engineering
--           12 | POOJA         |  45 | Finance
```

### Rule: the number of values must match the number of columns
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (employee_id INT PRIMARY KEY, employee_name VARCHAR(40), age INT);

DO $$
BEGIN
    INSERT INTO employees (employee_id, employee_name, age) VALUES (1, 'Asha', 27), (2, 'Ravi');
EXCEPTION WHEN syntax_error THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  VALUES lists must all be the same length

DO $$
BEGIN
    INSERT INTO employees (employee_id, employee_name) VALUES (1, 'Asha', 27);
EXCEPTION WHEN syntax_error THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  INSERT has more expressions than target columns
```

### More ways (my addition)
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (employee_id INT PRIMARY KEY, employee_name VARCHAR(40));

-- generate many rows with generate_series
INSERT INTO employees
SELECT n, 'Emp ' || n FROM generate_series(1, 5) AS n;

-- RETURNING shows what was inserted
INSERT INTO employees VALUES (6, 'Asha'), (7, 'Ravi') RETURNING employee_id;
--  employee_id
-- -------------
--            6
--            7

SELECT count(*) FROM employees;
-- result: 7
```
For very large files, PostgreSQL has `COPY table FROM 'file.csv' WITH (FORMAT csv)` (or `\copy` in psql); MySQL has `LOAD DATA INFILE`.

### In short
One INSERT can carry many rows: list many `(...)` tuples, or use `INSERT ... SELECT`.

## ===== UPDATE Statement =====
`UPDATE` **changes values in rows that already exist**. The `WHERE` clause decides **which rows** change.

### Syntax
```sql
-- no-run
UPDATE table_name
SET column1 = value1, column2 = value2
WHERE condition;
```
- `table_name` – the table to change.
- `SET` – which columns get which new values (separate them with **commas**).
- `WHERE` – which rows to change. **Leave it out and every row changes.**

### Examples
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

### In short
UPDATE = SET new values WHERE condition. No WHERE = all rows.

## ===== DELETE Statement =====
`DELETE` **removes rows** from a table. The **table itself stays** (its columns, constraints and indexes are kept). This is different from `DROP TABLE`, which removes the whole table.

Key points:
- Rows are chosen by a **condition** (`WHERE`).
- The table structure, constraints and indexes remain.
- It can remove **one row, many rows or all rows**.

### Syntax
```sql
-- no-run
DELETE FROM table_name WHERE some_condition;
```
- `table_name` – the table.
- `some_condition` – which rows to remove. **No WHERE = all rows are removed.**

There is **no `*`** in DELETE. `DELETE * FROM employees;` is **invalid** SQL (MS Access allows it, real SQL databases do not).
```sql
-- no-run
DELETE * FROM employees;
-- PostgreSQL: ERROR:  syntax error at or near "*"
```

### Examples
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
    id         INT PRIMARY KEY,
    name       VARCHAR(30),
    email      VARCHAR(60),
    department VARCHAR(30)
);
INSERT INTO employees VALUES
    (1, 'Asha',  'asha@co.in',  'Development'),
    (2, 'Ravi',  'ravi@co.in',  'Testing'),
    (3, 'Neha',  'neha@co.in',  'Development'),
    (4, 'Karan', 'karan@co.in', 'HR'),
    (5, 'Meera', 'meera@co.in', 'Development');

-- Intro: remove one row by id
DELETE FROM employees WHERE id = 5;

-- Example 1: one row by name
DELETE FROM employees WHERE name = 'Karan';
SELECT id, name FROM employees ORDER BY id;
--  id | name
-- ----+------
--   1 | Asha
--   2 | Ravi
--   3 | Neha

-- Example 2: many rows with one condition
DELETE FROM employees WHERE department = 'Development';
SELECT id, name, department FROM employees;
--  id | name | department
-- ----+------+------------
--   2 | Ravi | Testing

-- Example 3: all rows (no WHERE). Table stays, but is empty.
DELETE FROM employees;
SELECT count(*) FROM employees;
-- result: 0
```

### Undo a DELETE with ROLLBACK
DELETE is DML, so inside a **transaction** you can undo it with `ROLLBACK`. Use it to recover from a mistake, or to test a delete and then cancel it.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(30));
INSERT INTO employees VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha');

BEGIN;
DELETE FROM employees;                 -- oops, all rows
SELECT count(*) FROM employees;        -- inside the transaction
-- result: 0
ROLLBACK;                              -- undo

SELECT count(*) FROM employees;
-- result: 3
```
SQL Server writes `BEGIN TRANSACTION;` instead of `BEGIN;`. In psql/most tools each statement is **auto-committed** unless you start a transaction first, so after a plain DELETE it is too late to roll back.

### DELETE vs TRUNCATE vs DROP (my addition)
| | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Removes | chosen rows (or all) | all rows | the whole table |
| WHERE allowed | yes | no | no |
| Table stays | yes | yes | no |
| Speed on big tables | slower (row by row) | very fast | fast |
| Fires row triggers | yes | no | no |
| Rollback in PostgreSQL | yes | yes (inside a transaction) | yes (inside a transaction) |
| Type | DML | DDL | DDL |

### In short
DELETE removes rows, not the table. No WHERE = empty table. Use a transaction if you may need to undo.

## ===== Delete Duplicate Rows =====
**Duplicate rows** are rows that repeat the same data. They usually come from **import mistakes** or a **missing constraint** (no UNIQUE / PK on the right columns).

Why they hurt:
- **wrong results** (counts and sums too high),
- **wasted storage**,
- **slower queries**.

Useful tools: `COUNT()` with `GROUP BY`, and the window function `ROW_NUMBER()`.

In the examples, a "duplicate" means: **same `first_name` and same `country`**. We **keep the row with the smallest `customer_id`** and delete the others.

### Step 1: find the duplicates
```sql
DROP TABLE IF EXISTS customer CASCADE;
CREATE TABLE customer (customer_id INT PRIMARY KEY, first_name VARCHAR(30), country VARCHAR(30));
INSERT INTO customer VALUES
    (1, 'Asha', 'India'), (2, 'Ravi', 'India'), (3, 'Asha', 'India'),
    (4, 'Neha', 'Nepal'), (5, 'Ravi', 'India'), (6, 'Asha', 'India'),
    (7, 'Asha', 'Nepal');

SELECT first_name, country, COUNT(*) AS times
FROM customer
GROUP BY first_name, country
HAVING COUNT(*) > 1
ORDER BY first_name;
--  first_name | country | times
-- ------------+---------+-------
--  Asha       | India   |     3
--  Ravi       | India   |     2
```

Which rows each method keeps:
```
 id | first_name | country   group (Asha, India): ids 1, 3, 6 -> keep 1, delete 3, 6
----+------------+---------  group (Ravi, India): ids 2, 5    -> keep 2, delete 5
  1 | Asha       | India     (Neha, Nepal) and (Asha, Nepal) appear once -> keep
  2 | Ravi       | India
  3 | Asha       | India     <- delete
  4 | Neha       | Nepal
  5 | Ravi       | India     <- delete
  6 | Asha       | India     <- delete
  7 | Asha       | Nepal
```
Every method below should leave ids **1, 2, 4, 7**.

### Method 1: GROUP BY + MIN()
Keep the smallest id of each group; delete every id that is **not** one of those.
```sql
DROP TABLE IF EXISTS customer CASCADE;
CREATE TABLE customer (customer_id INT PRIMARY KEY, first_name VARCHAR(30), country VARCHAR(30));
INSERT INTO customer VALUES
    (1, 'Asha', 'India'), (2, 'Ravi', 'India'), (3, 'Asha', 'India'),
    (4, 'Neha', 'Nepal'), (5, 'Ravi', 'India'), (6, 'Asha', 'India'),
    (7, 'Asha', 'Nepal');

DELETE FROM customer
WHERE customer_id NOT IN (
    SELECT MIN(customer_id)
    FROM customer
    GROUP BY first_name, country
);

SELECT customer_id FROM customer ORDER BY customer_id;
-- result: 1, 2, 4, 7
```
MySQL note: MySQL does not let you read the same table in a subquery of a DELETE (error 1093); there you wrap the subquery in another `SELECT ... FROM (...) AS t`.

### Method 2: ROW_NUMBER()
`ROW_NUMBER()` numbers the rows **inside each group** (1, 2, 3...). Row 1 is the one we keep; any row with number **> 1** is a duplicate.
```sql
DROP TABLE IF EXISTS customer CASCADE;
CREATE TABLE customer (customer_id INT PRIMARY KEY, first_name VARCHAR(30), country VARCHAR(30));
INSERT INTO customer VALUES
    (1, 'Asha', 'India'), (2, 'Ravi', 'India'), (3, 'Asha', 'India'),
    (4, 'Neha', 'Nepal'), (5, 'Ravi', 'India'), (6, 'Asha', 'India'),
    (7, 'Asha', 'Nepal');

-- look first
SELECT customer_id, first_name, country,
       ROW_NUMBER() OVER (PARTITION BY first_name, country ORDER BY customer_id) AS rn
FROM customer
ORDER BY first_name, country, rn;
--  customer_id | first_name | country | rn
-- -------------+------------+---------+----
--            1 | Asha       | India   |  1
--            3 | Asha       | India   |  2
--            6 | Asha       | India   |  3
--            7 | Asha       | Nepal   |  1
--            4 | Neha       | Nepal   |  1
--            2 | Ravi       | India   |  1
--            5 | Ravi       | India   |  2

-- then delete rn > 1
DELETE FROM customer
WHERE customer_id IN (
    SELECT customer_id
    FROM (SELECT customer_id,
                 ROW_NUMBER() OVER (PARTITION BY first_name, country ORDER BY customer_id) AS rn
          FROM customer) AS numbered
    WHERE rn > 1
);

SELECT customer_id FROM customer ORDER BY customer_id;
-- result: 1, 2, 4, 7
```

### Method 3: CTE (Common Table Expression)
Same idea, but the "find duplicates" part is given a name with `WITH`, which reads more clearly.
```sql
DROP TABLE IF EXISTS customer CASCADE;
CREATE TABLE customer (customer_id INT PRIMARY KEY, first_name VARCHAR(30), country VARCHAR(30));
INSERT INTO customer VALUES
    (1, 'Asha', 'India'), (2, 'Ravi', 'India'), (3, 'Asha', 'India'),
    (4, 'Neha', 'Nepal'), (5, 'Ravi', 'India'), (6, 'Asha', 'India'),
    (7, 'Asha', 'Nepal');

WITH duplicate_rows AS (
    SELECT customer_id,
           ROW_NUMBER() OVER (PARTITION BY first_name, country ORDER BY customer_id) AS rn
    FROM customer
)
DELETE FROM customer
WHERE customer_id IN (SELECT customer_id FROM duplicate_rows WHERE rn > 1)
RETURNING customer_id AS deleted_id;
--  deleted_id
-- ------------
--           3
--           5
--           6
```
SQL Server lets you delete **through** the CTE directly (`WITH d AS (...) DELETE FROM d WHERE rn > 1;`). PostgreSQL does not, so we join back by id as above.

### Method 4: temporary table (keep one row per group)
1. Copy one row per group into a temp table.
2. Empty the original table.
3. Copy the rows back.
```sql
-- no-run
-- MySQL style
DROP TEMPORARY TABLE IF EXISTS unique_customers;
CREATE TEMPORARY TABLE unique_customers AS
SELECT MIN(customer_id) AS customer_id, first_name, country
FROM customer GROUP BY first_name, country;
```
PostgreSQL version (no `TEMPORARY` in `DROP`):
```sql
DROP TABLE IF EXISTS customer CASCADE;
CREATE TABLE customer (customer_id INT PRIMARY KEY, first_name VARCHAR(30), country VARCHAR(30));
INSERT INTO customer VALUES
    (1, 'Asha', 'India'), (2, 'Ravi', 'India'), (3, 'Asha', 'India'),
    (4, 'Neha', 'Nepal'), (5, 'Ravi', 'India'), (6, 'Asha', 'India'),
    (7, 'Asha', 'Nepal');

DROP TABLE IF EXISTS unique_customers;
CREATE TEMPORARY TABLE unique_customers AS
SELECT MIN(customer_id) AS customer_id, first_name, country
FROM customer
GROUP BY first_name, country;

TRUNCATE customer;
INSERT INTO customer SELECT * FROM unique_customers;
DROP TABLE unique_customers;

SELECT customer_id FROM customer ORDER BY customer_id;
-- result: 1, 2, 4, 7
```

### Method 5: DISTINCT + INSERT INTO (fully identical rows)
When the rows are **completely identical** (no id column to tell them apart), `SELECT DISTINCT` builds the clean set.
```sql
DROP TABLE IF EXISTS visit CASCADE;
CREATE TABLE visit (first_name VARCHAR(30), country VARCHAR(30));
INSERT INTO visit VALUES ('Asha','India'), ('Asha','India'), ('Ravi','India'),
                         ('Ravi','India'), ('Ravi','India'), ('Neha','Nepal');

DROP TABLE IF EXISTS visit_clean;
CREATE TEMPORARY TABLE visit_clean AS SELECT DISTINCT * FROM visit;
TRUNCATE visit;
INSERT INTO visit SELECT * FROM visit_clean;

SELECT * FROM visit ORDER BY first_name;
--  first_name | country
-- ------------+---------
--  Asha       | India
--  Neha       | Nepal
--  Ravi       | India
```

### Bonus: PostgreSQL `ctid` (my addition)
Every PostgreSQL row has a hidden physical address `ctid`, so you can remove identical rows **without** an id and without a temp table.
```sql
DROP TABLE IF EXISTS visit CASCADE;
CREATE TABLE visit (first_name VARCHAR(30), country VARCHAR(30));
INSERT INTO visit VALUES ('Asha','India'), ('Asha','India'), ('Ravi','India'), ('Ravi','India');

DELETE FROM visit a
USING visit b
WHERE a.ctid > b.ctid
  AND a.first_name = b.first_name
  AND a.country    = b.country;

SELECT count(*) FROM visit;
-- result: 2
```
After cleaning, add a `UNIQUE (first_name, country)` constraint so duplicates cannot come back.

### Benefits of removing duplicates
- **Data integrity** – reports and counts are correct.
- **Performance** – less data to scan.
- **Storage** – space is freed.

### In short
Find duplicates with `GROUP BY ... HAVING COUNT(*) > 1`; keep one per group (MIN id or ROW_NUMBER = 1) and delete the rest; then add a UNIQUE constraint.

## ===== Dynamic SQL =====
**Static SQL** is written in full before the program runs. **Dynamic SQL** is a query that is **built as a text string while the program runs**, and then executed.

When you need it:
- the **table or column name** is only known at run time,
- the **filters** depend on what the user chose,
- the query shape changes with **conditions or program logic**.

### SQL Server form (the one usually taught)
```sql
-- no-run
-- SQL Server (T-SQL)
EXEC sp_executesql N'SELECT * FROM employees';
```
- `EXEC` – runs something.
- `sp_executesql` – a built-in **system stored procedure** that runs a SQL string.
- `N'...'` – the `N` makes the string **Unicode** (`NVARCHAR`).

Steps to build and run it in SQL Server:
1. **Declare** variables: one for the table name, one for the SQL text (both `NVARCHAR`).
2. **Assign** the table name.
3. **Build** the statement by joining text; wrap the name with `QUOTENAME()` so it is safely quoted.
4. **Execute** the text with `sp_executesql`.
```sql
-- no-run
-- SQL Server (T-SQL)
DECLARE @table_name NVARCHAR(128) = N'employees';
DECLARE @sql        NVARCHAR(MAX);

SET @sql = N'SELECT * FROM ' + QUOTENAME(@table_name);
EXEC sp_executesql @sql;

-- with a parameter (safe for user values)
SET @sql = N'SELECT * FROM employees WHERE department = @dept';
EXEC sp_executesql @sql, N'@dept NVARCHAR(30)', @dept = N'Sales';
```

### PostgreSQL form
PostgreSQL has no `sp_executesql`. Inside **PL/pgSQL** (a `DO` block or a function) you use:
- `EXECUTE <text>` – run a SQL string,
- `format()` – build the string safely:
  - `%I` = **identifier** (table/column name), quoted if needed (like `QUOTENAME`),
  - `%L` = **literal** (a value), put in single quotes with escaping,
  - `%s` = plain text, **no quoting** (dangerous with user input),
- `EXECUTE ... USING` – pass values as **parameters** `$1, $2` (like `sp_executesql` parameters).

| Job | SQL Server | PostgreSQL |
|---|---|---|
| Run a string | `EXEC sp_executesql @sql` | `EXECUTE sql_text` |
| Quote a name | `QUOTENAME(@t)` | `format('%I', t)` or `quote_ident(t)` |
| Quote a value | (use parameters) | `format('%L', v)` or `quote_literal(v)` |
| Parameters | `@p` + type list | `$1` + `USING v` |

#### Example 1: table name chosen at run time
```sql
DROP TABLE IF EXISTS staff_2025, staff_2026 CASCADE;
CREATE TABLE staff_2025 (id INT, name VARCHAR(30));
CREATE TABLE staff_2026 (id INT, name VARCHAR(30));
INSERT INTO staff_2025 VALUES (1, 'Asha'), (2, 'Ravi');
INSERT INTO staff_2026 VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha');

DO $$
DECLARE
    yr        INT := 2026;
    tbl       TEXT;
    sql_text  TEXT;
    total     INT;
BEGIN
    tbl      := 'staff_' || yr;                              -- 1-2. decide the name
    sql_text := format('SELECT count(*) FROM %I', tbl);      -- 3. build safely
    RAISE NOTICE 'Running: %', sql_text;
    EXECUTE sql_text INTO total;                             -- 4. execute
    RAISE NOTICE '% has % rows', tbl, total;
END $$;
-- NOTICE:  Running: SELECT count(*) FROM staff_2026
-- NOTICE:  staff_2026 has 3 rows
```

#### Example 2: a function that returns rows for any filter column
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(30), department VARCHAR(30), city VARCHAR(30));
INSERT INTO employees VALUES
    (1, 'Asha',  'Sales', 'Pune'),
    (2, 'Ravi',  'IT',    'Delhi'),
    (3, 'Neha',  'Sales', 'Delhi'),
    (4, 'Karan', 'IT',    'Pune');

CREATE OR REPLACE FUNCTION find_employees(col TEXT, val TEXT)
RETURNS TABLE (id INT, name VARCHAR) AS $$
BEGIN
    RETURN QUERY EXECUTE
        format('SELECT id, name FROM employees WHERE %I = $1 ORDER BY id', col)
        USING val;                      -- value passed as a parameter
END;
$$ LANGUAGE plpgsql;

SELECT * FROM find_employees('department', 'Sales');
--  id | name
-- ----+------
--   1 | Asha
--   3 | Neha

SELECT * FROM find_employees('city', 'Pune');
--  id | name
-- ----+-------
--   1 | Asha
--   4 | Karan
```

#### Example 3: why `%s` (plain concatenation) is dangerous
A "name" typed by an attacker can change the meaning of the query. This is **SQL injection**.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(30));
INSERT INTO employees VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha');

DO $$
DECLARE
    user_input TEXT := $q$x' OR '1'='1$q$;     -- evil input
    n INT;
BEGIN
    -- UNSAFE: value pasted in as plain text
    EXECUTE format('SELECT count(*) FROM employees WHERE name = ''%s''', user_input) INTO n;
    RAISE NOTICE 'unsafe %%s matched % rows', n;

    -- SAFE: %L quotes and escapes the value
    EXECUTE format('SELECT count(*) FROM employees WHERE name = %L', user_input) INTO n;
    RAISE NOTICE 'safe %%L matched % rows', n;

    -- SAFE: parameter with USING
    EXECUTE 'SELECT count(*) FROM employees WHERE name = $1' INTO n USING user_input;
    RAISE NOTICE 'safe USING matched % rows', n;
END $$;
-- NOTICE:  unsafe %s matched 3 rows
-- NOTICE:  safe %L matched 0 rows
-- NOTICE:  safe USING matched 0 rows
```
The unsafe query became `... WHERE name = 'x' OR '1'='1'`, which is true for **every** row.

### Best practices
- **Use parameters** for values (`sp_executesql` parameters / `EXECUTE ... USING`).
- **Use dynamic SQL only when needed** – static SQL is faster and easier to read and maintain.
- **Validate and clean all user input**; quote names with `QUOTENAME` / `%I`.

### Advantages
- **Flexible** – one piece of code handles many situations.
- **Driven by user input** – filters and sorting chosen by the user.
- **Works with a changing schema** – tables/columns that are created or renamed at run time.

### Limitations
- **Performance** – building and planning the query every time can be slower than static SQL.
- **Security** – careless string building opens the door to **SQL injection**.
- **Debugging** – the final query text only exists at run time, so errors are harder to trace (tip: print it first, as in Example 1).

### In short
Dynamic SQL = build the query as text, then run it. Quote names with `%I`/`QUOTENAME`, pass values as parameters, never paste raw user input.

## ===== Mini project: Employee Data Analysis =====
My own small HR database: departments and employees. It uses every statement from this section (multi-row INSERT, SELECT, UPDATE, DELETE, duplicate removal, dynamic SQL). Everything is one block so the data is shared.

```
department (1) ----< employee
dept_id PK            emp_id PK
dept_name UNIQUE      dept_id FK
                      full_name, salary, join_date, email
```

```sql
DROP TABLE IF EXISTS employee, department CASCADE;
CREATE TABLE department (
    dept_id   INT PRIMARY KEY,
    dept_name VARCHAR(30) UNIQUE NOT NULL
);
CREATE TABLE employee (
    emp_id    INT PRIMARY KEY,
    full_name VARCHAR(40) NOT NULL,
    email     VARCHAR(60),
    dept_id   INT REFERENCES department (dept_id),
    salary    NUMERIC(10,2) CHECK (salary > 0),
    join_date DATE
);

-- Q1. Insert departments and many employees in single statements
INSERT INTO department VALUES (10, 'Engineering'), (20, 'Sales'), (30, 'HR'), (40, 'Finance');
INSERT INTO employee VALUES
    (1, 'Asha Rao',     'asha@co.in',   10, 95000, '2021-03-01'),
    (2, 'Ravi Kumar',   'ravi@co.in',   10, 72000, '2023-07-15'),
    (3, 'Neha Gupta',   'neha@co.in',   20, 58000, '2022-01-10'),
    (4, 'Karan Mehta',  'karan@co.in',  20, 61000, '2020-11-20'),
    (5, 'Meera Iyer',   'meera@co.in',  30, 45000, '2024-02-05'),
    (6, 'Vikram Singh', 'vikram@co.in', 10, 88000, '2019-06-30'),
    (7, 'Pooja Shah',   'pooja@co.in',  20, 52000, '2025-04-01'),
    (8, 'Neha Gupta',   'neha@co.in',   20, 58000, '2022-01-10');   -- duplicate person (import mistake)

-- Q2. All employees in Engineering, selected columns only
SELECT emp_id, full_name, salary
FROM employee WHERE dept_id = 10 ORDER BY emp_id;
--  emp_id |  full_name   |  salary
-- --------+--------------+----------
--       1 | Asha Rao     | 95000.00
--       2 | Ravi Kumar   | 72000.00
--       6 | Vikram Singh | 88000.00

-- Q3. Employees earning more than 60000, highest first
SELECT full_name, salary FROM employee
WHERE salary > 60000 ORDER BY salary DESC;
--   full_name   |  salary
-- --------------+----------
--  Asha Rao     | 95000.00
--  Vikram Singh | 88000.00
--  Ravi Kumar   | 72000.00
--  Karan Mehta  | 61000.00

-- Q4. Find, then delete duplicate employees (same name + email), keep the lowest id
SELECT full_name, email, COUNT(*) FROM employee
GROUP BY full_name, email HAVING COUNT(*) > 1;
--  full_name  |   email    | count
-- ------------+------------+-------
--  Neha Gupta | neha@co.in |     2

DELETE FROM employee
WHERE emp_id NOT IN (SELECT MIN(emp_id) FROM employee GROUP BY full_name, email);
SELECT count(*) FROM employee;
-- result: 7

-- Q5. Give everyone in Sales a 10% raise
UPDATE employee SET salary = salary * 1.10 WHERE dept_id = 20;
SELECT full_name, salary FROM employee WHERE dept_id = 20 ORDER BY emp_id;
--   full_name  |  salary
-- -------------+----------
--  Neha Gupta  | 63800.00
--  Karan Mehta | 67100.00
--  Pooja Shah  | 57200.00

-- Q6. Remove an employee who left
DELETE FROM employee WHERE emp_id = 5;

-- Q7. Head count, total and average salary per department (empty departments too)
SELECT d.dept_name,
       COUNT(e.emp_id)              AS head_count,
       COALESCE(SUM(e.salary), 0)   AS total_salary,
       ROUND(AVG(e.salary), 2)      AS avg_salary
FROM department d LEFT JOIN employee e ON e.dept_id = d.dept_id
GROUP BY d.dept_name
ORDER BY total_salary DESC, d.dept_name;
--   dept_name  | head_count | total_salary | avg_salary
-- -------------+------------+--------------+------------
--  Engineering |          3 |    255000.00 |   85000.00
--  Sales       |          3 |    188100.00 |   62700.00
--  Finance     |          0 |            0 |
--  HR          |          0 |            0 |

-- Q8. Highest-paid person in each department
SELECT DISTINCT ON (d.dept_name) d.dept_name, e.full_name, e.salary
FROM employee e JOIN department d USING (dept_id)
ORDER BY d.dept_name, e.salary DESC;
--   dept_name  |  full_name  |  salary
-- -------------+-------------+----------
--  Engineering | Asha Rao    | 95000.00
--  Sales       | Karan Mehta | 67100.00

-- Q9. Employees who joined before 2022, with years of service at the end of 2026
SELECT full_name, join_date,
       EXTRACT(YEAR FROM age(DATE '2026-12-31', join_date))::INT AS years
FROM employee WHERE join_date < DATE '2022-01-01'
ORDER BY join_date;
--   full_name   | join_date  | years
-- --------------+------------+-------
--  Vikram Singh | 2019-06-30 |     7
--  Karan Mehta  | 2020-11-20 |     6
--  Asha Rao     | 2021-03-01 |     5

-- Q10. Dynamic SQL: a report on any column the user picks
DO $$
DECLARE
    pick_col TEXT := 'dept_id';
    min_sal  NUMERIC := 60000;
    r        RECORD;
BEGIN
    FOR r IN EXECUTE format(
        'SELECT %I AS grp, COUNT(*) AS n FROM employee WHERE salary >= $1 GROUP BY %I ORDER BY 1',
        pick_col, pick_col) USING min_sal
    LOOP
        RAISE NOTICE '% = %: % employees', pick_col, r.grp, r.n;
    END LOOP;
END $$;
-- NOTICE:  dept_id = 10: 3 employees
-- NOTICE:  dept_id = 20: 2 employees
```

### One line to remember
SELECT reads, INSERT adds (one or many rows, or from a SELECT), UPDATE changes (WHERE!), DELETE removes rows but keeps the table (WHERE!), duplicates are found with GROUP BY/HAVING and removed with MIN id or ROW_NUMBER, and dynamic SQL builds query text at run time – always quote names (`%I`) and parameterise values.

## Practice questions

**1.** What is the difference between `WHERE` and `HAVING`? Write a query that lists departments with an average salary above 60000.
<details><summary>Answer</summary>

`WHERE` filters individual rows **before** grouping; `HAVING` filters groups **after** `GROUP BY` and may use aggregates.
```sql
-- no-run
SELECT dept_id, AVG(salary) FROM employee
GROUP BY dept_id
HAVING AVG(salary) > 60000;
```
</details>

**2.** You run `UPDATE employee SET salary = 50000;` by mistake in psql. Can you undo it? How would you have protected yourself?
<details><summary>Answer</summary>

No – psql auto-commits each statement, so the change is permanent (only a backup helps). Protection: start with `BEGIN;`, run the UPDATE, check with SELECT, then `COMMIT;` or `ROLLBACK;`. And always write a `WHERE` (test it first with a SELECT).
</details>

**3.** A table `visit(first_name, country)` has no id and contains exact duplicate rows. Name two ways to clean it in PostgreSQL.
<details><summary>Answer</summary>

(a) `CREATE TEMP TABLE c AS SELECT DISTINCT * FROM visit; TRUNCATE visit; INSERT INTO visit SELECT * FROM c;`
(b) Use the hidden `ctid`: `DELETE FROM visit a USING visit b WHERE a.ctid > b.ctid AND a.first_name = b.first_name AND a.country = b.country;`
Then add `UNIQUE (first_name, country)`.
</details>

**4.** In `format()`, what do `%I`, `%L` and `%s` do, and which one must never be used for user-typed values?
<details><summary>Answer</summary>

`%I` quotes an identifier (table/column name), `%L` quotes a literal value, `%s` inserts text unchanged. Never use `%s` for user input – it allows SQL injection. Use `%L`, or better `EXECUTE ... USING` parameters.
</details>
