# Miscellaneous SQL Topics
> Source topics: GeeksforGeeks SQL tutorial, section 14. Notes are in my own words.

Topics in this file:
1. Pivot and unpivot
2. Triggers
3. SQL hosting
4. SQL performance tuning
5. Stored procedures (and functions)
6. Transactions
7. Window functions
8. Cursors
9. CTE (Common Table Expression), including recursive CTE
10. Database tuning

All runnable examples are **PostgreSQL 17**. When a topic is taught with SQL Server / Oracle syntax, that form is shown in a `-- no-run` block and the Postgres version is runnable.

## ===== Pivot and Unpivot =====

**Pivot** and **unpivot** change the **shape** of a result. They swap rows and columns so a report is easier to read.

| Operation | What it does | Typical use |
|---|---|---|
| **Pivot** | turns **row values** into **columns** | a report: one column per category / month |
| **Unpivot** | turns **columns** back into **rows** | normalising a wide spreadsheet-like table |

```
Before pivot (long)            After pivot (wide)
student  subject  marks        student  maths  science
Asha     maths    80     -->   Asha     80     70
Asha     science  70           Ravi     65     90
Ravi     maths    65
Ravi     science  90
```

### Pivot

A pivot needs three things:
1. A **grouping column** (stays as a row label) — e.g. `student`.
2. A **pivot column** whose distinct values become new columns — e.g. `subject`.
3. An **aggregate** for the cell value — `SUM`, `COUNT`, `AVG`, `MAX` ...

SQL Server and Oracle have a `PIVOT` keyword:

```sql
-- no-run
-- SQL Server / Oracle syntax (not in PostgreSQL)
SELECT student, [maths], [science]
FROM (SELECT student, subject, marks FROM results) AS src
PIVOT (
    SUM(marks)                       -- aggregate + value column
    FOR subject IN ([maths], [science])  -- pivot column + list of values
) AS pvt;
```

PostgreSQL has **no `PIVOT` keyword**. The normal way is **conditional aggregation**: one `SUM(...) FILTER (WHERE ...)` (or `SUM(CASE WHEN ...)`) per wanted column.

```sql
DROP TABLE IF EXISTS course_sales CASCADE;
CREATE TABLE course_sales (
    course   text,
    category text,
    price    int
);
INSERT INTO course_sales VALUES
  ('SQL Basics',   'programming', 500),
  ('SQL Basics',   'interview',   300),
  ('Java Core',    'programming', 800),
  ('Java Core',    'programming', 200),
  ('DSA Sprint',   'interview',   700);

-- Way 1: FILTER (Postgres-style, clean)
SELECT course,
       COALESCE(SUM(price) FILTER (WHERE category = 'programming'), 0) AS programming,
       COALESCE(SUM(price) FILTER (WHERE category = 'interview'),   0) AS interview
FROM course_sales
GROUP BY course
ORDER BY course;
--   course    | programming | interview
-- ------------+-------------+-----------
--  DSA Sprint |           0 |       700
--  Java Core  |        1000 |         0
--  SQL Basics |         500 |       300

-- Way 2: CASE inside SUM (works in every database)
SELECT course,
       SUM(CASE WHEN category = 'programming' THEN price ELSE 0 END) AS programming,
       SUM(CASE WHEN category = 'interview'   THEN price ELSE 0 END) AS interview
FROM course_sales
GROUP BY course
ORDER BY course;
-- same result as Way 1
```

Key points:
- Each distinct category value became **its own column**.
- `SUM` combined the two `Java Core / programming` rows into one cell (1000).

#### crosstab() from the tablefunc extension (my addition)

Postgres ships an optional extension, **tablefunc**, with a `crosstab()` function. You give it a query that returns `(row_name, category, value)` sorted, and you must list the output columns and their types.

```sql
CREATE EXTENSION IF NOT EXISTS tablefunc;
DROP TABLE IF EXISTS course_sales CASCADE;
CREATE TABLE course_sales (course text, category text, price int);
INSERT INTO course_sales VALUES
  ('SQL Basics','programming',500), ('SQL Basics','interview',300),
  ('Java Core','programming',800),  ('Java Core','programming',200),
  ('DSA Sprint','interview',700);

SELECT *
FROM crosstab(
  $$ SELECT course, category, SUM(price)::int
     FROM course_sales GROUP BY course, category ORDER BY 1, 2 $$,
  $$ VALUES ('programming'), ('interview') $$      -- fixed list of categories
) AS ct(course text, programming int, interview int);
--    course   | programming | interview
-- ------------+-------------+-----------
--  DSA Sprint |             |       700
--  Java Core  |        1000 |
--  SQL Basics |         500 |       300
```

Missing cells come back as **NULL** (not 0). Use the two-argument form (with the category list) so values land in the right column even when some are missing.

### Unpivot

**Unpivot** does the reverse: several columns become **(name, value)** rows.

Important: if the pivot **aggregated** data (like the two Java rows summed to 1000), the unpivot cannot bring back the original detail rows. You get the totals, not the originals.

```sql
-- no-run
-- SQL Server / Oracle syntax (not in PostgreSQL)
SELECT course, category, price
FROM course_totals
UNPIVOT (
    price FOR category IN (programming, interview)
) AS unpvt;
```

In PostgreSQL use **`CROSS JOIN LATERAL (VALUES ...)`** or **`unnest()`** of two arrays.

```sql
DROP TABLE IF EXISTS course_totals CASCADE;
CREATE TABLE course_totals (course text, programming int, interview int);
INSERT INTO course_totals VALUES
  ('DSA Sprint', 0, 700),
  ('Java Core', 1000, 0),
  ('SQL Basics', 500, 300);

-- Way 1: LATERAL VALUES — one output row per listed column
SELECT t.course, v.category, v.price
FROM course_totals t
CROSS JOIN LATERAL (VALUES
    ('programming', t.programming),
    ('interview',   t.interview)
) AS v(category, price)
WHERE v.price > 0                 -- drop empty cells, like UNPIVOT drops NULLs
ORDER BY t.course, v.category;
--    course   |  category   | price
-- ------------+-------------+-------
--  DSA Sprint | interview   |   700
--  Java Core  | programming |  1000
--  SQL Basics | interview   |   300
--  SQL Basics | programming |   500

-- Way 2: unnest two arrays side by side
SELECT course,
       unnest(ARRAY['programming', 'interview'])  AS category,
       unnest(ARRAY[programming, interview])      AS price
FROM course_totals
WHERE course = 'SQL Basics';
--    course   |  category   | price
-- ------------+-------------+-------
--  SQL Basics | programming |   500
--  SQL Basics | interview   |   300
```

**In short:** Pivot = rows → columns with an aggregate. Unpivot = columns → rows. Postgres has no keyword for either: use `FILTER`/`CASE` (or `crosstab`) to pivot and `LATERAL VALUES`/`unnest` to unpivot.

## ===== Triggers =====

A **trigger** is a piece of code the database **runs by itself** when a certain event happens on a table — `INSERT`, `UPDATE` or `DELETE`. You never call it directly. It is used to **automate work** and **keep data consistent** (audit logs, timestamps, validation, totals).

### How a trigger is built in PostgreSQL

Postgres splits a trigger into **two objects**:
1. A **trigger function** — written in PL/pgSQL, returns type `trigger`.
2. A **`CREATE TRIGGER`** statement — ties the function to a table, an event and a timing.

```sql
-- no-run
-- PostgreSQL template
CREATE OR REPLACE FUNCTION fn_name() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    -- NEW = the new row (INSERT/UPDATE), OLD = the old row (UPDATE/DELETE)
    RETURN NEW;          -- BEFORE row triggers: return the row to save (or NULL to skip it)
END;
$$;

CREATE TRIGGER trg_name
{BEFORE | AFTER | INSTEAD OF} {INSERT | UPDATE | DELETE} [OR ...]
ON table_name
FOR EACH {ROW | STATEMENT}
EXECUTE FUNCTION fn_name();
```

```sql
-- no-run
-- SQL Server form (one object; uses the virtual tables "inserted" and "deleted")
CREATE TRIGGER trg_name ON users
AFTER UPDATE
AS
BEGIN
    UPDATE users SET updated_at = GETDATE()
    WHERE id IN (SELECT id FROM inserted);
END;
```

### Example: keep an "updated_at" timestamp up to date

Steps: (1) create the table, (2) create the trigger, (3) insert data, (4) update a row and see the trigger work.

```sql
DROP TABLE IF EXISTS app_users CASCADE;
-- Step 1: table
CREATE TABLE app_users (
    id         int PRIMARY KEY,
    name       text,
    email      text,
    updated_at timestamp DEFAULT '2026-01-01 00:00'
);

-- Step 2: trigger function + trigger
CREATE OR REPLACE FUNCTION set_updated_at() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    NEW.updated_at := '2026-12-21 10:00';   -- in real code: now()
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_users_updated
BEFORE UPDATE ON app_users
FOR EACH ROW EXECUTE FUNCTION set_updated_at();

-- Step 3: data
INSERT INTO app_users (id, name, email) VALUES
  (1, 'Asha', 'asha@mail.test'),
  (2, 'Ravi', 'ravi@mail.test');

-- Step 4: update one row
UPDATE app_users SET email = 'asha.k@mail.test' WHERE id = 1;

SELECT id, name, email, updated_at FROM app_users ORDER BY id;
--  id | name |      email       |     updated_at
-- ----+------+------------------+---------------------
--   1 | Asha | asha.k@mail.test | 2026-12-21 10:00:00
--   2 | Ravi | ravi@mail.test   | 2026-01-01 00:00:00
```

I used a fixed timestamp so the output is repeatable; normally you write `NEW.updated_at := now();`.

### Types of triggers

| Type | Fires on | Used for |
|---|---|---|
| **DDL trigger** | `CREATE`, `ALTER`, `DROP` (schema changes) | tracking or **blocking** structure changes |
| **DML trigger** | `INSERT`, `UPDATE`, `DELETE` (data changes) | validation, change logs, cascading updates |
| **Logon trigger** | a user **logs in** (SQL Server) | login auditing, access control, limiting sessions |

#### DDL triggers

In SQL Server you write `CREATE TRIGGER ... ON DATABASE FOR CREATE_TABLE, ALTER_TABLE, DROP_TABLE` and roll back. In PostgreSQL the same idea is an **event trigger**.

```sql
-- no-run
-- SQL Server: stop anyone creating, altering or dropping tables
CREATE TRIGGER block_table_changes ON DATABASE
FOR CREATE_TABLE, ALTER_TABLE, DROP_TABLE
AS
BEGIN
    PRINT 'Table changes are not allowed';
    ROLLBACK;
END;
```

```sql
-- no-run
-- PostgreSQL event trigger (needs superuser, and it is database-wide,
-- so I did not put it in a runnable block — it would block DROP TABLE in later blocks)
CREATE OR REPLACE FUNCTION stop_drops() RETURNS event_trigger
LANGUAGE plpgsql AS $$
BEGIN
    RAISE EXCEPTION 'DROP is blocked: %', tg_tag;
END;
$$;
CREATE EVENT TRIGGER no_drops ON ddl_command_start
WHEN TAG IN ('DROP TABLE')
EXECUTE FUNCTION stop_drops();
-- DROP TABLE x;  →  ERROR:  DROP is blocked: DROP TABLE
```

#### DML triggers — block changes on a sensitive table

Raising an error is enough to stop the statement; an explicit rollback is optional because the error already cancels the change.

```sql
DROP TABLE IF EXISTS exam_marks CASCADE;
CREATE TABLE exam_marks (student text, marks int);
INSERT INTO exam_marks VALUES ('Neha', 88);

CREATE OR REPLACE FUNCTION lock_marks() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    RAISE EXCEPTION 'exam_marks is read-only (% blocked)', TG_OP;
END;
$$;

CREATE TRIGGER trg_lock_marks
BEFORE INSERT OR UPDATE OR DELETE ON exam_marks
FOR EACH STATEMENT EXECUTE FUNCTION lock_marks();

-- Try a change, catch the error so the block keeps running
DO $$
BEGIN
    UPDATE exam_marks SET marks = 100 WHERE student = 'Neha';
EXCEPTION WHEN others THEN
    RAISE NOTICE 'caught: %', SQLERRM;
END;
$$;
-- NOTICE:  caught: exam_marks is read-only (UPDATE blocked)

SELECT * FROM exam_marks;
--  student | marks
-- ---------+-------
--  Neha    |    88      (unchanged)
```

#### Logon triggers

These exist in **SQL Server** (`CREATE TRIGGER ... ON ALL SERVER FOR LOGON`), and the message goes to the SQL Server error log. PostgreSQL has **no logon trigger** (my addition). The usual Postgres alternatives are the `log_connections = on` setting, or the `login` event trigger added in PostgreSQL 17.

```sql
-- no-run
-- SQL Server
CREATE TRIGGER log_logins ON ALL SERVER
FOR LOGON
AS
BEGIN
    PRINT 'User logged in: ' + ORIGINAL_LOGIN();
END;
```

### Real-world uses

1. **Update a related table** — when a grade changes, recalculate the student's total.
2. **Validate data** — reject marks outside 0–100.

### BEFORE vs AFTER triggers

| Timing | Runs | Good for |
|---|---|---|
| **BEFORE** | before the row is written | **checking** or **changing** the row (`NEW.x := ...`) |
| **AFTER** | after the row is written | **logging** and **updating other tables** |
| **INSTEAD OF** (my addition) | in place of the action | making a **view** writable |

Note: a BEFORE trigger is the right place for validation — it can stop a bad row before anything is stored.

### Example: validation (BEFORE) + automatic totals (AFTER) on a student report

```sql
DROP TABLE IF EXISTS marks CASCADE;
DROP TABLE IF EXISTS report CASCADE;
CREATE TABLE marks (
    student text,
    subject text,
    score   int
);
CREATE TABLE report (
    student    text PRIMARY KEY,
    total      int,
    subjects   int,
    percentage numeric(5,2)
);

-- BEFORE: validation
CREATE OR REPLACE FUNCTION check_score() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    IF NEW.score < 0 OR NEW.score > 100 THEN
        RAISE EXCEPTION 'score % is out of range 0-100', NEW.score;
    END IF;
    RETURN NEW;
END;
$$;
CREATE TRIGGER trg_check_score
BEFORE INSERT OR UPDATE ON marks
FOR EACH ROW EXECUTE FUNCTION check_score();

-- AFTER: recalculate total and percentage in another table
CREATE OR REPLACE FUNCTION refresh_report() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO report (student, total, subjects, percentage)
    SELECT student, SUM(score), COUNT(*), ROUND(SUM(score) * 100.0 / (COUNT(*) * 100), 2)
    FROM marks WHERE student = NEW.student
    GROUP BY student
    ON CONFLICT (student) DO UPDATE
       SET total = EXCLUDED.total,
           subjects = EXCLUDED.subjects,
           percentage = EXCLUDED.percentage;
    RETURN NULL;              -- return value of an AFTER trigger is ignored
END;
$$;
CREATE TRIGGER trg_refresh_report
AFTER INSERT OR UPDATE ON marks
FOR EACH ROW EXECUTE FUNCTION refresh_report();

INSERT INTO marks VALUES
  ('Karan', 'maths',   72),
  ('Karan', 'science', 88),
  ('Neha',  'maths',   95);

-- A bad row is stopped by the BEFORE trigger
DO $$
BEGIN
    INSERT INTO marks VALUES ('Neha', 'science', 140);
EXCEPTION WHEN others THEN
    RAISE NOTICE 'caught: %', SQLERRM;
END;
$$;
-- NOTICE:  caught: score 140 is out of range 0-100

SELECT * FROM report ORDER BY student;
--  student | total | subjects | percentage
-- ---------+-------+----------+------------
--  Karan   |   160 |        2 |      80.00
--  Neha    |    95 |        1 |      95.00
```

### Viewing and managing triggers

SQL Server lists triggers from `sys.triggers` (columns like `name` and `is_instead_of_trigger`). In Postgres use the catalog `pg_trigger` or `information_schema.triggers`; in psql type `\d table_name`.

```sql
DROP TABLE IF EXISTS t_demo CASCADE;
CREATE TABLE t_demo (id int, note text);
CREATE OR REPLACE FUNCTION t_demo_fn() RETURNS trigger
LANGUAGE plpgsql AS $$ BEGIN RETURN NEW; END; $$;
CREATE TRIGGER trg_t_demo BEFORE INSERT ON t_demo
FOR EACH ROW EXECUTE FUNCTION t_demo_fn();

SELECT trigger_name, event_manipulation, action_timing, event_object_table
FROM information_schema.triggers
WHERE event_object_table = 't_demo';
--  trigger_name | event_manipulation | action_timing | event_object_table
-- --------------+--------------------+---------------+--------------------
--  trg_t_demo   | INSERT             | BEFORE        | t_demo

ALTER TABLE t_demo DISABLE TRIGGER trg_t_demo;   -- switch off for a while
ALTER TABLE t_demo ENABLE TRIGGER trg_t_demo;    -- switch on again
DROP TRIGGER trg_t_demo ON t_demo;               -- remove it
```

**One line to remember:** A trigger = automatic code on INSERT/UPDATE/DELETE; in Postgres it is a `RETURNS trigger` function plus `CREATE TRIGGER`; BEFORE to check/change, AFTER to log/update others.

## ===== SQL Hosting =====

**SQL hosting** means keeping a database on a **server** (not your own laptop) so applications and users can reach it over a network. It gives:
- **remote storage** of data,
- a place to **query and manage** the data,
- **security, backups and reliability**,
- room to **grow** as the app grows.

### Types of hosting

| Type | What it is | Good | Not so good |
|---|---|---|---|
| **On-premises** | servers in the company's own building/data centre | full control, data stays inside | hard to scale, you do all maintenance |
| **Cloud** | database on a cloud provider's machines | scale up/down easily, pay for what you use | bills can grow, less control |
| **Shared** | many sites/databases on one server | cheapest | slow when neighbours are busy |
| **Dedicated** | one whole server for one app/database | fast, isolated, secure | expensive, needs admin skills |
| **Managed** | provider runs backups, updates, security, tuning for you | little admin work | costs more, fewer low-level settings |
| **Serverless** | no server to manage; scales by itself; pay per use | zero idle cost, auto-scale | cold starts, provider limits |

Examples of each (my addition): managed — Amazon RDS, Google Cloud SQL, Azure SQL Database; serverless — Aurora Serverless, Neon, Azure SQL serverless. (The source page lists cloud *functions* products as serverless examples; those are compute, not databases.)

### What hosted SQL is used for

- **Data storage** — large amounts of structured data.
- **User management** — accounts, logins, profiles.
- **E-commerce** — products, customers, orders.
- **Security** — keeping out unauthorised users.
- **Remote access** — reach the data from anywhere over the internet.

### Popular databases for hosting

| Database | Best fit |
|---|---|
| **Oracle** | big enterprise, high-traffic, mission-critical systems |
| **MySQL** | simple, fast, secure, low cost — very common for websites |
| **MS SQL Server** | scalable relational DB for very busy apps, Microsoft stack |
| **MS Access** | tiny, low-traffic apps only; not for complex sites |
| **PostgreSQL** (my addition) | free, standards-friendly, rich features (JSONB, PostGIS) |

### Real examples

- **E-commerce** — products, customers, orders, payments.
- **Social media** — profiles, posts, comments, likes, follows.
- **Banking/finance** — accounts, transactions, balances, audit logs.
- **Enterprise apps** — employees, payroll, inventory, reports.

**In short:** Hosting = where the database lives. Pick on-prem for control, cloud/managed for ease, serverless for spiky low traffic.

## ===== SQL Performance Tuning =====

**Performance tuning** = making queries run **faster** and use **fewer resources**, so response time and server load go down.

What makes a query slow:
- **Table size** — more rows to read.
- **Joins** — especially large joins without indexes.
- **Aggregations** — `GROUP BY`, `COUNT`, `SUM` over many rows.
- **Concurrency** — many users at once, waiting on locks.

### Finding slow queries

The page explains this for SQL Server:

| SQL Server tool | Postgres equivalent (my addition) |
|---|---|
| **Execution plan** in SSMS — shows missing indexes, table scans | `EXPLAIN` / `EXPLAIN ANALYZE` |
| **Monitor resource usage** — CPU, memory, disk over time (Windows Performance Monitor) | OS tools (`top`, `iostat`), cloud metrics |
| **DMVs** (dynamic management views) — slow queries, plans, CPU/IO | `pg_stat_statements`, `pg_stat_activity`, `pg_stat_user_tables` |

```sql
DROP TABLE IF EXISTS big_orders CASCADE;
CREATE TABLE big_orders (id int, customer_id int, amount int);
INSERT INTO big_orders
SELECT g, g % 1000, (g * 7) % 500 FROM generate_series(1, 100000) g;
ANALYZE big_orders;

-- Without an index: the planner must read the whole table
EXPLAIN (COSTS OFF) SELECT * FROM big_orders WHERE customer_id = 42;
--           QUERY PLAN
-- ------------------------------
--  Seq Scan on big_orders
--    Filter: (customer_id = 42)

CREATE INDEX idx_big_orders_customer ON big_orders (customer_id);
ANALYZE big_orders;

-- With an index: only the matching rows are read
EXPLAIN (COSTS OFF) SELECT * FROM big_orders WHERE customer_id = 42;
--                       QUERY PLAN
-- -------------------------------------------------------
--  Bitmap Heap Scan on big_orders
--    Recheck Cond: (customer_id = 42)
--    ->  Bitmap Index Scan on idx_big_orders_customer
--          Index Cond: (customer_id = 42)
```

(The exact plan can differ a little between machines; the point is **Seq Scan → Index scan**.)

### Query optimization techniques

#### 1. Select only the columns you need, not `SELECT *`
Fewer columns = less data read, sent and held in memory. It can also let Postgres answer from the index alone (index-only scan).

#### 2. Avoid `SELECT DISTINCT` when you don't need it
`DISTINCT` must sort or hash every row to remove duplicates. Use it only when duplicates really can appear — and be careful, removing it **can change the result** if duplicates do exist. Often a better fix is a more precise `WHERE` or `EXISTS`.

#### 3. Use explicit `INNER JOIN` instead of joining in `WHERE`
The old comma style `FROM a, b WHERE a.id = b.id` makes it easy to forget the condition and produce a huge **cartesian product**. `JOIN ... ON` is clearer. (In Postgres both usually give the same plan — the gain is mainly safety and readability, my addition.)

#### 4. Filter with `WHERE`, not `HAVING`
`WHERE` removes rows **before** grouping; `HAVING` filters **after** grouping. Put row conditions in `WHERE` so fewer rows are grouped. Keep `HAVING` for conditions on aggregates.

```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (customer text, sale_date date, amount int);
INSERT INTO sales VALUES
  ('Asha',  '2025-03-01', 200), ('Asha',  '2026-02-10', 300),
  ('Ravi',  '2026-05-05', 150), ('Ravi',  '2026-06-01', 250),
  ('Karan', '2025-12-31', 900);

-- Slower style: groups every year, then throws most groups away
--   ... GROUP BY customer, EXTRACT(YEAR FROM sale_date) HAVING EXTRACT(YEAR FROM sale_date) = 2026

-- Better: filter rows first, then group
SELECT customer, SUM(amount) AS total_2026
FROM sales
WHERE sale_date >= '2026-01-01' AND sale_date < '2027-01-01'
GROUP BY customer
ORDER BY customer;
--  customer | total_2026
-- ----------+------------
--  Asha     |        300
--  Ravi     |        400
```

#### 5. Run heavy jobs in off-peak hours
Reports, bulk loads and big batch updates should run when traffic is low (e.g. at night), so they don't slow down users.

### Index tuning

- Keep indexes **short** (few, small columns) — less space, faster to search.
- Index columns with **many distinct values** (high selectivity) — they filter well.
- Use a **clustered index** for data that is read often in key order.
- Avoid a clustered index on columns that **change often** — every change moves the row.

Note (my addition): Postgres has no permanent clustered index. `CLUSTER table USING index` reorders the table **once**; new rows are not kept in order.

**One line to remember:** Measure first (`EXPLAIN ANALYZE`), then fix: fewer columns, filter early, explicit joins, the right indexes.

## ===== Stored Procedures (and Functions) =====

A **stored procedure** is a named block of SQL + logic **saved inside the database**. You call it by name. It can:
- run **many statements in one call**,
- take **input** parameters and give **output**,
- remove repeated SQL from application code.

### Syntax

```sql
-- no-run
-- PostgreSQL template
CREATE OR REPLACE PROCEDURE proc_name(param1 type, INOUT result type DEFAULT NULL)
LANGUAGE plpgsql
AS $$
BEGIN
    -- SQL statements
END;
$$;

CALL proc_name(value1);
```

```sql
-- no-run
-- SQL Server template
CREATE PROCEDURE proc_name
    @param1 datatype
AS
BEGIN
    -- SQL statements
END;

EXEC proc_name @param1 = 'value';
```

- `CREATE PROCEDURE` — the keyword that makes it.
- **parameters** — values passed in (and out).
- **body** — the code between `BEGIN` and `END` (in Postgres wrapped in `$$ ... $$`).

### Types of stored procedures

| Type | Meaning | Examples |
|---|---|---|
| **System** | built in, for admin and settings | SQL Server: `sp_help` (show object details), `sp_rename` (rename an object) |
| **User-defined** | written by you for business logic | calculate sales totals, place an order |
| **CLR** | written in a .NET language, runs inside SQL Server | heavy string handling, special maths |

In Postgres (my addition): system helpers are built-in **functions** (e.g. `pg_size_pretty`, `pg_get_functiondef`), and the CLR idea maps to other procedural languages such as PL/Python or PL/Perl.

### Benefits

- **Performance** — the plan is prepared and reused (SQL Server precompiles; Postgres PL/pgSQL caches plans per session).
- **Security** — users can get `EXECUTE` on the procedure without direct table access.
- **Less network traffic** — many statements, one round trip.
- **Easy maintenance** — change it in one place, every caller gets the fix.

### Example: customers from a given country

```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (id int, name text, phone text, country text);
INSERT INTO customers VALUES
  (1, 'Asha',  '98100-11111', 'India'),
  (2, 'Liam',  '0412-222-333', 'Australia'),
  (3, 'Ravi',  '98100-22222', 'India');

-- A procedure cannot return rows directly; returning a SET of rows is a FUNCTION's job.
CREATE OR REPLACE FUNCTION customers_by_country(p_country text)
RETURNS TABLE (name text, phone text)
LANGUAGE sql AS $$
    SELECT c.name, c.phone FROM customers c WHERE c.country = p_country ORDER BY c.name;
$$;

SELECT * FROM customers_by_country('India');
--  name |    phone
-- ------+-------------
--  Asha | 98100-11111
--  Ravi | 98100-22222
```

```sql
-- no-run
-- SQL Server version of the same idea
CREATE PROCEDURE GetCustomersByCountry @Country varchar(50)
AS
BEGIN
    SELECT name, phone FROM customers WHERE country = @Country;
END;
EXEC GetCustomersByCountry @Country = 'India';
```

### A real procedure in Postgres: place an order (with COMMIT inside)

```sql
DROP TABLE IF EXISTS stock CASCADE;
DROP TABLE IF EXISTS shop_orders CASCADE;
CREATE TABLE stock (item text PRIMARY KEY, qty int CHECK (qty >= 0));
CREATE TABLE shop_orders (id serial PRIMARY KEY, item text, qty int);
INSERT INTO stock VALUES ('pen', 10), ('book', 2);

CREATE OR REPLACE PROCEDURE place_order(p_item text, p_qty int, INOUT p_order_id int DEFAULT NULL)
LANGUAGE plpgsql AS $$
BEGIN
    UPDATE stock SET qty = qty - p_qty WHERE item = p_item;   -- CHECK stops negative stock
    IF NOT FOUND THEN
        RAISE EXCEPTION 'unknown item %', p_item;
    END IF;
    INSERT INTO shop_orders (item, qty) VALUES (p_item, p_qty)
    RETURNING id INTO p_order_id;
END;
$$;

CALL place_order('pen', 3);
--  p_order_id
-- ------------
--           1
CALL place_order('book', 1);
--  p_order_id
-- ------------
--           2

SELECT * FROM stock ORDER BY item;
--  item | qty
-- ------+-----
--  book |   1
--  pen  |   7
```

### Procedure vs function in PostgreSQL (my addition)

| | **PROCEDURE** | **FUNCTION** |
|---|---|---|
| Called with | `CALL p(...)` | `SELECT f(...)` or inside any query |
| Returns | nothing, or values through `INOUT`/`OUT` params | a value, a row, or a set of rows (`RETURNS TABLE`) |
| Use in `SELECT`/`WHERE` | no | yes |
| `COMMIT` / `ROLLBACK` inside | **yes** (when called outside an explicit transaction block) | no |
| Typical job | multi-step work: batch jobs, order processing | calculations and queries that return data |
| Exists since | PostgreSQL 11 | always |

### Real-world uses

- **Order processing** — insert order, reduce stock, create invoice.
- **Employee management** — salary, tax deduction, payslip.
- **Data validation** — check a record exists before inserting.
- **Audit logging** — write who changed sensitive data and when.

### Best practices

1. Keep each procedure **small and readable** (one job).
2. Handle errors properly (`EXCEPTION` block in PL/pgSQL, `TRY...CATCH` in SQL Server).
3. Prefer **set-based** SQL over cursors/loops.
4. Use **parameters** instead of hard-coded values (also protects against SQL injection).

**One line to remember:** Procedure = `CALL`, does work, can commit; function = `SELECT`, returns data.

## ===== Transactions =====

A **transaction** is a group of SQL statements treated as **one unit of work**: either **all** changes are saved (**commit**) or **none** are (**rollback**). Full theory (schedules, serializability, locking, recovery) is in my DBMS notes: [Transactions and Concurrency Control](../../../../dbms-concepts/geeksforgeeks-notes/06-transactions-concurrency/notes.md).

Classic reason: a **bank transfer**. Taking ₹500 from Asha and giving it to Ravi are two updates. If the server crashes between them, money disappears. A transaction makes them all-or-nothing.

### ACID properties

| Property | Meaning in one line |
|---|---|
| **Atomicity** | all statements succeed, or the whole thing is undone |
| **Consistency** | the database goes from one valid state to another; constraints always hold |
| **Isolation** | transactions running at the same time don't see each other's half-done work |
| **Durability** | once committed, the change survives a crash or power loss |

### Transaction control commands

| Command | What it does |
|---|---|
| `BEGIN` / `BEGIN TRANSACTION` / `START TRANSACTION` | start a transaction |
| `COMMIT` | save all changes permanently |
| `ROLLBACK` | undo everything since `BEGIN` |
| `SAVEPOINT name` | put a named marker inside the transaction |
| `ROLLBACK TO SAVEPOINT name` | undo only the work done **after** that marker |
| `RELEASE SAVEPOINT name` | delete the marker (its changes stay); you can no longer roll back to it |

#### BEGIN + COMMIT — the bank transfer

```sql
DROP TABLE IF EXISTS accounts CASCADE;
CREATE TABLE accounts (holder text PRIMARY KEY, balance int CHECK (balance >= 0));
INSERT INTO accounts VALUES ('Asha', 1000), ('Ravi', 200);

BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE holder = 'Asha';
UPDATE accounts SET balance = balance + 500 WHERE holder = 'Ravi';
COMMIT;

SELECT * FROM accounts ORDER BY holder;
--  holder | balance
-- --------+---------
--  Asha   |     500
--  Ravi   |     700
```

#### ROLLBACK — undo a delete

```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (id int, name text, age int);
INSERT INTO student VALUES (1, 'Asha', 20), (2, 'Ravi', 21), (3, 'Neha', 20), (4, 'Karan', 22);

BEGIN;
DELETE FROM student WHERE age = 20;
SELECT count(*) FROM student;        -- 2 (inside the transaction)
ROLLBACK;

SELECT count(*) FROM student;
--  count
-- -------
--      4          (the delete was undone)

BEGIN;
DELETE FROM student WHERE age = 20;
COMMIT;
SELECT name FROM student ORDER BY id;
--  name
-- -------
--  Ravi
--  Karan          (now the delete is permanent)
```

#### SAVEPOINT, ROLLBACK TO, RELEASE

```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (id int, name text, age int);
INSERT INTO student VALUES (1, 'Asha', 20), (2, 'Ravi', 21), (3, 'Neha', 20), (4, 'Karan', 22);

BEGIN;
SAVEPOINT sp1;
DELETE FROM student WHERE age = 20;          -- removes Asha, Neha
SAVEPOINT sp2;
DELETE FROM student WHERE age = 22;          -- removes Karan
ROLLBACK TO SAVEPOINT sp2;                   -- Karan comes back
RELEASE SAVEPOINT sp1;                       -- markers sp1 (and sp2 inside it) are gone
COMMIT;

SELECT name FROM student ORDER BY id;
--  name
-- -------
--  Ravi
--  Karan
```

### Types of transactions

| Type | Meaning |
|---|---|
| **Read** | only reads data (`SELECT`) |
| **Write** | changes data (`INSERT`/`UPDATE`/`DELETE`) |
| **Distributed** | spans more than one database/server (needs two-phase commit) |
| **Implicit** | started automatically by the server — in Postgres every single statement outside `BEGIN` is its own transaction (autocommit) |
| **Explicit** | you start and end it yourself with `BEGIN` ... `COMMIT`/`ROLLBACK` |

### Tips

- **Watch locks** to avoid long waits and deadlocks (`pg_locks`, `pg_stat_activity` in Postgres).
- Keep transactions **short** — never wait for user input inside one.
- **Batch** big changes (e.g. delete 10,000 rows at a time instead of 10 million at once).

**One line to remember:** `BEGIN` … `COMMIT` = all or nothing; savepoints let you undo just part of it.

## ===== Window Functions =====

A **window function** calculates a value **using a group of related rows** (the "window") but, unlike `GROUP BY`, it **does not merge the rows**. Every input row stays in the output and gets an extra column.

Uses: per-group totals/averages next to each row, **rankings**, **running totals**, comparing a row with the previous/next one.

### The OVER clause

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

### Demo table used below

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

### Ranking window functions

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

### LAG, LEAD, running totals and frames (my addition beyond the page's list)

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

### Top-N per group — the most common interview use (my addition)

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

### Fixing common mistakes

1. **Partition carefully** — forget `PARTITION BY` and the whole table becomes one window (a company-wide average instead of per department).
2. **Check ORDER BY** — it decides ranking order and what "previous row" means; missing it makes `LAG`/running totals meaningless.
3. **Performance** — on big tables an index on `(partition_col, order_col)` helps the sort.

**One line to remember:** `func() OVER (PARTITION BY group ORDER BY col)` — calculates across related rows but keeps every row.

## ===== Cursors =====

A **cursor** lets you walk through a query result **one row at a time**, like a pointer moving down the rows. Use it when each row needs **its own logic** (conditional work, step-by-step updates). Cursors are mostly used in procedural SQL: **PL/SQL** (Oracle), **T-SQL** (SQL Server) and **PL/pgSQL** (Postgres).

```
result set           cursor
+--------+-------+
| Asha   | 90000 |  <-- FETCH 1
| Ravi   | 75000 |  <-- FETCH 2
| Neha   | 60000 |  <-- FETCH 3
+--------+-------+
```

### Types of cursors

#### Implicit cursors
Created **automatically** by the database for every `INSERT`, `UPDATE`, `DELETE` (and single-row `SELECT INTO`). You don't declare them. In Oracle PL/SQL you read their status with attributes:

| Oracle attribute (`SQL%...`) | Meaning | PL/pgSQL equivalent (my addition) |
|---|---|---|
| `%FOUND` | the last statement touched at least one row | `FOUND` |
| `%NOTFOUND` | it touched no rows | `NOT FOUND` |
| `%ROWCOUNT` | how many rows were touched | `GET DIAGNOSTICS n = ROW_COUNT` |
| `%ISOPEN` | always FALSE for implicit cursors (closed automatically) | — |

With `FORALL` (bulk DML) Oracle adds `%BULK_ROWCOUNT` (rows touched by each element) and `%BULK_EXCEPTIONS` (errors per element, with `SAVE EXCEPTIONS`).

```sql
-- no-run
-- Oracle PL/SQL: implicit cursor after a bulk salary update
BEGIN
    UPDATE employees SET salary = salary * 1.10 WHERE dept = 'IT';
    IF SQL%FOUND THEN
        DBMS_OUTPUT.PUT_LINE(SQL%ROWCOUNT || ' rows updated');
    END IF;
END;
```

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (name text, dept text, salary int);
INSERT INTO staff VALUES ('Asha','IT',90000), ('Ravi','IT',75000), ('Neha','HR',60000);

DO $$
DECLARE
    n int;
BEGIN
    UPDATE staff SET salary = salary + 5000 WHERE dept = 'IT';
    GET DIAGNOSTICS n = ROW_COUNT;
    IF FOUND THEN
        RAISE NOTICE '% rows updated', n;
    END IF;
END;
$$;
-- NOTICE:  2 rows updated
```

A **`FOR row IN query LOOP`** also uses an implicit cursor — the database opens, fetches and closes it for you:

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (name text, dept text, salary int);
INSERT INTO staff VALUES ('Asha','IT',90000), ('Ravi','IT',75000), ('Neha','HR',60000);

DO $$
DECLARE
    r record;
BEGIN
    FOR r IN SELECT name FROM staff ORDER BY name LOOP
        RAISE NOTICE 'employee: %', r.name;
    END LOOP;
END;
$$;
-- NOTICE:  employee: Asha
-- NOTICE:  employee: Neha
-- NOTICE:  employee: Ravi
```

#### Explicit cursors
**You** declare them and control every step. Use them when you need manual looping, per-row logic, or to move around the result.

### Cursor life cycle

1. **DECLARE** — tie a name to a query.
2. **OPEN** — run the query and prepare the result.
3. **FETCH** — read rows. Directions: `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ABSOLUTE n`, `RELATIVE n` (moving backward needs a **scrollable** cursor).
4. **CLOSE** — release the result set.
5. **DEALLOCATE** — remove the cursor definition from memory (SQL Server). In Postgres, `CLOSE` is enough.

```sql
-- no-run
-- SQL Server T-SQL
DECLARE emp_cur SCROLL CURSOR FOR SELECT name, salary FROM employees;
OPEN emp_cur;
FETCH FIRST FROM emp_cur;
FETCH NEXT  FROM emp_cur;
FETCH LAST  FROM emp_cur;
CLOSE emp_cur;
DEALLOCATE emp_cur;
```

#### Explicit cursor in PL/pgSQL

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (name text, dept text, salary int);
INSERT INTO staff VALUES ('Asha','IT',90000), ('Ravi','IT',75000), ('Neha','HR',60000);

DO $$
DECLARE
    cur CURSOR FOR SELECT name, salary FROM staff ORDER BY salary DESC;
    v_name   text;
    v_salary int;
BEGIN
    OPEN cur;
    LOOP
        FETCH cur INTO v_name, v_salary;
        EXIT WHEN NOT FOUND;
        RAISE NOTICE '% earns %', v_name, v_salary;
    END LOOP;
    CLOSE cur;
END;
$$;
-- NOTICE:  Asha earns 90000
-- NOTICE:  Ravi earns 75000
-- NOTICE:  Neha earns 60000
```

#### SQL-level cursor: DECLARE / FETCH inside a transaction

In plain SQL (outside PL/pgSQL) a cursor must live **inside a transaction** (unless declared `WITH HOLD`).

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (name text, dept text, salary int);
INSERT INTO staff VALUES ('Asha','IT',90000), ('Ravi','IT',75000), ('Neha','HR',60000), ('Karan','HR',58000);

BEGIN;
DECLARE staff_cur SCROLL CURSOR FOR SELECT name, salary FROM staff ORDER BY salary DESC;
FETCH FIRST FROM staff_cur;        -- Asha  | 90000
FETCH NEXT FROM staff_cur;         -- Ravi  | 75000
FETCH LAST FROM staff_cur;         -- Karan | 58000
FETCH PRIOR FROM staff_cur;        -- Neha  | 60000
FETCH ABSOLUTE 2 FROM staff_cur;   -- Ravi  | 75000
FETCH RELATIVE 1 FROM staff_cur;   -- Neha  | 60000
FETCH 2 FROM staff_cur;            -- Karan | 58000  (only 1 row left)
CLOSE staff_cur;
COMMIT;
```

### Common cursor errors

| Error | Cause | Fix |
|---|---|---|
| **Duplicate value** | the per-row insert breaks a unique key | catch it in an `EXCEPTION` block, or check `EXISTS` / use `ON CONFLICT` first |
| **Invalid cursor state** | fetching from a cursor that is not open or already closed | open before fetch; don't use after close |
| **Lock timeout** | a cursor holds row locks (e.g. `FOR UPDATE`) too long | right isolation level, short transactions, release locks quickly |

### Implicit vs explicit cursors

| | Implicit | Explicit |
|---|---|---|
| Created | automatically by the DB | declared by you |
| Control | none — DB opens/closes it | full — open, fetch, close |
| Typical use | single DML statements, simple `FOR` loops | complex row-by-row logic, scrolling |
| Flexibility / speed | less flexible, faster | more flexible, more overhead |

### Advantages
- Row-by-row processing with **custom logic per row**.
- Good for **iterative** jobs.
- Can handle complex / **hierarchical** processing.
- Easy **conditional** actions per row.
- A fallback when a set-based query can't express the logic.

### Limitations
- **Slow** — one row at a time instead of a set.
- More **memory** and **lock** overhead.
- Multi-step, **verbose** code.
- **Bad on large tables** — prefer a single `UPDATE ... FROM` or window functions.

**One line to remember:** Cursor = row-by-row pointer (declare, open, fetch, close); use it only when a set-based query can't do the job.

## ===== CTE (Common Table Expression) =====

A **CTE** is a **named, temporary result set** written with `WITH` at the start of a query. It exists only while that one statement runs. Think of it as a "named subquery" you can refer to below.

Why use it:
- breaks a long query into **readable steps**,
- the same CTE can be **used more than once** in the query,
- enables **recursive** queries (trees, hierarchies),
- replaces deeply **nested subqueries**.

### Syntax

```sql
-- no-run
WITH cte_name (optional_column_list) AS (
    SELECT ...            -- the inner query = a virtual table
)
SELECT ... FROM cte_name; -- the main query uses it
```

Several CTEs are separated by commas: `WITH a AS (...), b AS (SELECT ... FROM a) SELECT ...`.

### Example: average salary per department

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
    emp_id     int PRIMARY KEY,
    name       text,
    dept       text,
    salary     int,
    manager_id int
);
INSERT INTO employees VALUES
  (1, 'Meera', 'Admin', 150000, NULL),
  (2, 'Asha',  'IT',     90000, 1),
  (3, 'Neha',  'HR',     60000, 1),
  (4, 'Ravi',  'IT',     75000, 2),
  (5, 'Karan', 'IT',     70000, 2),
  (6, 'Imran', 'HR',     52000, 3),
  (7, 'Dev',   'IT',     45000, 4);

WITH dept_avg AS (
    SELECT dept, ROUND(AVG(salary)) AS avg_salary
    FROM employees
    GROUP BY dept
)
SELECT * FROM dept_avg ORDER BY dept;
--  dept  | avg_salary
-- -------+------------
--  Admin |     150000
--  HR    |      56000
--  IT    |      70000

-- Using the CTE again: who earns above their department's average?
WITH dept_avg AS (
    SELECT dept, AVG(salary) AS avg_salary FROM employees GROUP BY dept
)
SELECT e.name, e.dept, e.salary
FROM employees e
JOIN dept_avg d ON d.dept = e.dept
WHERE e.salary > d.avg_salary
ORDER BY e.dept, e.name;
--  name | dept | salary
-- ------+------+--------
--  Neha | HR   |  60000
--  Asha | IT   |  90000
--  Ravi | IT   |  75000
```

### Recursive CTE

A **recursive CTE** refers to **itself**. It is the standard way to walk **hierarchies** (org charts, category trees, folder paths) or to generate sequences. It has two parts joined by `UNION ALL`:

1. **Anchor member** — the starting rows (the base case), e.g. the top boss with no manager.
2. **Recursive member** — joins the table to the rows found in the previous step to get the **next level**.

The engine repeats step 2 until it returns **no new rows**. Always make sure it stops — a cycle in the data can loop forever. Guards: a `WHERE level < 10` condition, or (Postgres 14+) the `CYCLE` clause (my addition). SQL Server has `OPTION (MAXRECURSION n)`.

```
           Meera (Admin)            level 1
           /         \
      Asha (IT)    Neha (HR)        level 2
       /     \          \
   Ravi    Karan       Imran        level 3
    |
   Dev                              level 4
```

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept text, salary int, manager_id int);
INSERT INTO employees VALUES
  (1,'Meera','Admin',150000,NULL), (2,'Asha','IT',90000,1), (3,'Neha','HR',60000,1),
  (4,'Ravi','IT',75000,2), (5,'Karan','IT',70000,2), (6,'Imran','HR',52000,3),
  (7,'Dev','IT',45000,4);

WITH RECURSIVE org AS (
    -- Step 1: anchor — top of the tree
    SELECT emp_id, name, manager_id, 1 AS level, name::text AS path
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- Step 2: recursive — people who report to someone already found
    SELECT e.emp_id, e.name, e.manager_id, o.level + 1, o.path || ' > ' || e.name
    FROM employees e
    JOIN org o ON e.manager_id = o.emp_id
    WHERE o.level < 10                       -- safety stop
)
-- Step 3: show name, level and manager name
SELECT o.name, o.level, m.name AS manager, o.path
FROM org o
LEFT JOIN employees m ON m.emp_id = o.manager_id
ORDER BY o.path;
--  name  | level | manager |           path
-- -------+-------+---------+---------------------------
--  Meera |     1 |         | Meera
--  Asha  |     2 | Meera   | Meera > Asha
--  Karan |     3 | Asha    | Meera > Asha > Karan
--  Ravi  |     3 | Asha    | Meera > Asha > Ravi
--  Dev   |     4 | Ravi    | Meera > Asha > Ravi > Dev
--  Neha  |     2 | Meera   | Meera > Neha
--  Imran |     3 | Neha    | Meera > Neha > Imran
```

```sql
-- Recursive CTE as a number generator (my addition)
WITH RECURSIVE nums(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM nums WHERE n < 5
)
SELECT string_agg(n::text, ',') AS numbers FROM nums;
--  numbers
-- -----------
--  1,2,3,4,5
```

### Uses of CTEs
- Split a complex query into **named, reusable steps**.
- Make SQL **easier to read** and review.
- Handle **hierarchical data** with recursion.

### Limitations
- **Temporary** — gone after the statement; not stored like a view.
- **Performance** — referencing a large CTE many times can be slow. In Postgres 12+ a CTE used once is usually inlined; you can force behaviour with `AS MATERIALIZED` / `AS NOT MATERIALIZED` (my addition).
- **Restrictions** — some databases limit CTEs together with `INSERT/UPDATE/DELETE`. (Postgres is generous: it allows data-modifying CTEs like `WITH moved AS (DELETE ... RETURNING *) INSERT ...`, my addition.)

### CTE vs subquery

| | **CTE** | **Subquery** |
|---|---|---|
| Reuse | can be referenced **many times** in the query | written where used; repeat it to reuse |
| Readability | top-down, named steps | nesting gets hard to read |
| Recursion | yes (`WITH RECURSIVE`) | no |
| Efficiency | good when the same result is needed several times | may be recalculated for each use |

**One line to remember:** `WITH name AS (...)` = a named temporary result for one query; `WITH RECURSIVE` = anchor + recursive part for trees.

## ===== Database Tuning =====

**Database tuning** is the wider job of making the whole database fast: better **queries**, the right **indexes**, good **design** (normalization) and enough **system resources** (memory, CPU, disk). Benefits: less **redundant data** and better overall performance.

### 1. Normalization

Split one big table full of repeated data into smaller **related** tables.

```
Before (repeated customer data)                    After
orders_flat                                         customers              orders
order_id customer  city    item                     cust_id name  city     order_id cust_id item
1        Asha      Pune    pen          -->         1       Asha  Pune     1        1       pen
2        Asha      Pune    book                     2       Ravi  Delhi    2        1       book
3        Ravi      Delhi   bag                                             3        2       bag
```

Gains: **consistent** data (Asha's city stored once), **less redundancy**, **clear relationships** through the `cust_id` foreign key. (Full theory: my DBMS normalization notes.)

### 2. Proper indexing

An **index** is a separate sorted structure that points to rows, so the database can find matches **without scanning the whole table**.

```sql
DROP TABLE IF EXISTS clients CASCADE;
CREATE TABLE clients (id int, name text, city text);
INSERT INTO clients
SELECT g, 'client_' || g, CASE WHEN g % 2 = 0 THEN 'Pune' ELSE 'Delhi' END
FROM generate_series(1, 50000) g;
CREATE INDEX idx_clients_name ON clients (name);
ANALYZE clients;

EXPLAIN (COSTS OFF) SELECT * FROM clients WHERE name = 'client_777';
--                    QUERY PLAN
-- ------------------------------------------------
--  Index Scan using idx_clients_name on clients
--    Index Cond: (name = 'client_777'::text)
```

### 3. Avoid bad query habits

1. **Select only needed columns** — not `SELECT *`.
2. **Wildcards on indexed columns** — a **prefix** search `LIKE 'Asha%'` can use a B-tree index; a **leading** wildcard `LIKE '%sha'` cannot. In Postgres the index needs `text_pattern_ops` (or the C collation) for `LIKE` prefix search (my addition). Watch out: `_` is also a wildcard in `LIKE` (one character), so `LIKE 'emp_1%'` has the fixed prefix `emp` only (my addition).
3. **Explicit JOINs** — `JOIN ... ON` instead of comma lists + `WHERE` (clearer, no accidental cartesian product).
4. **Avoid `SELECT DISTINCT`** — `GROUP BY` or `EXISTS` often express the intent better; `DISTINCT` hides duplicate rows created by a bad join.
5. **Replace many `OR`s with `UNION`** — each part can use its own index. (Postgres can also do this by itself with a **BitmapOr** plan, my addition.)
6. **`WHERE` instead of `HAVING`** for row filters — filter before grouping.

```sql
DROP TABLE IF EXISTS clients CASCADE;
CREATE TABLE clients (id int, name text, city text);
INSERT INTO clients
SELECT g, 'cust' || g, CASE WHEN g % 2 = 0 THEN 'Pune' ELSE 'Delhi' END
FROM generate_series(1, 50000) g;
CREATE INDEX idx_clients_name_pattern ON clients (name text_pattern_ops);
CREATE INDEX idx_clients_id ON clients (id);
ANALYZE clients;

-- prefix LIKE can use the index
EXPLAIN (COSTS OFF) SELECT id FROM clients WHERE name LIKE 'cust4999%';
--                                   QUERY PLAN
-- ------------------------------------------------------------------------------
--  Index Scan using idx_clients_name_pattern on clients
--    Index Cond: ((name ~>=~ 'cust4999'::text) AND (name ~<~ 'cust499:'::text))
--    Filter: (name ~~ 'cust4999%'::text)

-- leading wildcard cannot use it
EXPLAIN (COSTS OFF) SELECT id FROM clients WHERE name LIKE '%4999';
--             QUERY PLAN
-- -----------------------------------
--  Seq Scan on clients
--    Filter: (name ~~ '%4999'::text)

-- OR written as UNION: each branch uses its own index
SELECT id, name FROM clients WHERE name = 'cust10'
UNION
SELECT id, name FROM clients WHERE id = 20
ORDER BY id;
--  id |  name
-- ----+--------
--  10 | cust10
--  20 | cust20
```

**One line to remember:** Tune the design (normalize), the access paths (indexes) and the queries (narrow, early filters, explicit joins) — and always check with `EXPLAIN`.

### One line to remember
Pivot/unpivot reshape data, triggers and procedures put logic inside the database, transactions make work all-or-nothing, window functions and CTEs make analysis queries clean, cursors are the slow last resort, and tuning starts with `EXPLAIN`.

## Practice questions

**Q1.** In Postgres, show each customer's total order amount for `'online'` and `'store'` channels as two columns, from a table `orders(customer, channel, amount)`.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (customer text, channel text, amount int);
INSERT INTO orders VALUES ('Asha','online',100), ('Asha','store',50), ('Ravi','online',70), ('Asha','online',30);

SELECT customer,
       COALESCE(SUM(amount) FILTER (WHERE channel = 'online'), 0) AS online,
       COALESCE(SUM(amount) FILTER (WHERE channel = 'store'),  0) AS store
FROM orders GROUP BY customer ORDER BY customer;
--  customer | online | store
-- ----------+--------+-------
--  Asha     |    130 |    50
--  Ravi     |     70 |     0
```
</details>

**Q2.** Salaries are 100, 90, 90, 80. What do `RANK()` and `DENSE_RANK()` give for 80 (ordered high to low)?

<details><summary>Answer</summary>

`RANK()` = **4** (two rows share rank 2, so 3 is skipped). `DENSE_RANK()` = **3** (no gap). So "2nd highest distinct salary" questions use `DENSE_RANK`.
</details>

**Q3.** Inside one transaction you run: insert A, `SAVEPOINT s`, insert B, `ROLLBACK TO s`, insert C, `COMMIT`. Which rows are saved?

<details><summary>Answer</summary>

**A and C.** `ROLLBACK TO s` undid only B (work after the savepoint); the transaction stayed open and `COMMIT` saved A and C.
</details>

**Q4.** Why can't a Postgres `FUNCTION` run `COMMIT`, and what should you use instead?

<details><summary>Answer</summary>

A function always runs **inside the calling statement's transaction** (it might be part of a `SELECT`), so it cannot end that transaction. Use a **`PROCEDURE`** called with `CALL` (outside an explicit `BEGIN` block) — procedures may `COMMIT`/`ROLLBACK` in their body.
</details>
