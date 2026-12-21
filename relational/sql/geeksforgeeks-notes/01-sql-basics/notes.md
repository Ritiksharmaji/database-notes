# SQL Basics
> Source topics: GeeksforGeeks SQL tutorial, section 1. Notes are in my own words.

All runnable examples here are written for **PostgreSQL 17**. When a topic shows a MySQL / SQL Server / Oracle-only form, it is in a `-- no-run` block with the dialect named, and the Postgres version follows.

## ===== What is SQL =====
**SQL (Structured Query Language)** is the standard language we use to talk to a **relational database**. With SQL we can:
- **store** data (create tables, insert rows),
- **read** data (select rows),
- **change** data (update rows),
- **remove** data (delete rows),
- **manage** the database (users, permissions, transactions).

The syntax reads almost like English (`SELECT name FROM students WHERE marks > 80`), so it is easy to start with, and almost every company that keeps data in tables uses it.

### Writing your first SQL query

#### Setting up the environment
There are two kinds of database software:

| Kind | Example | Needs a separate server process? |
|---|---|---|
| **Server-based** | MySQL, PostgreSQL, SQL Server | Yes – you install and start a server, then connect to it |
| **Embedded / file-based** | SQLite | No – the database is just a file used by your program |

Steps for a server-based database:
1. **Install** the database software (for these notes: PostgreSQL 17).
2. **Start** the server (on Mac with Homebrew: `brew services start postgresql@17` – my addition).
3. **Connect** with a client such as `psql` (my addition).

#### "Hello World" in SQL
The idea: make a database, pick it, make a table, put one row in, read it back.

The database part (MySQL style, as usually taught):
```sql
-- no-run
-- MySQL: create a database and switch into it
CREATE DATABASE hello_db;
USE hello_db;
```

In PostgreSQL there is no `USE`. You create the database and then **connect** to it (my addition):
```sql
-- no-run
-- PostgreSQL (in psql)
CREATE DATABASE hello_db;
\c hello_db
```

The table part works the same everywhere:
```sql
DROP TABLE IF EXISTS welcome_note CASCADE;

CREATE TABLE welcome_note (
    note_id INT PRIMARY KEY,         -- each row gets a unique number
    message VARCHAR(255)             -- text up to 255 characters
);

INSERT INTO welcome_note (note_id, message)
VALUES (1, 'Hello from Asha!');      -- text values go in single quotes

SELECT message FROM welcome_note;
-- result:
--      message
-- ------------------
--  Hello from Asha!
```
Try it: change `'Hello from Asha!'` to your own name and run the `SELECT` again.

### How SQL works (what happens to a query)
When you send a query, the database does these steps:

```
 You type a query
        │
        ▼
 1. Input        – the query text reaches the database server
        │
        ▼
 2. Parsing      – check the grammar (is this valid SQL? do the tables exist?)
        │
        ▼
 3. Optimization – choose the cheapest way to run it (use an index? which join order?)
        │
        ▼
 4. Execution    – actually read / write the data
        │
        ▼
 5. Output       – send back rows, or a message like "INSERT 0 1"
```

You can see step 3 (the chosen plan) in Postgres with `EXPLAIN` (my addition):
```sql
DROP TABLE IF EXISTS plan_demo CASCADE;
CREATE TABLE plan_demo (id INT PRIMARY KEY, name TEXT);
EXPLAIN (COSTS OFF) SELECT name FROM plan_demo WHERE id = 7;
-- result:
--                    QUERY PLAN
-- ------------------------------------------------
--  Index Scan using plan_demo_pkey on plan_demo
--    Index Cond: (id = 7)
```

### Components of a SQL system
| Component | What it is | Small example |
|---|---|---|
| **Database** | An organised collection of data, kept in tables | `college_db` |
| **Table** | Rows and columns; also holds **rules** (constraints) that keep data correct | `students(student_id, name, marks)` |
| **Index** | A lookup structure so the database can find rows **without reading the whole table** | index on `students(name)` |
| **View** | A **virtual table**: a saved `SELECT` that you query like a table | `top_students` view |
| **Stored procedure** | Saved SQL code you can call again; good for speed and security | `CALL add_student(...)` |
| **Transaction** | A group of statements that **all succeed or all fail** together | money transfer |
| **Security & permissions** | Who may read, change or manage which data | `GRANT SELECT ON students TO ravi` |

### Rules for writing SQL
1. **End each statement with a semicolon `;`.** It tells the database where one statement stops.
2. **Keywords are not case-sensitive.** `SELECT`, `select` and `Select` are the same. (Writing keywords in CAPITALS is a common habit for readability.)
3. **Whitespace is free.** You can split a query over many lines and indent it.
4. **Do not use reserved words as names.** A table called `order` or `select` causes trouble. If you really must, quote it (`"order"` in Postgres, `` `order` `` in MySQL) – but better to choose another name.
5. **Comments:** `-- one line` and `/* many lines */`.
6. **Constraints** like `NOT NULL`, `UNIQUE`, `PRIMARY KEY`, `CHECK` keep the data correct.
7. **Text values use single quotes:** `'Neha'`. (In Postgres, double quotes mean an identifier – a table/column name – not text. My addition.)
8. **Naming rules (general guideline):**
   - start with a letter,
   - use only letters, digits and underscore `_`,
   - keep it short (older systems allowed only 30 characters; **Postgres allows 63** – my addition).

These rules can differ a little between database systems.

```sql
DROP TABLE IF EXISTS course CASCADE;
-- same statement, written in two styles
CREATE TABLE course (course_id INT PRIMARY KEY, title TEXT NOT NULL);
insert into COURSE values (1, 'Databases');      -- keywords and names in any case
SELECT
    course_id,
    title                                        -- spread over lines
FROM course;
-- result:
--  course_id |   title
-- -----------+-----------
--          1 | Databases
```

### Benefits of SQL
- **Efficient:** with indexes, lookups in huge tables are fast.
- **Standardized:** there is an ANSI/ISO standard, so the core language is the same in most databases.
- **Scalable:** works for a 10-row table and for a table with millions of rows.
- **Flexible:** vendors add extensions – **PL/SQL** (Oracle), **T-SQL** (SQL Server), **PL/pgSQL** (Postgres, my addition) – and stored procedures.

### Limitations of SQL
- **Complexity:** tuning queries on very large databases can be hard.
- **Scaling out:** classic SQL databases are not ideal for data spread over many machines (highly distributed systems).
- **Dialect differences:** every vendor has its own extra features and small syntax changes (you will see many in these notes).
- **Real-time work:** SQL databases are built mainly for transactional data, not continuous real-time streams.

**In short:** SQL is the common language for relational databases; a query goes input → parse → optimize → execute → output.

## ===== SQL Data Types =====
Every column has a **data type**. It decides **what values are allowed**, **how much space** each value takes, and **which operations** make sense (you can add numbers, not names).

The ranges on the original page are the **SQL Server** sizes. I list those, then the Postgres types (my addition).

### 1. Numeric data types

#### Exact numeric
Use these when the value must be **exact**: money, counts, quantities.

| Type | Meaning | Range (SQL Server) |
|---|---|---|
| `BIGINT` | very large whole numbers (8 bytes) | about −9.22 × 10¹⁸ to 9.22 × 10¹⁸ |
| `INT` | normal whole numbers (4 bytes) | −2,147,483,648 to 2,147,483,647 |
| `SMALLINT` | small whole numbers (2 bytes) | −32,768 to 32,767 |
| `TINYINT` | tiny whole numbers (1 byte) | 0 to 255 |
| `DECIMAL(p,s)` | exact fixed-point number: `p` total digits, `s` after the point | −10³⁸+1 to 10³⁸−1 |
| `NUMERIC(p,s)` | same as `DECIMAL` | −10³⁸+1 to 10³⁸−1 |

**PostgreSQL note (my addition):** there is **no `TINYINT`** – use `SMALLINT`. `NUMERIC`/`DECIMAL` can hold up to 131072 digits before the point.

```sql
DROP TABLE IF EXISTS book_sales CASCADE;

CREATE TABLE book_sales (
    sale_id     INT PRIMARY KEY,
    copies      SMALLINT,            -- a small count
    unit_price  DECIMAL(10,2),       -- exact money: 8 digits + 2 after the point
    total       DECIMAL(10,2)
);

INSERT INTO book_sales VALUES (1, 3, 249.50, 3 * 249.50);
SELECT * FROM book_sales;
-- result:
--  sale_id | copies | unit_price | total
-- ---------+--------+------------+--------
--        1 |      3 |     249.50 | 748.50
```

#### Approximate numeric
Use these for scientific values, or numbers with a huge range, where **tiny rounding errors are OK**.

| Type | Meaning | Range (SQL Server) |
|---|---|---|
| `FLOAT` | approximate number, double precision | about −1.79E+308 to 1.79E+308 |
| `REAL` | like FLOAT but **less precise** (single precision) | about −3.40E+38 to 3.40E+38 |

In Postgres: `REAL` = 4 bytes (~6 digits), `DOUBLE PRECISION` (or `FLOAT`) = 8 bytes (~15 digits) (my addition).

```sql
DROP TABLE IF EXISTS weather_reading CASCADE;

CREATE TABLE weather_reading (
    reading_id   INT PRIMARY KEY,
    temperature  FLOAT,      -- double precision
    humidity     REAL        -- single precision
);

INSERT INTO weather_reading VALUES (1, 31.456789012345, 64.123456789);
SELECT temperature, humidity FROM weather_reading;
-- result:
--    temperature   | humidity
-- -----------------+----------
--  31.456789012345 | 64.12346
```
See how `REAL` kept fewer digits.

Why not store money in `FLOAT`? (my addition)
```sql
SELECT 0.1::float + 0.2::float AS float_sum,
       0.1::numeric + 0.2::numeric AS numeric_sum;
-- result:
--       float_sum      | numeric_sum
-- ---------------------+-------------
--  0.30000000000000004 |         0.3
```

### 2. Character and string data types
Used for text. Choose **fixed length** or **variable length**.

| Type | Meaning | Max size (SQL Server) |
|---|---|---|
| `CHAR(n)` | **fixed** length; shorter values are padded with spaces | 8000 characters |
| `VARCHAR(n)` | **variable** length up to `n` | 8000 characters |
| `VARCHAR(MAX)` | variable length, very large (added in SQL Server 2005) | 2³¹ − 1 characters |
| `TEXT` | variable length, very large (older type) | 2,147,483,647 characters |

#### Unicode character types
Unicode types can store **any language** (Hindi, Japanese, emojis...).

| Type | Meaning | Max size (SQL Server) |
|---|---|---|
| `NCHAR(n)` | fixed-length Unicode | 4000 characters |
| `NVARCHAR(n)` | variable-length Unicode | 4000 characters |
| `NVARCHAR(MAX)` | variable-length Unicode, very large (SQL Server 2005+) | 2³¹ − 1 characters |

SQL Server style table with these types:
```sql
-- no-run
-- SQL Server
CREATE TABLE staff_profile (
    staff_id   INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name  CHAR(30),
    about_me   NVARCHAR(MAX)
);
CREATE TABLE global_member (
    member_id  INT PRIMARY KEY,
    full_name  NVARCHAR(100),
    country    NCHAR(50)
);
```

**PostgreSQL (my addition):** the database encoding is usually **UTF-8**, so `CHAR`, `VARCHAR` and `TEXT` already hold any language. There is **no `NVARCHAR`**. `TEXT` has no length limit (up to about 1 GB per value) and is as fast as `VARCHAR`.

```sql
DROP TABLE IF EXISTS staff_profile CASCADE;

CREATE TABLE staff_profile (
    staff_id   INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name  CHAR(10),          -- fixed length: padded with spaces
    about_me   TEXT               -- any length, any language
);

INSERT INTO staff_profile VALUES (1, 'Karan', 'Mehta', 'नमस्ते! I teach SQL.');

SELECT first_name,
       octet_length(last_name) AS stored_bytes_char,   -- padded to 10
       length(about_me)        AS about_chars,
       about_me
FROM staff_profile;
-- result:
--  first_name | stored_bytes_char | about_chars |       about_me
-- ------------+-------------------+-------------+----------------------
--  Karan      |                10 |          20 | नमस्ते! I teach SQL.
```

### 3. Date and time data types
| Type | Stores | Size (SQL Server) |
|---|---|---|
| `DATE` | year, month, day | 3 bytes |
| `TIME` | hour, minute, second | 3 bytes |
| `DATETIME` | date + time together | 8 bytes |

**PostgreSQL (my addition):** `DATE` (4 bytes), `TIME` (8 bytes), `TIMESTAMP` (date + time, 8 bytes; this is Postgres's `DATETIME`), `TIMESTAMPTZ` (timestamp with time zone – best choice for real events), and `INTERVAL` (a length of time).

```sql
DROP TABLE IF EXISTS parcel_order CASCADE;

CREATE TABLE parcel_order (
    order_id    INT PRIMARY KEY,
    order_date  DATE,
    order_time  TIME,
    shipped_at  TIMESTAMP          -- Postgres version of DATETIME
);

INSERT INTO parcel_order VALUES (1, '2026-03-14', '10:30:00', '2026-03-15 17:45:00');

SELECT order_date, order_time, shipped_at,
       shipped_at - (order_date + order_time) AS time_to_ship
FROM parcel_order;
-- result:
--  order_date | order_time |     shipped_at      |  time_to_ship
-- ------------+------------+---------------------+----------------
--  2026-03-14 | 10:30:00   | 2026-03-15 17:45:00 | 1 day 07:15:00
```

### 4. Binary data types
For raw bytes: images, PDFs, other files.

| Type | Meaning | Max size (SQL Server) |
|---|---|---|
| `BINARY(n)` | fixed-length bytes | 8000 bytes |
| `VARBINARY(n)` | variable-length bytes | 8000 bytes (`VARBINARY(MAX)` much more) |
| `IMAGE` | old type for big binary data | 2,147,483,647 bytes |

```sql
-- no-run
-- SQL Server
CREATE TABLE product_photo (
    photo_id   INT PRIMARY KEY,
    photo_name VARCHAR(100),
    photo_data VARBINARY(MAX)
);
```

**PostgreSQL (my addition):** use `BYTEA`. (In real apps, big files usually go to file storage like S3 and the table keeps only the path.)
```sql
DROP TABLE IF EXISTS product_photo CASCADE;

CREATE TABLE product_photo (
    photo_id   INT PRIMARY KEY,
    photo_name VARCHAR(100),
    photo_data BYTEA
);

INSERT INTO product_photo VALUES (1, 'tiny.bin', '\x89504E47');  -- 4 bytes in hex
SELECT photo_name, photo_data, octet_length(photo_data) AS bytes FROM product_photo;
-- result:
--  photo_name | photo_data | bytes
-- ------------+------------+-------
--  tiny.bin   | \x89504e47 |     4
```

### 5. Boolean data type
Stores **TRUE / FALSE** (and NULL for "unknown").
- Some systems have no real boolean. **SQLite** stores it as an integer: `1` = true, `0` = false. (MySQL's `BOOLEAN` is also really `TINYINT(1)`; SQL Server uses `BIT` – my addition.)

```sql
-- no-run
-- SQLite style: booleans as integers
CREATE TABLE account_flag (
    account_id  INT PRIMARY KEY,
    is_active   INTEGER,   -- 1 or 0
    is_verified INTEGER    -- 1 or 0
);
```

**PostgreSQL** has a real `BOOLEAN` type:
```sql
DROP TABLE IF EXISTS account_flag CASCADE;

CREATE TABLE account_flag (
    account_id  INT PRIMARY KEY,
    is_active   BOOLEAN,
    is_verified BOOLEAN
);

INSERT INTO account_flag VALUES (1, TRUE, FALSE), (2, 'yes', 'no'), (3, true, NULL);

SELECT * FROM account_flag WHERE is_active;    -- no need to write "= TRUE"
-- result:
--  account_id | is_active | is_verified
-- ------------+-----------+-------------
--           1 | t         | f
--           2 | t         | f
--           3 | t         |
```

### 6. Special data types
- **XML:** keeps XML documents and lets you query inside them.
- **Spatial (GEOMETRY):** keeps shapes on a flat map – points, lines, polygons. In Postgres, full `GEOMETRY` comes from the **PostGIS** extension; the core has simple types like `POINT` and `POLYGON` (my addition).
- Other Postgres special types (my addition): `JSON`/`JSONB`, `UUID`, arrays (`INT[]`).

```sql
DROP TABLE IF EXISTS app_setting CASCADE;
DROP TABLE IF EXISTS shop_location CASCADE;

CREATE TABLE app_setting (
    setting_id  INT PRIMARY KEY,
    config      XML
);
INSERT INTO app_setting VALUES (1, '<config><theme>dark</theme></config>');
SELECT (xpath('/config/theme/text()', config))[1] AS theme FROM app_setting;
-- result:
--  theme
-- -------
--  dark

-- core Postgres geometric type (PostGIS GEOMETRY would need CREATE EXTENSION postgis)
CREATE TABLE shop_location (
    shop_id  INT PRIMARY KEY,
    spot     POINT
);
INSERT INTO shop_location VALUES (1, point(3, 4));
SELECT spot, spot <-> point(0, 0) AS distance_from_origin FROM shop_location;
-- result:
--  spot  | distance_from_origin
-- -------+----------------------
--  (3,4) |                    5
```

### Same idea in MySQL / SQL Server / PostgreSQL (my addition)
| Need | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| tiny integer | `TINYINT` | `TINYINT` | `SMALLINT` |
| exact money | `DECIMAL(10,2)` | `DECIMAL(10,2)` / `MONEY` | `NUMERIC(10,2)` |
| Unicode text | `VARCHAR` (utf8mb4) | `NVARCHAR` | `VARCHAR` / `TEXT` |
| date + time | `DATETIME` | `DATETIME2` | `TIMESTAMP` |
| binary | `BLOB` / `VARBINARY` | `VARBINARY(MAX)` | `BYTEA` |
| boolean | `BOOLEAN` (= `TINYINT(1)`) | `BIT` | `BOOLEAN` |

**In short:** pick the smallest type that fits; exact numbers for money, `TEXT`/`VARCHAR` for words, `TIMESTAMPTZ` for real moments in time.

## ===== SQL Operators =====
An **operator** is a symbol or keyword that does something with values in a query. Operators let you:
- **calculate** (`+`, `*`),
- **compare** (`>`, `=`),
- **combine conditions** (`AND`, `OR`),
- filter, compute and update data, and help the database run correct and efficient queries.

### Arithmetic operators
| Operator | Meaning |
|---|---|
| `+` | add |
| `-` | subtract |
| `*` | multiply |
| `/` | divide |
| `%` | modulus (remainder) |

```sql
SELECT 15 + 4  AS add_result,
       15 - 4  AS sub_result,
       15 * 4  AS mul_result,
       15 / 4  AS div_result,       -- int / int = whole number in Postgres
       15 % 4  AS mod_result,
       15.0 / 4 AS exact_div;       -- my addition: use a decimal to keep the fraction
-- result:
--  add_result | sub_result | mul_result | div_result | mod_result |     exact_div
-- ------------+------------+------------+------------+------------+--------------------
--          19 |         11 |         60 |          3 |          3 | 3.7500000000000000
```
Typical uses: salaries, prices, quantities, discounts, totals.

### Comparison operators
| Operator | Meaning |
|---|---|
| `=` | equal |
| `!=` or `<>` | not equal (both work) |
| `>` | greater than |
| `<` | less than |
| `>=` | greater than or equal |
| `<=` | less than or equal |

They are mostly used in `WHERE` to keep only the rows you want.

All the examples below use this table (each block creates it again so it runs alone):
```
 staff
 +---------+-------+--------+------------+-------------+
 | staff_id| name  | salary | manager_id | permissions |
 +---------+-------+--------+------------+-------------+
 |    1    | Asha  | 82000  |    NULL    |      7      |
 |    2    | Ravi  | 45000  |     1      |      1      |
 |    3    | Neha  | 61000  |     1      |      3      |
 |    4    | Karan | 38000  |     2      |      0      |
 |    5    | Jaya  | 61000  |     2      |      2      |
 +---------+-------+--------+------------+-------------+
```

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

SELECT name, salary FROM staff WHERE salary > 60000;
-- result:
--  name | salary
-- ------+--------
--  Asha |  82000
--  Neha |  61000
--  Jaya |  61000

SELECT name FROM staff WHERE salary <> 61000;
-- result:
--  name
-- -------
--  Asha
--  Ravi
--  Karan
```

### Logical operators
| Operator | TRUE when... |
|---|---|
| `AND` | **all** conditions are true |
| `OR` | **at least one** condition is true |
| `NOT` | flips the result (true ↔ false) |

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

-- AND: both must hold
SELECT name FROM staff WHERE salary > 40000 AND salary < 70000;
-- result: Ravi, Neha, Jaya

-- OR: either one is enough
SELECT name FROM staff WHERE salary = 38000 OR salary = 82000;
-- result: Asha, Karan

-- NOT: reverse a condition (my addition – the page gives no example)
SELECT name FROM staff WHERE NOT (salary > 50000);
-- result: Ravi, Karan
```

### Special operators

#### BETWEEN
Checks if a value is inside a range. **Both ends are included.**
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

SELECT name, salary FROM staff WHERE salary BETWEEN 45000 AND 61000;
-- result (45000 and 61000 are included):
--  name | salary
-- ------+--------
--  Ravi |  45000
--  Neha |  61000
--  Jaya |  61000
```

#### IN
Checks if a value matches **any value in a list**. Shorter than many `OR`s.
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

SELECT name, salary FROM staff WHERE salary IN (38000, 82000);
-- result:
--  name  | salary
-- -------+--------
--  Asha  |  82000
--  Karan |  38000
```

#### LIKE
Searches text with a **pattern**. `%` means "zero or more characters". (More in the Wildcards topic below.)
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

SELECT name FROM staff WHERE name LIKE 'K%';
-- result: Karan
```

#### EXISTS
TRUE if a **subquery returns at least one row**.

Careful: if the subquery does not use the outer row, it gives the same answer for every row – so you get **all rows or no rows**.
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

-- not linked to the outer row: "does anybody earn > 80000?" yes -> every row comes back
SELECT count(*) AS rows_returned
FROM staff s
WHERE EXISTS (SELECT 1 FROM staff WHERE salary > 80000);
-- result: 5

-- linked (correlated) version, my addition: "who is a manager of someone?"
SELECT m.name
FROM staff m
WHERE EXISTS (SELECT 1 FROM staff e WHERE e.manager_id = m.staff_id);
-- result: Asha, Ravi
```

#### IS NULL / IS NOT NULL
`NULL` means "no value / unknown". You **cannot** test it with `= NULL` (that is never true); use `IS NULL`.
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

SELECT name FROM staff WHERE manager_id IS NULL;      -- nobody above them
-- result: Asha

SELECT count(*) FROM staff WHERE manager_id IS NOT NULL;
-- result: 4

SELECT count(*) FROM staff WHERE manager_id = NULL;   -- my addition: the classic mistake
-- result: 0
```

### Bitwise operators
These work on the **binary bits** of whole numbers. A common use is packing several yes/no **flags** (permissions, status) into one integer.

| Operator (standard / MySQL / SQL Server) | Postgres | Meaning |
|---|---|---|
| `&` | `&` | bitwise AND |
| `\|` | `\|` | bitwise OR |
| `^` | **`#`** | bitwise XOR (in Postgres `^` means **power**!) |
| `~` | `~` | bitwise NOT |
| `<<` | `<<` | shift left |
| `>>` | `>>` | shift right |

Support and symbols differ between systems – check yours.

Work it out by hand with 12 and 10:
```
12 = 1100
10 = 1010
------------
AND  1000 = 8
OR   1110 = 14
XOR  0110 = 6
NOT 12    = -13      (all bits flipped, two's complement)
12 << 2   = 110000 = 48
12 >> 2   = 11     = 3
```

```sql
SELECT 12 & 10  AS bit_and,
       12 | 10  AS bit_or,
       12 # 10  AS bit_xor,      -- Postgres XOR
       ~12      AS bit_not,
       12 << 2  AS shift_left,
       12 >> 2  AS shift_right,
       2 ^ 3    AS power_not_xor; -- my addition: ^ is "to the power of" in Postgres
-- result:
--  bit_and | bit_or | bit_xor | bit_not | shift_left | shift_right | power_not_xor
-- ---------+--------+---------+---------+------------+-------------+---------------
--        8 |     14 |       6 |     -13 |         48 |           3 |             8
```

Checking a permission flag – is bit 1 ("can read") switched on?
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

SELECT name, permissions FROM staff WHERE permissions & 1 = 1;
-- result:
--  name | permissions
-- ------+-------------
--  Asha |           7
--  Ravi |           1
--  Neha |           3
```

### Compound operators
A **compound operator** joins an arithmetic or bitwise operator with assignment: `x += 5` means `x = x + 5`.

| Arithmetic | Bitwise |
|---|---|
| `+=`, `-=`, `*=`, `/=`, `%=` | `&=`, `\|=`, `^=` |

These work in **SQL Server (T-SQL)**, not in standard SQL:
```sql
-- no-run
-- SQL Server only: give everybody a raise of 5000
UPDATE staff SET salary += 5000;
```

In PostgreSQL (and MySQL) write the long form:
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

UPDATE staff SET salary = salary + 5000;
SELECT name, salary FROM staff ORDER BY staff_id;
-- result:
--  name  | salary
-- -------+--------
--  Asha  |  87000
--  Ravi  |  50000
--  Neha  |  66000
--  Karan |  43000
--  Jaya  |  66000
```

**In short:** arithmetic calculates, comparison + logical operators filter, special operators (`BETWEEN`, `IN`, `LIKE`, `EXISTS`, `IS NULL`) cover common checks, bitwise works on bits, and compound operators are a T-SQL shortcut.

## ===== SQL Commands: DDL, DQL, DML, DCL, TCL =====
SQL statements are grouped into **five families** by what they do:

```
                         SQL commands
   ┌──────────┬───────────┼────────────┬────────────┐
  DDL        DQL         DML          DCL          TCL
 structure  reading    changing     access      transactions
 CREATE     SELECT     INSERT       GRANT       BEGIN
 ALTER                 UPDATE       REVOKE      COMMIT
 DROP                  DELETE                   ROLLBACK
 TRUNCATE                                       SAVEPOINT
 COMMENT
 RENAME
```

### 1. DDL – Data Definition Language
DDL **defines or changes the structure** (tables, indexes, schemas), not the rows.

| Command | What it does | Shape |
|---|---|---|
| `CREATE` | make a new object (table, index, view, function, procedure, trigger) | `CREATE TABLE t (col type, ...);` |
| `DROP` | delete an object completely | `DROP TABLE t;` |
| `ALTER` | change an object's structure | `ALTER TABLE t ADD COLUMN c type;` |
| `TRUNCATE` | remove **all rows** quickly and free their space; the table stays | `TRUNCATE TABLE t;` |
| `COMMENT` | attach a description to an object in the data dictionary | `COMMENT ON TABLE t IS '...';` |
| `RENAME` | give an object a new name | MySQL: `RENAME TABLE a TO b;` / Postgres: `ALTER TABLE a RENAME TO b;` |

```sql
DROP TABLE IF EXISTS team_member CASCADE;
DROP TABLE IF EXISTS member CASCADE;

CREATE TABLE member (                              -- CREATE
    member_id  INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name  VARCHAR(50),
    joined_on  DATE
);
ALTER TABLE member ADD COLUMN team VARCHAR(30);    -- ALTER
COMMENT ON TABLE member IS 'People in the company';-- COMMENT
ALTER TABLE member RENAME TO team_member;          -- RENAME (Postgres form)

SELECT obj_description('team_member'::regclass) AS table_comment;
-- result:
--      table_comment
-- -----------------------
--  People in the company
```

### 2. DQL – Data Query Language
DQL **reads** data. The answer comes back as a **result set** (a temporary table).
- There is really **one** DQL command: **`SELECT`**. The other words are **clauses** of `SELECT`:

| Clause | Job |
|---|---|
| `SELECT` | which columns / values to return |
| `FROM` | which table(s) |
| `WHERE` | filter rows **before** grouping |
| `GROUP BY` | put rows with the same value into groups |
| `HAVING` | filter **groups** (after grouping) |
| `DISTINCT` | remove duplicate rows |
| `ORDER BY` | sort, `ASC` or `DESC` |
| `LIMIT` | return only the first N rows (MySQL, PostgreSQL; SQL Server uses `TOP`) |

```sql
DROP TABLE IF EXISTS team_member CASCADE;
CREATE TABLE team_member (member_id INT PRIMARY KEY, first_name VARCHAR(50),
                          last_name VARCHAR(50), joined_on DATE, team VARCHAR(30));
INSERT INTO team_member VALUES
 (1,'Asha','Rao','2023-01-10','Sales'),
 (2,'Ravi','Kumar','2024-06-01','Sales'),
 (3,'Neha','Shah','2022-09-15','HR'),
 (4,'Karan','Das','2025-02-20','Sales');

SELECT first_name, last_name, joined_on
FROM team_member
WHERE team = 'Sales'
ORDER BY joined_on DESC
LIMIT 2;
-- result:
--  first_name | last_name | joined_on
-- ------------+-----------+------------
--  Karan      | Das       | 2025-02-20
--  Ravi       | Kumar     | 2024-06-01

-- GROUP BY + HAVING + DISTINCT in one view (my addition)
SELECT team, count(*) AS people FROM team_member GROUP BY team HAVING count(*) > 1;
-- result: Sales | 3
SELECT DISTINCT team FROM team_member ORDER BY team;
-- result: HR, Sales
```

### 3. DML – Data Manipulation Language
DML **changes the rows** inside tables.

| Command | Job | Shape |
|---|---|---|
| `INSERT` | add new rows | `INSERT INTO t (cols) VALUES (...);` |
| `UPDATE` | change existing rows | `UPDATE t SET col = val WHERE ...;` |
| `DELETE` | remove rows | `DELETE FROM t WHERE ...;` |

```sql
DROP TABLE IF EXISTS team_member CASCADE;
CREATE TABLE team_member (member_id INT PRIMARY KEY, first_name VARCHAR(50),
                          last_name VARCHAR(50), joined_on DATE, team VARCHAR(30));

INSERT INTO team_member (member_id, first_name, last_name, joined_on, team)
VALUES (1, 'Neha', 'Shah', '2022-09-15', 'HR'),
       (2, 'Ravi', 'Kumar', '2024-06-01', 'Sales');

UPDATE team_member SET team = 'Finance' WHERE member_id = 1;
DELETE FROM team_member WHERE member_id = 2;

SELECT member_id, first_name, team FROM team_member;
-- result:
--  member_id | first_name |  team
-- -----------+------------+---------
--          1 | Neha       | Finance
```
Always use a `WHERE` with `UPDATE`/`DELETE` unless you really mean **every** row.

### 4. DCL – Data Control Language
DCL controls **who may do what**.
- **`GRANT`** – give privileges (`SELECT`, `INSERT`, `UPDATE`, ...) on an object to a user/role. You can limit it to some **columns**, and add **`WITH GRANT OPTION`** so that user may pass the privilege on.
- **`REVOKE`** – take privileges back. **`GRANT OPTION FOR`** removes only the "may pass on" right; **`CASCADE`** also removes privileges that user had passed on to others.

```sql
DROP TABLE IF EXISTS team_member CASCADE;
DROP ROLE IF EXISTS sqlnotes_reader;

CREATE TABLE team_member (member_id INT PRIMARY KEY, first_name TEXT, team TEXT);
CREATE ROLE sqlnotes_reader;                     -- a user/role (Postgres)

GRANT SELECT, UPDATE ON team_member TO sqlnotes_reader;

SELECT privilege_type FROM information_schema.role_table_grants
WHERE grantee = 'sqlnotes_reader' ORDER BY privilege_type;
-- result:
--  privilege_type
-- ----------------
--  SELECT
--  UPDATE

REVOKE UPDATE ON team_member FROM sqlnotes_reader;

SELECT privilege_type FROM information_schema.role_table_grants
WHERE grantee = 'sqlnotes_reader';
-- result: SELECT

-- clean up the role (roles live at cluster level, not inside one database)
DROP TABLE team_member;
DROP ROLE sqlnotes_reader;
```

Extra forms (syntax only):
```sql
-- no-run
GRANT UPDATE (team) ON team_member TO ravi;               -- only one column
GRANT SELECT ON team_member TO neha WITH GRANT OPTION;    -- neha may pass it on
REVOKE GRANT OPTION FOR SELECT ON team_member FROM neha;  -- keep SELECT, lose "pass on"
REVOKE SELECT ON team_member FROM neha CASCADE;           -- also from people neha granted
```

### 5. TCL – Transaction Control Language
A **transaction** is a group of statements treated as **one unit**: either **all** of them are saved, or **none**.

| Command | Job |
|---|---|
| `BEGIN` / `BEGIN TRANSACTION` / `START TRANSACTION` | start a transaction (some systems allow a name) |
| `COMMIT` | save all changes for good |
| `ROLLBACK` | undo all changes since `BEGIN` |
| `SAVEPOINT name` | a bookmark inside the transaction |
| `ROLLBACK TO name` | undo only back to that bookmark |

```sql
DROP TABLE IF EXISTS team_member CASCADE;
CREATE TABLE team_member (member_id INT PRIMARY KEY, first_name TEXT, team TEXT);
INSERT INTO team_member VALUES (1,'Asha','Sales'), (2,'Neha','HR');

BEGIN;
  UPDATE team_member SET team = 'Marketing' WHERE team = 'Sales';
  SAVEPOINT after_marketing;
  UPDATE team_member SET team = 'IT' WHERE team = 'HR';
  ROLLBACK TO after_marketing;      -- undo only the IT change
COMMIT;                             -- keep the Marketing change

SELECT * FROM team_member ORDER BY member_id;
-- result:
--  member_id | first_name |   team
-- -----------+------------+-----------
--          1 | Asha       | Marketing
--          2 | Neha       | HR
```

```
Timeline of the transaction above
BEGIN ──► Sales→Marketing ──► SAVEPOINT ──► HR→IT ──► ROLLBACK TO ──► COMMIT
                 kept            ▲              undone ──┘                saved
```

**One line to remember:** DDL = shape, DQL = read, DML = change rows, DCL = permissions, TCL = all-or-nothing.

## ===== SQL Comments =====
A **comment** is a note in SQL code that the database **ignores**. Use comments to:
- explain what a query does,
- add extra information for other readers,
- switch off part of a query while testing or debugging.

They make long or tricky queries much easier to read.

### 1. Single-line comments
Start with `--`. Everything after it **to the end of that line** is ignored.
```sql
DROP TABLE IF EXISTS learner CASCADE;
CREATE TABLE learner (learner_id INT, name TEXT);
INSERT INTO learner VALUES (1, 'Asha'), (2, 'Ravi');

SELECT * FROM learner;   -- list every learner
-- result: 2 rows (Asha, Ravi)
```

### 2. Multi-line comments
Start with `/*` and end with `*/`. Can cover many lines.

The usual example uses `YEAR(date)`, which is MySQL / SQL Server:
```sql
-- no-run
-- MySQL / SQL Server
SELECT * FROM shop_order WHERE YEAR(placed_on) = 2025;
```
In Postgres use `EXTRACT`:
```sql
DROP TABLE IF EXISTS shop_order CASCADE;
CREATE TABLE shop_order (order_id INT, customer TEXT, placed_on DATE);
INSERT INTO shop_order VALUES (1,'Neha','2024-12-30'), (2,'Karan','2025-01-04'), (3,'Asha','2025-07-19');

SELECT order_id, customer
FROM shop_order
WHERE EXTRACT(YEAR FROM placed_on) = 2025;
/* This query lists only the orders
   that were placed during the year 2025.
   Orders from 2024 are skipped. */
-- result:
--  order_id | customer
-- ----------+----------
--         2 | Karan
--         3 | Asha
```

### 3. In-line comments
A short note **inside** a statement, between parts of it. You can use `/* ... */` in the middle of a line, or `--` at the end of a line inside a multi-line statement.
```sql
DROP TABLE IF EXISTS shop_order CASCADE;
CREATE TABLE shop_order (order_id INT, customer TEXT, placed_on DATE);
INSERT INTO shop_order VALUES (1,'Neha','2024-12-30');

SELECT customer,          -- who ordered
       placed_on          -- when they ordered
FROM shop_order /* only one table here */ ;
-- result:
--  customer | placed_on
-- ----------+------------
--  Neha     | 2024-12-30
```

Switching code off while debugging (my addition):
```sql
DROP TABLE IF EXISTS shop_order CASCADE;
CREATE TABLE shop_order (order_id INT, customer TEXT, placed_on DATE);
INSERT INTO shop_order VALUES (1,'Neha','2024-12-30'), (2,'Karan','2025-01-04');

SELECT customer
FROM shop_order
-- WHERE customer = 'Neha'      <- filter turned off for now
ORDER BY customer;
-- result: Karan, Neha
```

**In short:** `--` for one line, `/* */` for many lines or in the middle of a line.

## ===== SQL Wildcard Characters =====
A **wildcard** is a special symbol that stands for **unknown characters** in text. You use wildcards with **`LIKE`** and **`NOT LIKE`** to search by **pattern** instead of an exact value.

General shape:
```sql
-- no-run
SELECT column_1, column_2
FROM table_name
WHERE column LIKE 'pattern';
```

### Types of wildcard characters
| Wildcard | Matches | Works in |
|---|---|---|
| `%` | **zero or more** characters | every database |
| `_` | **exactly one** character | every database |
| `[ ]` | **one** character from a set/range, e.g. `[A-C]` | SQL Server (and MS Access) only |
| `[^ ]` | **one** character **not** in the set/range | SQL Server only |

All examples use this table:
```
 client
 +----+-------------+---------+-----------+-------------+
 | id | client_name | country | last_name | phone       |
 +----+-------------+---------+-----------+-------------+
 | 1  | Asha        | India   | Bhat      | 8125550101  |
 | 2  | Ravikumar   | Ukraine | Iyer      | 9876543210  |
 | 3  | Neil        | Brazil  | Anand     | 8435551234  |
 | 4  | Daniel      | Austria | Cooper    | 8995557777  |
 | 5  | Danish      | Germany | Yadav     | 7005559999  |
 | 6  | Kamal       | France  | Zaveri    | 8205553333  |
 +----+-------------+---------+-----------+-------------+
```

### 1. The `%` wildcard
Flexible matching of a **part** of a string.
```sql
DROP TABLE IF EXISTS client CASCADE;
CREATE TABLE client (id INT, client_name TEXT, country TEXT, last_name TEXT, phone TEXT);
INSERT INTO client VALUES
 (1,'Asha','India','Bhat','8125550101'), (2,'Ravikumar','Ukraine','Iyer','9876543210'),
 (3,'Neil','Brazil','Anand','8435551234'), (4,'Daniel','Austria','Cooper','8995557777'),
 (5,'Danish','Germany','Yadav','7005559999'), (6,'Kamal','France','Zaveri','8205553333');

-- starts with 'A'
SELECT client_name FROM client WHERE client_name LIKE 'A%';
-- result: Asha

-- ends with 'l'
SELECT client_name FROM client WHERE client_name LIKE '%l' ORDER BY id;
-- result: Neil, Daniel, Kamal

-- contains 'a' anywhere (LIKE is case-sensitive in Postgres)
SELECT client_name FROM client WHERE client_name LIKE '%a%' ORDER BY id;
-- result: Asha, Ravikumar, Daniel, Danish, Kamal

-- my addition: ILIKE = case-insensitive LIKE (Postgres only)
SELECT client_name FROM client WHERE client_name ILIKE 'a%';
-- result: Asha

-- country contains 'ra', DISTINCT removes duplicate rows
SELECT DISTINCT country FROM client WHERE country LIKE '%ra%' ORDER BY country;
-- result: Brazil, France, Ukraine
```
Whether `'%A%'` also matches lowercase `a` depends on the database **collation**. MySQL is usually case-insensitive; Postgres `LIKE` is case-sensitive.

### 2. The `_` wildcard
Stands for **exactly one** character. Good when you know the length or part of the text.
```sql
DROP TABLE IF EXISTS client CASCADE;
CREATE TABLE client (id INT, client_name TEXT, country TEXT, last_name TEXT, phone TEXT);
INSERT INTO client VALUES
 (1,'Asha','India','Bhat','8125550101'), (2,'Ravikumar','Ukraine','Iyer','9876543210'),
 (3,'Neil','Brazil','Anand','8435551234'), (4,'Daniel','Austria','Cooper','8995557777'),
 (5,'Danish','Germany','Yadav','7005559999'), (6,'Kamal','France','Zaveri','8205553333');

-- 'Dan' followed by exactly 3 more characters
SELECT client_name FROM client WHERE client_name LIKE 'Dan___' ORDER BY id;
-- result: Daniel, Danish

-- country name exactly 7 characters long (7 underscores)
SELECT country FROM client WHERE country LIKE '_______' ORDER BY id;
-- result: Ukraine, Austria, Germany
```

### 3. The `[ ]` wildcard (set / range)
Matches **one** character from a set or range. This is **not** standard `LIKE`:

```sql
-- no-run
-- SQL Server: last name starts with A, B or C
SELECT * FROM client WHERE last_name LIKE '[A-C]%';
-- SQL Server: last name has no 'y' or 'z' anywhere
SELECT * FROM client WHERE last_name NOT LIKE '%[y-z]%';
-- MySQL: no [ ] in LIKE, use a regular expression
SELECT * FROM client WHERE last_name REGEXP '^[A-C]';
```

Postgres has two ways: **`SIMILAR TO`** (SQL-standard, understands `[ ]`) and the regex operator **`~`** (`~*` = case-insensitive).
```sql
DROP TABLE IF EXISTS client CASCADE;
CREATE TABLE client (id INT, client_name TEXT, country TEXT, last_name TEXT, phone TEXT);
INSERT INTO client VALUES
 (1,'Asha','India','Bhat','8125550101'), (2,'Ravikumar','Ukraine','Iyer','9876543210'),
 (3,'Neil','Brazil','Anand','8435551234'), (4,'Daniel','Austria','Cooper','8995557777'),
 (5,'Danish','Germany','Yadav','7005559999'), (6,'Kamal','France','Zaveri','8205553333');

-- last name starts with A, B or C
SELECT last_name FROM client WHERE last_name SIMILAR TO '[A-C]%' ORDER BY id;
-- result: Bhat, Anand, Cooper

SELECT last_name FROM client WHERE last_name ~ '^[A-C]' ORDER BY id;   -- same, using regex
-- result: Bhat, Anand, Cooper

-- last name does NOT contain y or z (case-insensitive, so Zaveri is out too)
SELECT last_name FROM client WHERE last_name !~* '[y-z]' ORDER BY id;
-- result: Bhat, Anand, Cooper
```

### 4. Combining `%` and `_`
Phone starts with `8`, then any two characters, then `5` in the 4th place, then anything:
```sql
DROP TABLE IF EXISTS client CASCADE;
CREATE TABLE client (id INT, client_name TEXT, country TEXT, last_name TEXT, phone TEXT);
INSERT INTO client VALUES
 (1,'Asha','India','Bhat','8125550101'), (2,'Ravikumar','Ukraine','Iyer','9876543210'),
 (3,'Neil','Brazil','Anand','8435551234'), (4,'Daniel','Austria','Cooper','8995557777'),
 (5,'Danish','Germany','Yadav','7005559999'), (6,'Kamal','France','Zaveri','8205553333');

SELECT client_name, phone FROM client WHERE phone LIKE '8__5%' ORDER BY id;
-- result:
--  client_name |   phone
-- -------------+------------
--  Asha        | 8125550101
--  Neil        | 8435551234
--  Daniel      | 8995557777
--  Kamal       | 8205553333
```

Searching for a real `%` or `_` (my addition): escape it with a backslash.
```sql
SELECT '50% off' LIKE '%\%%' AS has_percent, 'ab' LIKE 'a\_' AS literal_underscore;
-- result:
--  has_percent | literal_underscore
-- -------------+--------------------
--  t           | f
```

**In short:** only `%` and `_` are portable; `[ ]` is SQL Server – in Postgres use `SIMILAR TO` or `~`.

## ===== Applications of SQL =====
SQL is used wherever **structured data** must be stored, read, changed and deleted **reliably**, from small apps to huge companies.

| Area | What SQL does there | Real-life example |
|---|---|---|
| **1. Database management (DBMS)** | create tables, schemas, indexes; alter them when needs change; delete or archive old data while keeping integrity; keep data well organised | a college admin builds and changes the `students` schema |
| **2. Data analysis & BI** | `SELECT` to fetch exactly what is needed; aggregates `SUM`, `AVG`, `COUNT`; `WHERE`, `GROUP BY`, `ORDER BY` to filter and sort; feeds BI reports | monthly sales by region |
| **3. Web & app development** | apps keep **ACID** guarantees (Atomicity, Consistency, Isolation, Durability); `COMMIT` saves good work, `ROLLBACK` undoes failed work | checkout in an online shop, banking app |
| **4. Data warehousing** | **ETL** – Extract, Transform, Load; combine data from many databases and platforms; keep it consistent; manage company-wide data | nightly load into a reporting warehouse |
| **5. Finance & banking** | track transactions, balances, loans; keep audit trails for regulators; handle very high volumes safely | ATM withdrawals, online banking, card payments |
| **6. Healthcare** | patient records, history, prescriptions, appointments; controlled access for doctors and staff; research analytics | hospital system tracking treatments and lab results |
| **7. Inventory & supply chain** | products, suppliers and stock in real time; automatic re-ordering; finding slow parts of the chain | a large online retailer running warehouses worldwide |

A tiny example of the "analysis" use (my addition):
```sql
DROP TABLE IF EXISTS store_sale CASCADE;
CREATE TABLE store_sale (sale_id INT, region TEXT, amount NUMERIC(8,2));
INSERT INTO store_sale VALUES (1,'North',1200),(2,'South',800),(3,'North',450),(4,'East',990),(5,'South',300);

SELECT region, COUNT(*) AS sales, SUM(amount) AS total, ROUND(AVG(amount), 2) AS average
FROM store_sale
GROUP BY region
ORDER BY total DESC;
-- result:
--  region | sales |  total  | average
-- --------+-------+---------+---------
--  North  |     2 | 1650.00 |  825.00
--  South  |     2 | 1100.00 |  550.00
--  East   |     1 |  990.00 |  990.00
```

**In short:** anywhere there is structured data – banks, hospitals, shops, websites, analytics – SQL is the tool.

## ===== SQL Career Paths =====
SQL is a basic skill in many jobs: developers, data scientists, testers and DBAs all use it to query, update and manage data.

Salary numbers are left out on purpose – they change quickly and differ a lot by country and company.

### Roles that need SQL
| Role | What they do | Key skills |
|---|---|---|
| **Data Analyst** | studies data, finds trends, makes reports so managers can decide; turns raw data into insights | SQL (`SELECT`, `JOIN`, `GROUP BY`), Excel, Power BI, Tableau, basic statistics |
| **Data Engineer** | builds and runs **pipelines** that collect, store and process large data | advanced SQL, Python or Java, big-data tools (Hadoop, Spark) |
| **Software Tester (QA with SQL)** | tests apps and checks the data in the database is right; finds and reports bugs | SQL queries, Selenium, JIRA, testing concepts |
| **Database Administrator (DBA)** | keeps databases fast, safe and available: monitoring, query tuning, backups | strong SQL, MySQL / Oracle / PostgreSQL, performance tuning |
| **Business Intelligence (BI) Analyst** | studies business data and builds dashboards and reports with charts | SQL, Power BI, Tableau, business understanding |
| **Backend Developer** | builds server-side apps and APIs, handles the database layer, makes it fast and scalable | SQL, Java / Python / Node.js, database design |

### A simple path (my addition)
```
 Basics (SELECT, WHERE, ORDER BY)
        │
 Joins, GROUP BY, subqueries
        │
 Design: keys, normalization, indexes
        │
 ┌──────┴───────────────┬────────────────────┐
 Analyst / BI          Backend / QA        DBA / Data Engineer
 (reports, dashboards) (app + DB code)     (tuning, pipelines, backups)
```

**In short:** SQL opens many doors; what you add to it (BI tools, a programming language, admin skills) decides the role.

### One line to remember
SQL is the standard language for relational databases: pick the right **data types**, filter with **operators** and **wildcards**, know the **five command families** (DDL, DQL, DML, DCL, TCL), comment your code, and remember that every vendor has its own dialect.

## Practice questions

1. What is the output of `SELECT 17 / 5, 17 % 5, 17.0 / 5;` in PostgreSQL?
<details><summary>Answer</summary>

`3`, `2`, `3.4000000000000000`. Integer divided by integer gives a whole number (the fraction is cut off). `%` gives the remainder. If one side is a decimal, the result keeps the fraction.
</details>

2. Which command family does each belong to: `TRUNCATE`, `SELECT`, `GRANT`, `UPDATE`, `SAVEPOINT`?
<details><summary>Answer</summary>

`TRUNCATE` → DDL, `SELECT` → DQL, `GRANT` → DCL, `UPDATE` → DML, `SAVEPOINT` → TCL.
</details>

3. Write a pattern for names that have exactly 5 letters and the second letter is `a`.
<details><summary>Answer</summary>

`WHERE name LIKE '_a___'` – one `_` before the `a`, three after it, 5 characters in total.
</details>

4. Why does `WHERE manager_id = NULL` return no rows, and what should you write?
<details><summary>Answer</summary>

`NULL` means "unknown", and comparing anything with unknown gives unknown (not TRUE), so no row passes the filter. Write `WHERE manager_id IS NULL`.
</details>
