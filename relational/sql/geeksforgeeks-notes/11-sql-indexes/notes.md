# SQL Indexes
> Source topics: GeeksforGeeks SQL tutorial, section 11. Notes are in my own words.

All runnable examples are written for **PostgreSQL 17**. Each ```sql block creates its own tables, so you can run any block alone in an empty database. MySQL / SQL Server forms are shown in `-- no-run` blocks.

For the theory (how a B-tree / B+ tree works, dense vs sparse, primary vs secondary index) see my DBMS notes: [Indexing and B-trees](../../../../dbms-concepts/geeksforgeeks-notes/07-indexing-b-trees/notes.md).

## ===== What is an Index =====
An **index** is an extra data structure that helps the database **find rows fast**, without reading the **whole table** (a **full table scan**).

Think of the index at the back of a book: to find "normalization" you look it up in the index and jump to page 112, instead of reading every page.

```
 table "students" (rows stored in any order)        index on name (kept sorted)
 +----+-------+                                     +-------+--------------+
 | id | name  |                                     | name  | row location |
 +----+-------+                                     +-------+--------------+
 |  7 | Ravi  |  <------------------------------    | Asha  | -> row of 3  |
 |  3 | Asha  |  <------------------------------    | Karan | -> row of 9  |
 |  9 | Karan |                                     | Neha  | -> row of 5  |
 |  5 | Neha  |                                     | Ravi  | -> row of 7  |
 +----+-------+                                     +-------+--------------+
```

Key points:
- An index is built on **one or more columns**.
- Creating an index **does not change** the table's columns or data.
- **PRIMARY KEY** and **UNIQUE** constraints **create an index automatically**.
- Indexes make reads faster, but they **cost disk space** and make **INSERT / UPDATE / DELETE slower**, because every index must also be updated.

### PRIMARY KEY and UNIQUE create indexes by themselves
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    email      TEXT UNIQUE,
    name       TEXT
);

SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'students'
ORDER BY indexname;
-- result:
--      indexname      |                                   indexdef
-- --------------------+-------------------------------------------------------------------------------
--  students_email_key | CREATE UNIQUE INDEX students_email_key ON public.students USING btree (email)
--  students_pkey      | CREATE UNIQUE INDEX students_pkey ON public.students USING btree (student_id)
```

We never wrote `CREATE INDEX`, but there are already two indexes (both **B-tree**, the default type).

## ===== Creating an Index (CREATE INDEX) =====
### Syntax
```sql
-- no-run
-- syntax template
CREATE INDEX index_name ON table_name (column1, column2, ...);
CREATE UNIQUE INDEX index_name ON table_name (column1, column2, ...);
```

| Part | Meaning |
|---|---|
| `index_name` | name of the index (common style: `idx_<table>_<column>`) |
| `table_name` | the table the index is built on |
| `column1, column2, ...` | the column(s) the index is built on |

There are three main kinds you create by hand:

| Kind | Built on | Use it when |
|---|---|---|
| **Single-column index** | one column | you often search, filter or sort by that column |
| **Multi-column (composite) index** | two or more columns | queries filter or join on those columns **together** |
| **Unique index** | one or more columns | values must **never repeat** (also speeds up lookups) |

### Single-column index
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (
    staff_id   INT PRIMARY KEY,
    name       TEXT,
    department TEXT,
    salary     INT
);
INSERT INTO staff VALUES
 (1, 'Asha', 'IT', 72000), (2, 'Ravi', 'HR', 38000),
 (3, 'Neha', 'IT', 55000), (4, 'Karan', 'Sales', 61000);

CREATE INDEX idx_staff_department ON staff (department);

-- a query that can use the index
SELECT name, salary FROM staff WHERE department = 'IT' ORDER BY name;
-- result:
--  name | salary
-- ------+--------
--  Asha |  72000
--  Neha |  55000
```

The result is the **same** with or without the index. An index changes only **speed**, never the answer.

### Multi-column (composite) index
```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (
    sale_id     INT PRIMARY KEY,
    product_id  INT,
    quantity    INT,
    customer_id INT
);
INSERT INTO sales VALUES
 (1, 101, 2, 501), (2, 102, 1, 502), (3, 101, 5, 503), (4, 103, 3, 504);

CREATE INDEX idx_sales_product ON sales (product_id);                  -- single column
CREATE INDEX idx_sales_product_qty ON sales (product_id, quantity);    -- two columns

SELECT indexname FROM pg_indexes WHERE tablename = 'sales' ORDER BY indexname;
-- result:
--        indexname
-- -----------------------
--  idx_sales_product
--  idx_sales_product_qty
--  sales_pkey
```

**Column order matters (my addition).** An index on `(product_id, quantity)` is sorted by `product_id` first, then by `quantity` inside each product (like a phone book sorted by surname, then first name). So it helps:
- `WHERE product_id = 101` (leading column) ✓
- `WHERE product_id = 101 AND quantity = 5` ✓
- `WHERE quantity = 5` alone: it **cannot jump** to the rows, because `quantity` is not the first column. This is the **leftmost-prefix rule**.

(Side note: in this example `idx_sales_product` is **redundant**, because `idx_sales_product_qty` already starts with `product_id`. In real life keep only the composite one.)

### Unique index
A unique index refuses duplicate values in the indexed column(s).

```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (sale_id INT PRIMARY KEY, product_id INT, quantity INT, customer_id INT);
INSERT INTO sales VALUES (1, 101, 2, 501), (2, 102, 1, 502);

CREATE UNIQUE INDEX idx_sales_customer_uq ON sales (customer_id);

INSERT INTO sales VALUES (3, 103, 4, 503);   -- OK: 503 is new
SELECT count(*) FROM sales;                  -- result: 3
```

```sql
-- no-run
-- continuing the block above: customer 501 already exists
INSERT INTO sales VALUES (4, 104, 1, 501);
-- ERROR:  duplicate key value violates unique constraint "idx_sales_customer_uq"
-- DETAIL:  Key (customer_id)=(501) already exists.
```

### Forcing an index: MySQL hint vs PostgreSQL
MySQL lets you **hint** which index to use:

```sql
-- no-run
-- MySQL only
CREATE INDEX idx_name ON students (name);
SELECT * FROM students USE INDEX (idx_name) WHERE name = 'Asha';
```

PostgreSQL has **no index hints**. The **planner** picks the plan by itself, using table statistics. To see what it chose, use `EXPLAIN` (next topic).

**In short:** `CREATE INDEX` makes lookups faster; `CREATE UNIQUE INDEX` also blocks duplicates; in a composite index the first column matters most.

## ===== Seeing an index at work: EXPLAIN =====
`EXPLAIN` shows the **plan**: how PostgreSQL will read the data. `(COSTS OFF)` hides the cost numbers so the output is short and stable. We need many rows, because on a tiny table PostgreSQL just reads everything (that is faster than using an index).

```sql
DROP TABLE IF EXISTS big_orders CASCADE;
CREATE TABLE big_orders (
    order_id    INT PRIMARY KEY,
    customer_id INT,
    amount      INT,
    city        TEXT
);
-- 100,000 rows; customer_id repeats every 5000 rows
INSERT INTO big_orders
SELECT g, g % 5000, (g * 7) % 1000,
       (ARRAY['Pune', 'Delhi', 'Mumbai', 'Chennai'])[1 + g % 4]
FROM generate_series(1, 100000) AS g;
ANALYZE big_orders;   -- refresh statistics for the planner

-- 1) no index on customer_id yet
EXPLAIN (COSTS OFF) SELECT * FROM big_orders WHERE customer_id = 42;
--           QUERY PLAN
-- ------------------------------
--  Seq Scan on big_orders
--    Filter: (customer_id = 42)

CREATE INDEX idx_big_orders_customer ON big_orders (customer_id);
ANALYZE big_orders;

-- 2) same query, index now exists
EXPLAIN (COSTS OFF) SELECT * FROM big_orders WHERE customer_id = 42;
--                      QUERY PLAN
-- ----------------------------------------------------
--  Bitmap Heap Scan on big_orders
--    Recheck Cond: (customer_id = 42)
--    ->  Bitmap Index Scan on idx_big_orders_customer
--          Index Cond: (customer_id = 42)

-- 3) lookup by primary key (its automatic index)
EXPLAIN (COSTS OFF) SELECT * FROM big_orders WHERE order_id = 500;
--                    QUERY PLAN
-- ------------------------------------------------
--  Index Scan using big_orders_pkey on big_orders
--    Index Cond: (order_id = 500)

-- 4) a column with no index -> still a full scan
EXPLAIN (COSTS OFF) SELECT * FROM big_orders WHERE city = 'Pune';
--            QUERY PLAN
-- ---------------------------------
--  Seq Scan on big_orders
--    Filter: (city = 'Pune'::text)
```

How to read the plan shapes:

| Plan node | Meaning |
|---|---|
| **Seq Scan** + `Filter` | reads **every row** and throws away the ones that do not match |
| **Index Scan** + `Index Cond` | walks the B-tree to the matching key, then fetches each row |
| **Bitmap Index Scan** → **Bitmap Heap Scan** | first collects **all** matching row locations from the index (a "bitmap"), then reads the table pages in **physical order**. Chosen when there are a few dozen or more matches (here 20 rows). `Recheck Cond` is a safety re-check on the page. |
| **Index Only Scan** (my addition) | all needed columns are in the index, so the table is not read at all |

(my addition) `EXPLAIN ANALYZE` actually runs the query and shows real times and row counts. It is the main tool for checking whether an index helps.

## ===== Viewing / Showing Indexes =====
Why list indexes:
- See **which indexes exist** and on which columns.
- Find **unused or duplicate** indexes to remove (better speed for writes).
- Remember: every index **speeds up reads** but **slows down writes**.

### Same thing in MySQL / SQL Server / PostgreSQL
| Database | Command |
|---|---|
| MySQL | `SHOW INDEXES FROM table_name;` (also `SHOW INDEX` / `SHOW KEYS`) |
| SQL Server | `EXEC sp_helpindex 'table_name';` |
| PostgreSQL (SQL) | `SELECT * FROM pg_indexes WHERE tablename = 'table_name';` |
| PostgreSQL (psql) | `\d table_name` (lists indexes at the bottom) or `\di` (all indexes) |

```sql
-- no-run
-- MySQL
SHOW INDEXES FROM orders;
-- columns include: Table, Non_unique, Key_name, Seq_in_index, Column_name,
--                  Cardinality, Index_type, Visible ...

-- SQL Server
EXEC sp_helpindex 'orders';
-- columns: index_name, index_description, index_keys
```

The MySQL output tells you, for each index: its **name**, which **column(s)** and in what position, whether it is **unique** (`Non_unique = 0`), the **cardinality** (estimated number of different values) and the **type** (e.g. BTREE).

### Example: an orders table with several indexes
MySQL would write `order_id INT PRIMARY KEY AUTO_INCREMENT`. In PostgreSQL we use an **identity column**.

```sql
DROP TABLE IF EXISTS shop_orders CASCADE;
CREATE TABLE shop_orders (
    order_id     INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id  INT NOT NULL,
    order_date   DATE NOT NULL,
    total_amount NUMERIC(10, 2)
);

CREATE INDEX idx_shop_orders_customer   ON shop_orders (customer_id);
CREATE UNIQUE INDEX uq_shop_orders_date ON shop_orders (order_date);
CREATE INDEX idx_shop_orders_amount     ON shop_orders (total_amount);
CREATE INDEX idx_shop_orders_cust_date  ON shop_orders (customer_id, order_date);

-- PostgreSQL way to "show indexes", with uniqueness and columns
SELECT i.relname AS index_name,
       ix.indisunique AS is_unique,
       pg_get_indexdef(ix.indexrelid) AS definition
FROM pg_index ix
JOIN pg_class i ON i.oid = ix.indexrelid
JOIN pg_class t ON t.oid = ix.indrelid
WHERE t.relname = 'shop_orders'
ORDER BY index_name;
-- result:
--         index_name         | is_unique |                                             definition
-- ---------------------------+-----------+----------------------------------------------------------------------------------------------------
--  idx_shop_orders_amount    | f         | CREATE INDEX idx_shop_orders_amount ON public.shop_orders USING btree (total_amount)
--  idx_shop_orders_cust_date | f         | CREATE INDEX idx_shop_orders_cust_date ON public.shop_orders USING btree (customer_id, order_date)
--  idx_shop_orders_customer  | f         | CREATE INDEX idx_shop_orders_customer ON public.shop_orders USING btree (customer_id)
--  shop_orders_pkey          | t         | CREATE UNIQUE INDEX shop_orders_pkey ON public.shop_orders USING btree (order_id)
--  uq_shop_orders_date       | t         | CREATE UNIQUE INDEX uq_shop_orders_date ON public.shop_orders USING btree (order_date)
```

**Invisible indexes:** MySQL 8 can mark an index `INVISIBLE`: it is still kept up to date, but the optimizer ignores it. This lets you test "what if I drop this index?" safely. PostgreSQL has **no invisible indexes**; the usual trick is to drop it inside a transaction and roll back. (my addition)

```sql
-- no-run
-- MySQL 8 only
CREATE INDEX idx_amount ON orders (total_amount) INVISIBLE;
ALTER TABLE orders ALTER INDEX idx_amount VISIBLE;
```

(my addition) To find **unused** indexes in PostgreSQL: `SELECT indexrelname, idx_scan FROM pg_stat_user_indexes WHERE idx_scan = 0;`

## ===== Unique Index =====
A **unique index** makes sure no two rows have the same value (or the same **combination** of values) in the indexed columns. It protects **data integrity** and, like any index, also makes lookups faster.

```sql
-- no-run
CREATE UNIQUE INDEX index_name ON table_name (column1, column2, ..., columnN);
```

### Example 1 and 2: unique on one column, and on a combination
```sql
DROP TABLE IF EXISTS people CASCADE;
CREATE TABLE people (
    person_id INT PRIMARY KEY,
    name      TEXT,
    age       INT,
    city      TEXT,
    salary    INT
);
INSERT INTO people VALUES
 (1, 'Asha',  24, 'Pune',   50000),
 (2, 'Ravi',  31, 'Delhi',  42000),
 (3, 'Neha',  27, 'Mumbai', 50000),
 (4, 'Karan', 29, 'Jaipur', 61000);

-- 1) one column: no two people with the same name
CREATE UNIQUE INDEX uq_people_name ON people (name);

-- 2) a combination: the PAIR (city, age) must be unique;
--    the same city alone may repeat, the same age alone may repeat
CREATE UNIQUE INDEX uq_people_city_age ON people (city, age);

INSERT INTO people VALUES (5, 'Pooja', 24, 'Delhi', 47000);  -- OK: (Delhi, 24) is a new pair
SELECT count(*) FROM people;   -- result: 5
```

### Example 3: you cannot build a unique index on a column that already has duplicates
Asha and Neha both earn 50000, so this fails:

```sql
-- no-run
CREATE UNIQUE INDEX uq_people_salary ON people (salary);
-- ERROR:  could not create unique index "uq_people_salary"
-- DETAIL:  Key (salary)=(50000) is duplicated.
```

Fix the data first, then create the index.

### Example 4: check the indexes
```sql
DROP TABLE IF EXISTS people CASCADE;
CREATE TABLE people (person_id INT PRIMARY KEY, name TEXT, age INT, city TEXT, salary INT);
CREATE UNIQUE INDEX uq_people_name ON people (name);
CREATE UNIQUE INDEX uq_people_city_age ON people (city, age);

SELECT indexname, indexdef FROM pg_indexes
WHERE tablename = 'people' ORDER BY indexname;
-- result:
--      indexname      |                                    indexdef
-- --------------------+---------------------------------------------------------------------------------
--  people_pkey        | CREATE UNIQUE INDEX people_pkey ON public.people USING btree (person_id)
--  uq_people_city_age | CREATE UNIQUE INDEX uq_people_city_age ON public.people USING btree (city, age)
--  uq_people_name     | CREATE UNIQUE INDEX uq_people_name ON public.people USING btree (name)
```

(MySQL: `SHOW INDEX FROM people;`)

### Example 5: an UPDATE that would create a duplicate is also rejected
```sql
-- no-run
-- table people, with a unique index on city
CREATE UNIQUE INDEX uq_people_city ON people (city);
UPDATE people SET city = 'Delhi' WHERE city = 'Mumbai';
-- ERROR:  duplicate key value violates unique constraint "uq_people_city"
-- DETAIL:  Key (city)=(Delhi) already exists.
```

A unique index checks **every** write: INSERT and UPDATE.

### NULLs and unique indexes (my addition)
By default, PostgreSQL treats every NULL as **different**, so many rows can have NULL in a unique column. From PostgreSQL 15 you can say `NULLS NOT DISTINCT` to allow only one NULL.

```sql
DROP TABLE IF EXISTS contacts CASCADE;
CREATE TABLE contacts (id INT PRIMARY KEY, phone TEXT);
CREATE UNIQUE INDEX uq_contacts_phone ON contacts (phone);

INSERT INTO contacts VALUES (1, NULL), (2, NULL), (3, '98765');   -- two NULLs are fine
SELECT count(*) FROM contacts WHERE phone IS NULL;                 -- result: 2

DROP INDEX uq_contacts_phone;
DELETE FROM contacts WHERE id = 2;
CREATE UNIQUE INDEX uq_contacts_phone ON contacts (phone) NULLS NOT DISTINCT;
-- now a second NULL is rejected:
-- INSERT INTO contacts VALUES (2, NULL);
-- ERROR:  duplicate key value violates unique constraint "uq_contacts_phone"
-- DETAIL:  Key (phone)=(null) already exists.
```

### UNIQUE constraint vs unique index (my addition)
| | `UNIQUE` constraint | `CREATE UNIQUE INDEX` |
|---|---|---|
| Written in | `CREATE TABLE` / `ALTER TABLE ... ADD CONSTRAINT` | separate statement |
| Index created? | yes, automatically | yes, it *is* the index |
| Can be a foreign key target | yes | yes (if on plain columns, no WHERE) |
| Partial (`WHERE`) or expression (`lower(email)`) | no | yes |

Rule of thumb: use a **constraint** to express a business rule; use a **unique index** when you need extras like `WHERE` or expressions.

## ===== Dropping an Index (DROP INDEX) =====
Indexes make reads faster but **every INSERT/UPDATE/DELETE must update them**, and they take disk space. If an index is not used, **drop it**.

Key points:
1. Dropping unused indexes saves **storage** and **write time**.
2. An index that belongs to a **PRIMARY KEY or UNIQUE constraint** cannot be dropped directly; drop the **constraint** instead.
3. `IF EXISTS` avoids an error when the index is not there.

### Same thing in MySQL / SQL Server / PostgreSQL
| Database | Drop an index |
|---|---|
| SQL Server | `DROP INDEX index_name ON table_name;` |
| MySQL | `DROP INDEX index_name ON table_name;` or `ALTER TABLE t DROP INDEX index_name;` |
| PostgreSQL | `DROP INDEX index_name;` (no `ON table`, index names are unique per schema) |
| Oracle (my addition) | `DROP INDEX index_name;` |

```sql
-- no-run
-- SQL Server / MySQL
DROP INDEX idx_sales_product_qty ON sales;
```

### Example (PostgreSQL)
```sql
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (
    emp_id   INT,
    emp_name VARCHAR(20),
    age      INT,
    dob      DATE,
    salary   NUMERIC(7, 2)
);

-- step 1: create an index on two columns
CREATE INDEX idx_emp_id_name ON employee (emp_id, emp_name);
SELECT count(*) FROM pg_indexes WHERE tablename = 'employee';   -- result: 1

-- step 2: drop it (IF EXISTS = no error if it is already gone)
DROP INDEX IF EXISTS idx_emp_id_name;
DROP INDEX IF EXISTS idx_emp_id_name;   -- second time: only a NOTICE, not an error
-- NOTICE:  index "idx_emp_id_name" does not exist, skipping

-- step 3: verify
SELECT count(*) FROM pg_indexes WHERE tablename = 'employee';   -- result: 0
```

### Dropping the index of a PRIMARY KEY
```sql
-- no-run
DROP INDEX students_pkey;
-- ERROR:  cannot drop index students_pkey because constraint students_pkey on table students requires it
-- HINT:  You can drop constraint students_pkey on table students instead.
```

```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id INT PRIMARY KEY, name TEXT);

ALTER TABLE students DROP CONSTRAINT students_pkey;   -- this also removes the index
SELECT count(*) FROM pg_indexes WHERE tablename = 'students';   -- result: 0
```

(my addition) On a busy production table use `DROP INDEX CONCURRENTLY name;` (and `CREATE INDEX CONCURRENTLY`) so normal reads/writes are not blocked. It cannot run inside a transaction block.

## ===== Altering, Rebuilding and Renaming an Index =====
### Rebuild
Over time (many updates and deletes) an index can get **bloated / fragmented**. Rebuilding makes a fresh, compact copy. Table data is not changed.

| Database | Rebuild |
|---|---|
| SQL Server | `ALTER INDEX index_name ON table_name REBUILD;` (or `REORGANIZE`, lighter) |
| MySQL | `OPTIMIZE TABLE table_name;` (rebuilds table and its indexes) |
| PostgreSQL | `REINDEX INDEX index_name;` / `REINDEX TABLE table_name;` |

### Rename
The source says plain SQL has no standard rename for indexes, so SQL Server uses `sp_rename`. Other databases do have commands:

| Database | Rename |
|---|---|
| SQL Server | `EXEC sp_rename 'table.old_index', 'new_index', 'INDEX';` |
| MySQL | `ALTER TABLE t RENAME INDEX old_index TO new_index;` |
| PostgreSQL | `ALTER INDEX old_index RENAME TO new_index;` |

```sql
-- no-run
-- SQL Server only
ALTER INDEX idx_sales_product ON sales REBUILD;
EXEC sp_rename 'sales.idx_sales_product_qty', 'idx_prod_qty', 'INDEX';
```

```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (sale_id INT PRIMARY KEY, product_id INT, quantity INT);
INSERT INTO sales VALUES (1, 101, 2), (2, 102, 1);
CREATE INDEX idx_sales_product_qty ON sales (product_id, quantity);

REINDEX INDEX idx_sales_product_qty;                       -- rebuild
ALTER INDEX idx_sales_product_qty RENAME TO idx_prod_qty;  -- rename

SELECT indexname FROM pg_indexes WHERE tablename = 'sales' ORDER BY indexname;
-- result:
--   indexname
-- --------------
--  idx_prod_qty
--  sales_pkey
```

## ===== Clustered and Non-Clustered Indexes =====
These words come from **SQL Server** (and MySQL InnoDB). They describe **where the real rows live**.

### Clustered index
- The table rows are **physically stored in the order** of the index key. The index **is** the table: its leaf level holds the full rows.
- So a table can have **only one** clustered index (rows can be sorted only one way).
- It makes sense when the data can be kept in **sorted order** and the key is **unique** (e.g. an id).
- In SQL Server, a **PRIMARY KEY creates a clustered index by default**. Example: a `student` table with `roll_no` as primary key is stored sorted by `roll_no`.

```
 Clustered index on roll_no (SQL Server)

                [ 1 .. 50 | 51 .. 100 ]           <- root / upper levels (keys only)
                 /                    \
   leaf pages = the actual rows, in roll_no order
   +--------------------------+   +-----------------------------+
   | 1  Asha   Pune   ...     |   | 51  Karan  Jaipur  ...      |
   | 2  Ravi   Delhi  ...     |   | 52  Neha   Mumbai  ...      |
   | ...                      |   | ...                         |
   +--------------------------+   +-----------------------------+
```

### Non-clustered index
- Stored **separately** from the table.
- Holds a **copy of the indexed column(s)** plus a **pointer** (row locator) to the real row.
- A table can have **many** non-clustered indexes.

```
 Non-clustered index on name                 table rows (stored by roll_no)
 (sorted by name)
 +-------+--------------+                    +-----+---------+-------+--------+
 | name  | pointer      |                    | row | roll_no | name  | city   |
 +-------+--------------+                    +-----+---------+-------+--------+
 | Asha  | -> row A     |                    |  A  |    1    | Asha  | Pune   |
 | Karan | -> row C     |                    |  B  |    2    | Ravi  | Delhi  |
 | Neha  | -> row D     |                    |  C  |   51    | Karan | Jaipur |
 | Ravi  | -> row B     |                    |  D  |   52    | Neha  | Mumbai |
 +-------+--------------+                    +-----+---------+-------+--------+
 Find "Neha": search the small sorted index -> pointer D -> read row D.
```

```sql
-- no-run
-- SQL Server only
CREATE CLUSTERED INDEX cix_student_roll ON student (roll_no);
CREATE NONCLUSTERED INDEX nix_student_name ON student (name ASC);
```

### Clustered vs non-clustered
| Clustered index | Non-clustered index |
|---|---|
| Rows are stored in index order | Separate structure; rows stay where they are |
| **Only one** per table | **Many** per table |
| Leaf level = the **actual rows** | Leaf level = **key + pointer** to the row |
| Best for **range** queries and **ORDER BY** on the key | Best for lookups on **other (non-key) columns**, filters, joins |
| No extra copy of the data (less extra storage) | Needs **extra storage** for its own structure |
| Big (it holds all the data) | Usually small (only key columns + pointers) |
| Reading a row: one tree walk | Reading a row: tree walk **+ a jump** to the table (a "lookup"), unless all columns are in the index |

### What about PostgreSQL? (my addition)
- PostgreSQL stores tables as a **heap** (rows in no particular order). **Every** index, including the primary key, is like a **non-clustered** index: key + pointer (the row's `ctid`).
- There is a `CLUSTER` command that **reorders the table once** by an index. New rows are **not** kept in order afterwards, so you must run it again later.
- MySQL **InnoDB** always clusters the table by its primary key; secondary indexes store the **primary key value** as the pointer.

```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (roll_no INT PRIMARY KEY, name TEXT, city TEXT);
INSERT INTO student VALUES (3, 'Neha', 'Mumbai'), (1, 'Asha', 'Pune'), (2, 'Ravi', 'Delhi');

CREATE INDEX idx_student_name ON student (name);   -- a normal (non-clustered-style) index
CLUSTER student USING student_pkey;                -- one-time physical reorder by roll_no

SELECT ctid, roll_no, name FROM student;           -- ctid = physical location (page, slot)
-- result:
--  ctid  | roll_no | name
-- -------+---------+------
--  (0,1) |       1 | Asha
--  (0,2) |       2 | Ravi
--  (0,3) |       3 | Neha
```

## ===== When to Add an Index (and When Not To) =====
Good candidates:
- Columns in **WHERE** filters that return **few rows** out of many.
- Columns used in **JOIN** conditions (especially **foreign keys**; PostgreSQL does **not** index FKs automatically (my addition)).
- Columns used in **ORDER BY** / **GROUP BY** on big tables.
- Columns that must be **unique** (unique index).

Avoid or think twice (my addition):
- **Small tables**: a full scan is already fast.
- Columns with **very few distinct values** (e.g. `gender`, `is_active`) on their own: the index rarely helps.
- Tables with **heavy writes** and few reads: every index slows each write.
- **Duplicate / overlapping** indexes, e.g. `(a)` when `(a, b)` already exists.
- Queries that wrap the column in a function, like `WHERE lower(email) = ...`, will **not** use a plain index on `email`; use an **expression index** `CREATE INDEX ... ON users (lower(email));`.

**In short:** index what you search by; drop what nobody uses.

## ===== Practice questions =====
1. A table `orders` has an index on `(customer_id, order_date)`. Which of these can use it to jump straight to the rows: (a) `WHERE customer_id = 7`, (b) `WHERE order_date = '2026-01-01'`, (c) `WHERE customer_id = 7 AND order_date > '2026-01-01'`?
<details><summary>Answer</summary>

(a) and (c). Both filter on the **leading column** `customer_id`. (b) skips the first column, so the B-tree cannot jump to the matching keys (leftmost-prefix rule). You would need a separate index on `order_date`.
</details>

2. Write the PostgreSQL commands to (i) list all indexes of table `sales`, (ii) rename index `idx_a` to `idx_b`, (iii) remove it without an error if it does not exist.
<details><summary>Answer</summary>

(i) `SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'sales';` (or `\d sales` in psql)
(ii) `ALTER INDEX idx_a RENAME TO idx_b;`
(iii) `DROP INDEX IF EXISTS idx_b;`
</details>

3. Why can a table have only one clustered index but many non-clustered ones?
<details><summary>Answer</summary>

A clustered index decides the **physical order of the rows**, and rows can be stored in only one order. Non-clustered indexes are separate structures (key + pointer), so you can build as many as you like.
</details>

4. `CREATE UNIQUE INDEX uq ON people (salary);` fails. What is the likely reason, and how do you fix it?
<details><summary>Answer</summary>

The column already has **duplicate values** (error: *could not create unique index ... Key (salary)=(...) is duplicated*). Find them with `SELECT salary, count(*) FROM people GROUP BY salary HAVING count(*) > 1;`, clean the data, then create the index. (Or the column should simply not be unique.)
</details>

### One line to remember
An index is a sorted shortcut (usually a B-tree) to your rows: it makes reads fast and writes slower; PK/UNIQUE create one automatically, `EXPLAIN` shows if it is used, and in SQL Server only one index can be clustered.
