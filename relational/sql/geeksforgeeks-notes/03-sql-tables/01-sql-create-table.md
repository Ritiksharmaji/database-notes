# SQL CREATE TABLE
> Part of **SQL Tables** (GeeksforGeeks SQL tutorial, section 3). Notes are in my own words.

`CREATE TABLE` makes a **new table**: you give the table a name and list its **columns**, each with a **data type** (and optional size and rules).

It lets you:
- create new tables,
- decide the column names and their types,
- organise data in a clear row-and-column shape.

## Syntax
```sql
-- no-run
CREATE TABLE table_name (
    column_1 datatype,
    column_2 datatype,
    ...
    column_n datatype(size)
);
```
- `table_name` – name of the new table
- `column_1 ...` – names of the columns
- `datatype` – what kind of value each column holds (and its size, like `VARCHAR(50)`)

## Working example
A `customer` table with a primary key and a `CHECK` rule on age:
```sql
DROP TABLE IF EXISTS customer CASCADE;

CREATE TABLE customer (
    customer_id INT PRIMARY KEY,
    first_name  VARCHAR(50),
    last_name   VARCHAR(50),
    country     VARCHAR(50),
    age         INT CHECK (age >= 0 AND age <= 99),   -- only 0..99 allowed
    phone       VARCHAR(15)                           -- see note below
);

INSERT INTO customer VALUES
 (1, 'Asha',  'Rao',   'India',     22, '98200 11111'),
 (2, 'Ravi',  'Kumar', 'Nepal',     25, '98200 22222'),
 (3, 'Neha',  'Shah',  'Singapore', 21, '98200 33333'),
 (4, 'Karan', 'Das',   'Canada',    24, '98200 44444'),
 (5, 'Jaya',  'Iyer',  'Kenya',     23, '98200 55555');

SELECT customer_id, first_name, country, age FROM customer;
-- result:
--  customer_id | first_name |  country  | age
-- -------------+------------+-----------+-----
--            1 | Asha       | India     |  22
--            2 | Ravi       | Nepal     |  25
--            3 | Neha       | Singapore |  21
--            4 | Karan      | Canada    |  24
--            5 | Jaya       | Kenya     |  23
```

**Phone number type:** you often see `phone INT(10)` in MySQL examples. That is a bad idea (my addition): a phone "number" is really **text** – it can start with `0` or `+`, contain spaces, and a 10-digit number like 9876543210 is **bigger than the INT limit** (2,147,483,647). Postgres also has no `INT(10)` display width. Use `VARCHAR`.

What the `CHECK` rule does with a bad value:
```sql
-- no-run
INSERT INTO customer VALUES (6, 'Old', 'Man', 'India', 120, '0');
-- real output:
-- ERROR:  new row for relation "customer" violates check constraint "customer_age_check"
-- DETAIL:  Failing row contains (6, Old, Man, India, 120, 0).
```

### Inserting a lot of data
For many rows, do not run thousands of single `INSERT`s. Use a **multi-row INSERT** (as above) or **bulk load** from a file – in Postgres that is `COPY` / psql's `\copy` (my addition):
```sql
-- no-run
-- psql: load a CSV file into the table
\copy customer FROM 'customers.csv' WITH (FORMAT csv, HEADER true)
```

## Create a table from an existing table
`CREATE TABLE ... AS SELECT` (often called **CTAS**) makes a new table **from the result of a query** – both the columns and the rows.
```sql
-- no-run
CREATE TABLE new_table AS
SELECT column_1, column_2 FROM existing_table;
```
```sql
DROP TABLE IF EXISTS customer_short CASCADE;
DROP TABLE IF EXISTS customer CASCADE;
CREATE TABLE customer (customer_id INT PRIMARY KEY, first_name VARCHAR(50), country VARCHAR(50));
INSERT INTO customer VALUES (1,'Asha','India'), (2,'Ravi','Nepal'), (3,'Neha','Singapore');

CREATE TABLE customer_short AS
SELECT customer_id, first_name FROM customer;   -- only two columns copied

SELECT * FROM customer_short;
-- result:
--  customer_id | first_name
-- -------------+------------
--            1 | Asha
--            2 | Ravi
--            3 | Neha
```
Use `SELECT *` to copy **all** columns. (Keys and other rules are **not** copied – see "Cloning a table" below.)

## Tips for CREATE TABLE
1. **Add rules at creation time:** `NOT NULL`, `UNIQUE`, `DEFAULT`, `CHECK`, `PRIMARY KEY`.
2. **Use `IF NOT EXISTS`** so a script does not fail when the table is already there.
3. **Look at the structure** after creating it. MySQL: `DESC table_name;`. Postgres has no `DESC` (I got `ERROR: syntax error at or near "DESC"`) – use `\d table_name` in psql, or query `information_schema.columns`.

```sql
DROP TABLE IF EXISTS course CASCADE;

CREATE TABLE IF NOT EXISTS course (
    course_id  INT PRIMARY KEY,
    title      VARCHAR(80) NOT NULL UNIQUE,
    credits    SMALLINT    NOT NULL DEFAULT 3 CHECK (credits > 0)
);
CREATE TABLE IF NOT EXISTS course (course_id INT);   -- second time: only a NOTICE, no error

-- Postgres version of "DESC course"
SELECT column_name, data_type, is_nullable, column_default
FROM information_schema.columns
WHERE table_name = 'course'
ORDER BY ordinal_position;
-- result:
--  column_name |     data_type     | is_nullable | column_default
-- -------------+-------------------+-------------+----------------
--  course_id   | integer           | NO          |
--  title       | character varying | NO          |
--  credits     | smallint          | NO          | 3
```
```sql
-- no-run
-- MySQL
DESC course;
-- PostgreSQL (psql)
\d course
```

**In short:** `CREATE TABLE name (column type rules, ...)`; add constraints early; `CREATE TABLE ... AS SELECT` copies data but not rules.

---
[Section overview](README.md) · [Quick view](notes.md) | [SQL DROP TABLE](02-sql-drop-table.md) →
