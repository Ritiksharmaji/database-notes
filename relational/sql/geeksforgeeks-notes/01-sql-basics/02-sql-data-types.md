# SQL Data Types
> Part of **SQL Basics** (GeeksforGeeks SQL tutorial, section 1). Notes are in my own words.

Every column has a **data type**. It decides **what values are allowed**, **how much space** each value takes, and **which operations** make sense (you can add numbers, not names).

The ranges on the original page are the **SQL Server** sizes. I list those, then the Postgres types (my addition).

## 1. Numeric data types

### Exact numeric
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

### Approximate numeric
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

## 2. Character and string data types
Used for text. Choose **fixed length** or **variable length**.

| Type | Meaning | Max size (SQL Server) |
|---|---|---|
| `CHAR(n)` | **fixed** length; shorter values are padded with spaces | 8000 characters |
| `VARCHAR(n)` | **variable** length up to `n` | 8000 characters |
| `VARCHAR(MAX)` | variable length, very large (added in SQL Server 2005) | 2³¹ − 1 characters |
| `TEXT` | variable length, very large (older type) | 2,147,483,647 characters |

### Unicode character types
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

## 3. Date and time data types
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

## 4. Binary data types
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

## 5. Boolean data type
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

## 6. Special data types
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

## Same idea in MySQL / SQL Server / PostgreSQL (my addition)
| Need | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| tiny integer | `TINYINT` | `TINYINT` | `SMALLINT` |
| exact money | `DECIMAL(10,2)` | `DECIMAL(10,2)` / `MONEY` | `NUMERIC(10,2)` |
| Unicode text | `VARCHAR` (utf8mb4) | `NVARCHAR` | `VARCHAR` / `TEXT` |
| date + time | `DATETIME` | `DATETIME2` | `TIMESTAMP` |
| binary | `BLOB` / `VARBINARY` | `VARBINARY(MAX)` | `BYTEA` |
| boolean | `BOOLEAN` (= `TINYINT(1)`) | `BIT` | `BOOLEAN` |

**In short:** pick the smallest type that fits; exact numbers for money, `TEXT`/`VARCHAR` for words, `TIMESTAMPTZ` for real moments in time.

---
← [What is SQL](01-what-is-sql.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL Operators](03-sql-operators.md) →
