# Indexes
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 13. Notes are in my own words.

## ===== What an index is (quick start) =====
An **index** is a separate, sorted structure that Postgres keeps **next to a table**. It stores the values of one or more columns plus a pointer to the row where each value lives. With it, Postgres can **jump** to the rows it needs instead of reading the whole table.

Think of the index at the back of a book: you look up "trigger", it says "page 212", you go straight there.

```
Table "customers" (heap, rows in insert order)      Index on customer_name (sorted)
+-----+-----------+--------+                         +-----------+---------+
| ctid| name      | city   |                         | name      | pointer |
+-----+-----------+--------+                         +-----------+---------+
|(0,1)| Ravi      | Pune   |  <-------------------+  | Asha      | (0,3)   |
|(0,2)| Neha      | Delhi  |  <---------------+   |  | Karan     | (0,4)   |
|(0,3)| Asha      | Mumbai |  <-----------+   |   +--| Ravi      | (0,1)   |
|(0,4)| Karan     | Jaipur |              |   +------| Neha      | (0,2)   |
+-----+-----------+--------+              +----------| ...       |         |
                                                     +-----------+---------+
```
(`ctid` is the physical address of a row: page number, item number.)

### Cost of an index (the trade-off)
| Good | Bad |
|---|---|
| Fast `WHERE`, `JOIN`, `ORDER BY` on the indexed columns | Takes **disk space** |
| Can enforce **uniqueness** | Every `INSERT`, `UPDATE`, `DELETE` must **also update the index** (slower writes) |
| Can answer some queries from the index alone | Unused indexes are pure cost |

### How to read a plan: `EXPLAIN` (my addition)
`EXPLAIN` shows the **plan** Postgres picked, without running the query. `EXPLAIN (COSTS OFF)` hides the cost numbers so the plan shape is easy to read. `EXPLAIN ANALYZE` really runs the query and adds real row counts.

| Plan node | What it means |
|---|---|
| **Seq Scan** | Reads **every row** of the table and filters. No index used. |
| **Index Scan** | Walks the index, then fetches each matching row from the table. Good for **few rows**. |
| **Index Only Scan** | Gets everything from the index, **does not touch the table** (needs the visibility map to be up to date; `VACUUM` sets it). |
| **Bitmap Index Scan + Bitmap Heap Scan** | First collects all matching row addresses from the index into a bitmap, then reads the table pages **in physical order**. Good for a **medium** number of rows. `Recheck Cond` is the condition re-checked on the table rows. |
| **Index Scan Backward** | Same index, read from the end (used for `ORDER BY ... DESC`). |

Two rules for these notes:
1. Always run **`ANALYZE`** (or `VACUUM ANALYZE`) after loading data, so the planner has fresh statistics and the plan is stable.
2. On a tiny table Postgres will **prefer a Seq Scan** even when an index exists, because reading 1 page is cheaper than using an index. That is why the examples use `generate_series` to make 100,000+ rows.

### psql commands for indexes (my addition)
```bash
psql -d mydb -c '\di'                 # list all indexes in the current database
psql -d mydb -c '\di+'                # same, plus size
psql -d mydb -c '\d customers'        # table details; the "Indexes:" part lists its indexes
psql -d mydb -c '\di idx_customer*'   # indexes whose NAME matches the pattern
```
The same information is in the **`pg_indexes`** view (one row per index, with its full `CREATE INDEX` text in `indexdef`).

**In short:** an index is a sorted side-structure that trades disk space and write speed for faster reads. `EXPLAIN` tells you if it is used.

## ===== CREATE INDEX =====
**`CREATE INDEX`** builds an index on one or more columns of a table. Use it on columns that appear often in **`WHERE`**, **`JOIN ... ON`** and **`ORDER BY`**.

Why we create indexes:
- Queries run faster, because rows are found without scanning the whole table.
- Searches on **frequently filtered columns** become cheap.
- **Sorting** and **joins** on the indexed columns get faster too.

### Syntax
```sql
-- no-run
CREATE INDEX index_name ON table_name (column_name);
```
- `index_name` – your name for the index (a common habit: `idx_<table>_<column>`).
- `table_name` – the table to index.
- `column_name` – the column (or a comma-separated list of columns) to index.

Full syntax with the common options (my addition):
```sql
-- no-run
CREATE [UNIQUE] INDEX [CONCURRENTLY] [IF NOT EXISTS] index_name
    ON table_name [USING method]                 -- btree (default), hash, gin, gist, brin, spgist
    (column_or_expression [ASC | DESC] [NULLS FIRST | NULLS LAST], ...)
    [INCLUDE (extra_column, ...)]                -- covering index
    [WHERE condition];                           -- partial index
```

### Working: sample table
My own `customers` table with 100,000 rows made by `generate_series`.

#### Example 1: index on a single column
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (
  customer_id   int PRIMARY KEY,
  customer_name text NOT NULL,
  city          text NOT NULL,
  email         text NOT NULL
);
INSERT INTO customers
SELECT g,
       'cust_' || g,
       (ARRAY['Pune','Delhi','Mumbai','Jaipur','Indore'])[1 + g % 5],
       'cust_' || g || '@mail.com'
FROM generate_series(1, 100000) AS g;
ANALYZE customers;

-- Before the index:
EXPLAIN (COSTS OFF) SELECT * FROM customers WHERE customer_name = 'cust_4242';
--  Seq Scan on customers
--    Filter: (customer_name = 'cust_4242'::text)

CREATE INDEX idx_customer_name ON customers (customer_name);
ANALYZE customers;

-- After the index:
EXPLAIN (COSTS OFF) SELECT * FROM customers WHERE customer_name = 'cust_4242';
--  Index Scan using idx_customer_name on customers
--    Index Cond: (customer_name = 'cust_4242'::text)

SELECT * FROM customers WHERE customer_name = 'cust_4242';
--  customer_id | customer_name |  city  |       email
-- -------------+---------------+--------+--------------------
--         4242 | cust_4242     | Mumbai | cust_4242@mail.com
```
Plan shape: before = **Seq Scan** with a `Filter` (reads all 100,000 rows). After = **Index Scan** with an `Index Cond` (goes straight to the one row).

#### Example 2: index on multiple columns
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (
  customer_id   int PRIMARY KEY,
  customer_name text NOT NULL,
  city          text NOT NULL,
  email         text NOT NULL
);
INSERT INTO customers
SELECT g, 'cust_' || g,
       (ARRAY['Pune','Delhi','Mumbai','Jaipur','Indore'])[1 + g % 5],
       'cust_' || g || '@mail.com'
FROM generate_series(1, 100000) AS g;

CREATE INDEX idx_city_email ON customers (city, email);
ANALYZE customers;

EXPLAIN (COSTS OFF)
SELECT * FROM customers WHERE city = 'Pune' AND email = 'cust_5@mail.com';
--  Index Scan using idx_city_email on customers
--    Index Cond: ((city = 'Pune'::text) AND (email = 'cust_5@mail.com'::text))

SELECT indexname, indexdef FROM pg_indexes
WHERE tablename = 'customers' ORDER BY indexname;
--    indexname    |                                 indexdef
-- ----------------+---------------------------------------------------------------------------
--  customers_pkey | CREATE UNIQUE INDEX customers_pkey ON public.customers USING btree (customer_id)
--  idx_city_email | CREATE INDEX idx_city_email ON public.customers USING btree (city, email)
```
Notice two things:
- `customers_pkey` exists even though we never created it. **A `PRIMARY KEY` or `UNIQUE` constraint automatically creates a unique B-tree index** (my addition).
- The default method is **`btree`** (`USING btree` is added for you).

More on multi-column indexes in the "Multicolumn indexes" topic below.

### Options you will use (my addition)
```sql
DROP TABLE IF EXISTS tickets CASCADE;
CREATE TABLE tickets (ticket_id int PRIMARY KEY, raised_on date, priority int);
INSERT INTO tickets
SELECT g, date '2026-01-01' + (g % 365), CASE WHEN g % 10 = 0 THEN NULL ELSE g % 5 END
FROM generate_series(1, 50000) AS g;

-- IF NOT EXISTS: no error if the name is already taken (just a NOTICE)
CREATE INDEX IF NOT EXISTS idx_tickets_raised ON tickets (raised_on DESC);
CREATE INDEX IF NOT EXISTS idx_tickets_raised ON tickets (raised_on DESC);
-- NOTICE:  relation "idx_tickets_raised" already exists, skipping

-- DESC + NULLS LAST: matches "newest first, unknown priority at the end"
CREATE INDEX idx_tickets_prio ON tickets (priority DESC NULLS LAST);
VACUUM ANALYZE tickets;

EXPLAIN (COSTS OFF) SELECT ticket_id FROM tickets ORDER BY raised_on DESC LIMIT 5;
--  Limit
--    ->  Index Scan using idx_tickets_raised on tickets

EXPLAIN (COSTS OFF) SELECT ticket_id FROM tickets ORDER BY priority DESC NULLS LAST LIMIT 5;
--  Limit
--    ->  Index Scan using idx_tickets_prio on tickets
```
A plain ascending B-tree can also be read **backward**, so `DESC` in the index matters mostly when you mix directions (`ORDER BY a ASC, b DESC`) or want a non-default NULL position.

**One line to remember:** `CREATE INDEX name ON table (cols)` — B-tree by default; check with `EXPLAIN` that the planner actually uses it.

See also: [SQL indexes notes](../../../sql/geeksforgeeks-notes/11-sql-indexes/notes.md)

## ===== DROP INDEX =====
**`DROP INDEX`** removes an index. The table and its data are **not touched**; only the side-structure goes away.

Why drop an index:
- It **frees the disk space** the index used.
- Postgres no longer has to **maintain** it on every `INSERT`/`UPDATE`/`DELETE`.
- So **writes get faster** when the index was not helping any query.

### Syntax
```sql
-- no-run
DROP INDEX index_name;
```
Full syntax (my addition):
```sql
-- no-run
DROP INDEX [CONCURRENTLY] [IF EXISTS] index_name [, ...] [CASCADE | RESTRICT];
```
| Option | Meaning |
|---|---|
| `IF EXISTS` | No error if the index is missing, only a NOTICE |
| `CONCURRENTLY` | Drop without blocking reads/writes on the table (my addition, see below) |
| `CASCADE` | Also drop objects that depend on the index (rare) |
| `RESTRICT` | Refuse if anything depends on it (the default) |

### Working: sample table
```sql
DROP TABLE IF EXISTS classes CASCADE;
CREATE TABLE classes (
  class_id   int PRIMARY KEY,
  subject    text NOT NULL,
  instructor text NOT NULL
);
INSERT INTO classes
SELECT g, 'subject_' || (g % 40),
       (ARRAY['Asha','Ravi','Neha','Karan'])[1 + g % 4]
FROM generate_series(1, 20000) AS g;

-- Example 1: create an index on instructor
CREATE INDEX idx_instructor ON classes (instructor);

SELECT indexname FROM pg_indexes WHERE tablename = 'classes' ORDER BY indexname;
--    indexname
-- ----------------
--  classes_pkey
--  idx_instructor

-- Example 2: drop it
DROP INDEX idx_instructor;

SELECT indexname FROM pg_indexes WHERE tablename = 'classes' ORDER BY indexname;
--   indexname
-- --------------
--  classes_pkey

-- Example 3: drop only if it exists (it is already gone, so just a notice)
DROP INDEX IF EXISTS idx_instructor;
-- NOTICE:  index "idx_instructor" does not exist, skipping
```
Without `IF EXISTS` the last statement fails:
```sql
-- no-run
DROP INDEX idx_instructor;
-- ERROR:  index "idx_instructor" does not exist
```

### You cannot drop an index that belongs to a constraint (my addition)
The index behind a `PRIMARY KEY` or `UNIQUE` constraint is owned by that constraint. Drop the **constraint** instead.
```sql
-- no-run
DROP INDEX classes_pkey;
-- ERROR:  cannot drop index classes_pkey because constraint classes_pkey on table classes requires it
-- HINT:  You can drop constraint classes_pkey on table classes instead.

ALTER TABLE classes DROP CONSTRAINT classes_pkey;   -- this removes the index too
```

### DROP INDEX CONCURRENTLY (my addition)
A normal `DROP INDEX` takes an **ACCESS EXCLUSIVE** lock on the table for a moment, which blocks every query on it. `DROP INDEX CONCURRENTLY` waits for running transactions to finish and never blocks others.
Limits: only **one** index name, **no `CASCADE`**, and it **cannot run inside a transaction block** (`BEGIN ... COMMIT`).
```sql
DROP TABLE IF EXISTS classes CASCADE;
CREATE TABLE classes (class_id int PRIMARY KEY, instructor text);
CREATE INDEX idx_instructor ON classes (instructor);
DROP INDEX CONCURRENTLY IF EXISTS idx_instructor;
SELECT count(*) AS indexes_left FROM pg_indexes WHERE tablename = 'classes';
--  indexes_left
-- --------------
--             1
```

**One line to remember:** `DROP INDEX [CONCURRENTLY] [IF EXISTS] name` removes only the index; constraint indexes go with `ALTER TABLE ... DROP CONSTRAINT`.

## ===== UNIQUE Index =====
A **UNIQUE index** makes sure no two rows have the **same value** in the indexed column (or the **same combination** of values when several columns are listed).

Key points:
- It **blocks duplicate values**.
- It protects **data integrity**, and because it is a normal B-tree, it **also speeds up lookups** on that column.
- It can be on **one column** or **many columns**.

### Syntax
```sql
-- no-run
CREATE UNIQUE INDEX index_name ON table_name (column_name [, ...]);
```

### Working: sample table and examples
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
  employee_id int PRIMARY KEY,
  full_name   text NOT NULL,
  department  text NOT NULL,
  email       text
);
INSERT INTO employees VALUES
  (101, 'Asha Rao',    'HR',    'asha@corp.in'),
  (102, 'Ravi Kumar',  'IT',    'ravi@corp.in'),
  (103, 'Neha Singh',  'Sales', 'neha@corp.in'),
  (104, 'Karan Mehta', 'IT',    'karan@corp.in');

-- Example 1: unique index on one column
CREATE UNIQUE INDEX idx_email ON employees (email);

-- Example 2: unique index on two columns (the PAIR must be unique)
CREATE UNIQUE INDEX idx_department_email ON employees (department, email);

SELECT indexname, indexdef FROM pg_indexes
WHERE tablename = 'employees' ORDER BY indexname;
--       indexname       |                                       indexdef
-- ----------------------+--------------------------------------------------------------------------------------
--  employees_pkey       | CREATE UNIQUE INDEX employees_pkey ON public.employees USING btree (employee_id)
--  idx_department_email | CREATE UNIQUE INDEX idx_department_email ON public.employees USING btree (department, email)
--  idx_email            | CREATE UNIQUE INDEX idx_email ON public.employees USING btree (email)
```
How the two-column rule works: `('IT', 'x@corp.in')` and `('HR', 'x@corp.in')` are **different pairs**, so `idx_department_email` alone would allow both. Only the **same pair twice** is rejected. (Here `idx_email` is stricter and would already reject the second one.)

#### Example 3: inserting a duplicate
```sql
-- no-run
INSERT INTO employees VALUES (105, 'Divya Shah', 'HR', 'ravi@corp.in');
-- ERROR:  duplicate key value violates unique constraint "idx_email"
-- DETAIL:  Key (email)=(ravi@corp.in) already exists.
```
The same check, runnable, catching the error inside a `DO` block (my addition):
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (employee_id int PRIMARY KEY, email text);
CREATE UNIQUE INDEX idx_email ON employees (email);
INSERT INTO employees VALUES (101, 'ravi@corp.in');
DO $$
BEGIN
  INSERT INTO employees VALUES (105, 'ravi@corp.in');
EXCEPTION WHEN unique_violation THEN
  RAISE NOTICE 'blocked: %', SQLERRM;
END $$;
-- NOTICE:  blocked: duplicate key value violates unique constraint "idx_email"
SELECT count(*) FROM employees;
--  count
-- -------
--      1
```

### NULLs in a unique index (my addition)
By default **NULL is not equal to NULL**, so a unique index allows **many NULLs**. Since PostgreSQL 15 you can say **`NULLS NOT DISTINCT`** to allow only one NULL.
```sql
DROP TABLE IF EXISTS phones CASCADE;
CREATE TABLE phones (id int, phone text);
CREATE UNIQUE INDEX idx_phone ON phones (phone);
INSERT INTO phones VALUES (1, NULL), (2, NULL), (3, NULL);   -- all accepted
SELECT count(*) AS null_phones FROM phones WHERE phone IS NULL;
--  null_phones
-- -------------
--            3

DROP INDEX idx_phone;
DELETE FROM phones WHERE id > 1;
CREATE UNIQUE INDEX idx_phone_strict ON phones (phone) NULLS NOT DISTINCT;
INSERT INTO phones VALUES (2, NULL) ON CONFLICT DO NOTHING;   -- second NULL is now a conflict
SELECT count(*) AS null_phones FROM phones WHERE phone IS NULL;
--  null_phones
-- -------------
--            1
```

### UNIQUE constraint vs UNIQUE index (my addition)
| | `UNIQUE` constraint | `CREATE UNIQUE INDEX` |
|---|---|---|
| How | `ALTER TABLE t ADD CONSTRAINT c UNIQUE (col)` | `CREATE UNIQUE INDEX i ON t (col)` |
| Under the hood | Creates a unique B-tree index | Is the unique B-tree index |
| Can be a target of a **foreign key** | Yes | Yes (a full, non-partial one) |
| Can be **partial** (`WHERE`) or on an **expression** | No | **Yes** |
| Shows in `\d` as | `UNIQUE CONSTRAINT` | plain `UNIQUE` index |

Rule of thumb: use a **constraint** for business rules ("email must be unique"); use a **unique index** when you need `WHERE` or an expression (e.g. unique `lower(email)`).

**One line to remember:** a UNIQUE index rejects duplicate values (or duplicate combinations), but lets multiple NULLs in unless you say `NULLS NOT DISTINCT`.

## ===== Multicolumn Indexes =====
A **multicolumn (composite) index** is one index on **two or more columns**. It helps queries that filter, join or sort on those columns **together**.

Benefits:
- Faster filtering and sorting when the columns are used together.
- Better plans for `WHERE`, `JOIN` and `ORDER BY` that use the columns.
- Less execution time for column combinations you query often.

### Syntax
```sql
-- no-run
CREATE INDEX index_name ON table_name (column_1, column_2, ...);
```
A B-tree index can have **up to 32 key columns** (my addition).

### Working: how a composite index is sorted
The index is sorted by `column_1` first; **inside** each value of `column_1`, by `column_2`, and so on. Like a phone book sorted by surname, then first name.
```
Index (department, salary)
  Finance | 30001  -> row
  Finance | 30009  -> row
  ...
  HR      | 30005  -> row
  HR      | 30013  -> row
  ...
  IT      | 99986  -> row
  IT      | 99994  -> row
```

### Examples
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
  employee_id int PRIMARY KEY,
  full_name   text NOT NULL,
  department  text NOT NULL,
  city        text NOT NULL,
  salary      int  NOT NULL
);
INSERT INTO employees
SELECT g, 'emp_' || g,
       (ARRAY['HR','Sales','IT','Finance','Support','Legal','Ops','Admin'])[1 + g % 8],
       (ARRAY['Pune','Delhi','Mumbai','Jaipur'])[1 + g % 4],
       30000 + (g * 37) % 70000
FROM generate_series(1, 100000) AS g;

-- Example 1: create a two-column index
CREATE INDEX idx_department_salary ON employees (department, salary);
VACUUM ANALYZE employees;

-- Example 2: query that filters on both columns
EXPLAIN (COSTS OFF)
SELECT employee_id, full_name FROM employees
WHERE department = 'HR' AND salary > 99000;
--  Bitmap Heap Scan on employees
--    Recheck Cond: ((department = 'HR'::text) AND (salary > 99000))
--    ->  Bitmap Index Scan on idx_department_salary
--          Index Cond: ((department = 'HR'::text) AND (salary > 99000))

SELECT count(*) FROM employees WHERE department = 'HR' AND salary > 99000;
--  count
-- -------
--    172
```
Plan shape: both conditions are in the **Index Cond**, so the index narrows straight to `HR` rows with salary above 99000 (172 rows). That is a medium-sized set, so Postgres uses a **bitmap** scan.

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
  employee_id int PRIMARY KEY,
  full_name   text NOT NULL,
  department  text NOT NULL,
  city        text NOT NULL,
  salary      int  NOT NULL
);
INSERT INTO employees
SELECT g, 'emp_' || g,
       (ARRAY['HR','Sales','IT','Finance','Support','Legal','Ops','Admin'])[1 + g % 8],
       (ARRAY['Pune','Delhi','Mumbai','Jaipur'])[1 + g % 4],
       30000 + (g * 37) % 70000
FROM generate_series(1, 100000) AS g;

-- Example 3: a three-column index
CREATE INDEX idx_department_salary_city ON employees (department, salary, city);
VACUUM ANALYZE employees;

EXPLAIN (COSTS OFF)
SELECT employee_id FROM employees
WHERE department = 'HR' AND salary = 99001 AND city = 'Delhi';
--  Index Scan using idx_department_salary_city on employees
--    Index Cond: ((department = 'HR'::text) AND (salary = 99001) AND (city = 'Delhi'::text))
```

### The leftmost-prefix rule (my addition)
A composite B-tree index is most useful when the query uses the **leading (leftmost) columns**. For an index on `(department, salary)`:

| Query uses | Can the index help? | Why |
|---|---|---|
| `department` and `salary` | **Yes, best** | Both columns narrow the search |
| `department` only | **Yes** | It is the leading column |
| `salary` only | **Usually no** (in Postgres 17) | Salaries are scattered across all departments in the index |
| `ORDER BY department, salary` | **Yes** | The index is already in that order |
| `WHERE department = 'IT' ORDER BY salary DESC` | **Yes** | Read the `IT` part backward |

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
  employee_id int PRIMARY KEY,
  department  text NOT NULL,
  salary      int  NOT NULL
);
INSERT INTO employees
SELECT g,
       (ARRAY['HR','Sales','IT','Finance','Support','Legal','Ops','Admin'])[1 + g % 8],
       30000 + (g * 37) % 70000
FROM generate_series(1, 100000) AS g;
CREATE INDEX idx_department_salary ON employees (department, salary);
VACUUM ANALYZE employees;

-- leading column only -> index used
EXPLAIN (COSTS OFF) SELECT employee_id FROM employees WHERE department = 'HR';
--  Bitmap Heap Scan on employees
--    Recheck Cond: (department = 'HR'::text)
--    ->  Bitmap Index Scan on idx_department_salary
--          Index Cond: (department = 'HR'::text)

-- second column only -> table scan
EXPLAIN (COSTS OFF) SELECT employee_id FROM employees WHERE salary = 99001;
--  Seq Scan on employees
--    Filter: (salary = 99001)

-- top 3 salaries in IT, read straight from the index
EXPLAIN (COSTS OFF)
SELECT department, salary FROM employees
WHERE department = 'IT' ORDER BY salary DESC LIMIT 3;
--  Limit
--    ->  Index Only Scan Backward using idx_department_salary on employees
--          Index Cond: (department = 'IT'::text)

SELECT department, salary FROM employees
WHERE department = 'IT' ORDER BY salary DESC LIMIT 3;
--  department | salary
-- ------------+--------
--  IT         |  99994
--  IT         |  99986
--  IT         |  99986
```
(PostgreSQL 18 adds "skip scan", which can sometimes use the index for the second column alone. On 17, plan for the leftmost rule.)

### Choosing column order (my addition)
1. Put columns used with **`=`** first, columns used with **ranges** (`>`, `BETWEEN`) or `ORDER BY` after them.
2. Among `=` columns, put the one used **in the most queries** first, so more queries can use the prefix.
3. Don't build `(a, b)` **and** `(a)`: the composite already covers queries on `a` alone.
4. Keep it short: every extra column makes the index bigger and slower to update.

**One line to remember:** a composite index is sorted by column 1, then column 2 — so it helps queries that use the leftmost columns.

## ===== Index types: B-tree, Hash, GIN, GiST, BRIN (my addition) =====
Postgres has several **index methods** (`USING ...`). Each is good at different operators. List them with:
```sql
SELECT amname FROM pg_am WHERE amtype = 'i' ORDER BY amname;
--  amname
-- --------
--  brin
--  btree
--  gin
--  gist
--  hash
--  spgist
```

| Type | Good for | Operators | Typical use |
|---|---|---|---|
| **B-tree** (default) | Sorted data, equality and ranges | `=  <  <=  >  >=  BETWEEN  IN  IS NULL`, `LIKE 'abc%'` (with `C` collation or `text_pattern_ops`), `ORDER BY` | Almost everything: ids, names, dates, prices |
| **Hash** | **Equality only** | `=` | Long values compared only with `=` (tokens, hashes) |
| **GIN** (Generalized Inverted) | Values that **contain many items** | `@>  <@  &&  ?` and full-text `@@` | Arrays, `jsonb`, full-text search |
| **GiST** (Generalized Search Tree) | Geometry, ranges, "nearest" | `&&  <@  @>  <->` (distance) | Points/boxes, range types, PostGIS, exclusion constraints |
| **BRIN** (Block Range) | **Huge** tables where the value grows with insert order | `<  <=  =  >=  >` | Log/event timestamps, append-only tables |
| SP-GiST | Unbalanced trees (quadtree, radix) | like GiST | Phone prefixes, IP ranges, points |

### Hash
```sql
DROP TABLE IF EXISTS sessions CASCADE;
CREATE TABLE sessions (token text, user_id int);
INSERT INTO sessions SELECT md5(g::text), g FROM generate_series(1, 100000) AS g;
CREATE INDEX idx_sessions_token_hash ON sessions USING hash (token);
ANALYZE sessions;

EXPLAIN (COSTS OFF) SELECT user_id FROM sessions WHERE token = md5('777');
--  Index Scan using idx_sessions_token_hash on sessions
--    Index Cond: (token = 'f1c1592588411002af340cbaedd6fc33'::text)

-- A hash index cannot do ranges:
EXPLAIN (COSTS OFF) SELECT user_id FROM sessions WHERE token > 'ff';
--  Seq Scan on sessions
--    Filter: (token > 'ff'::text)
```
Hash indexes can't be `UNIQUE`, can't be multicolumn and can't sort. A B-tree handles `=` almost as well, so use hash only when values are long and you only ever use `=`.

### GIN (arrays and jsonb)
```sql
DROP TABLE IF EXISTS docs CASCADE;
CREATE TABLE docs (id int, tags text[], info jsonb);
INSERT INTO docs
SELECT g,
       ARRAY['t' || (g % 100), 't' || (g % 7 + 200)],
       jsonb_build_object('lang', CASE WHEN g % 50 = 0 THEN 'hi' ELSE 'en' END)
FROM generate_series(1, 100000) AS g;
CREATE INDEX idx_docs_tags ON docs USING gin (tags);
CREATE INDEX idx_docs_info ON docs USING gin (info);
ANALYZE docs;

EXPLAIN (COSTS OFF) SELECT count(*) FROM docs WHERE tags @> ARRAY['t42'];
--  Aggregate
--    ->  Bitmap Heap Scan on docs
--          Recheck Cond: (tags @> '{t42}'::text[])
--          ->  Bitmap Index Scan on idx_docs_tags
--                Index Cond: (tags @> '{t42}'::text[])
SELECT count(*) FROM docs WHERE tags @> ARRAY['t42'];
--  count
-- -------
--   1000

EXPLAIN (COSTS OFF) SELECT count(*) FROM docs WHERE info @> '{"lang":"hi"}';
--  Aggregate
--    ->  Bitmap Heap Scan on docs
--          Recheck Cond: (info @> '{"lang": "hi"}'::jsonb)
--          ->  Bitmap Index Scan on idx_docs_info
--                Index Cond: (info @> '{"lang": "hi"}'::jsonb)
SELECT count(*) FROM docs WHERE info @> '{"lang":"hi"}';
--  count
-- -------
--   2000
```
GIN stores **each element** (each tag, each json key/value) with the list of rows that contain it — like a book index pointing one word to many pages. GIN scans are always **bitmap** scans.

### GiST (points, nearest neighbour)
```sql
DROP TABLE IF EXISTS places CASCADE;
CREATE TABLE places (id int, pos point);
INSERT INTO places SELECT g, point(g % 1000, g / 1000) FROM generate_series(1, 100000) AS g;
CREATE INDEX idx_places_pos ON places USING gist (pos);
ANALYZE places;

-- 3 places nearest to (500.2, 50.1)
EXPLAIN (COSTS OFF) SELECT id FROM places ORDER BY pos <-> point(500.2, 50.1) LIMIT 3;
--  Limit
--    ->  Index Scan using idx_places_pos on places
--          Order By: (pos <-> '(500.2,50.1)'::point)
SELECT id, pos FROM places ORDER BY pos <-> point(500.2, 50.1) LIMIT 3;
--   id   |   pos
-- -------+----------
--  50500 | (500,50)
--  50501 | (501,50)
--  51500 | (500,51)

-- points inside a box
SELECT count(*) FROM places WHERE pos <@ box(point(10,10), point(12,12));
--  count
-- -------
--      9
```
The `Order By:` line under the Index Scan means the index itself returns rows **nearest first** — no sort needed.

### BRIN (big, naturally ordered tables)
```sql
DROP TABLE IF EXISTS logs CASCADE;
CREATE TABLE logs (id bigint, logged_at timestamp, msg text);
INSERT INTO logs
SELECT g, timestamp '2026-01-01' + g * interval '1 minute', 'm'
FROM generate_series(1, 500000) AS g;
CREATE INDEX idx_logs_brin ON logs USING brin (logged_at);
ANALYZE logs;

EXPLAIN (COSTS OFF)
SELECT count(*) FROM logs WHERE logged_at >= '2026-03-01' AND logged_at < '2026-03-02';
--  Aggregate
--    ->  Bitmap Heap Scan on logs
--          Recheck Cond: ((logged_at >= '2026-03-01 00:00:00'::timestamp without time zone) AND (logged_at < '2026-03-02 00:00:00'::timestamp without time zone))
--          ->  Bitmap Index Scan on idx_logs_brin
--                Index Cond: ((logged_at >= '2026-03-01 00:00:00'::timestamp without time zone) AND (logged_at < '2026-03-02 00:00:00'::timestamp without time zone))
SELECT count(*) FROM logs WHERE logged_at >= '2026-03-01' AND logged_at < '2026-03-02';
--  count
-- -------
--   1440

CREATE INDEX idx_logs_btree ON logs (logged_at);
SELECT relname, pg_size_pretty(pg_relation_size(oid)) AS size
FROM pg_class WHERE relname IN ('logs', 'idx_logs_brin', 'idx_logs_btree') ORDER BY relname;
--     relname     | size
-- ----------------+-------
--  idx_logs_brin  | 24 kB
--  idx_logs_btree | 11 MB
--  logs           | 25 MB
```
BRIN stores only the **min and max per block range** (128 pages by default). It is tiny (24 kB vs 11 MB here) but only works when the column's value **follows the physical order** of rows. On randomly ordered data it is useless.

**In short:** B-tree by default; Hash for pure `=`; GIN for "contains" (arrays, jsonb, full text); GiST for geometry/ranges/nearest; BRIN for huge time-ordered tables.

## ===== Partial, expression and covering indexes (my addition) =====

### Partial index (`WHERE`)
Indexes **only the rows that match a condition**. Smaller and faster when queries always ask for that slice (e.g. only `pending` orders, 1% of the table).

### Expression index
Indexes the **result of an expression**, e.g. `lower(email)`. The query must use the **same expression** to benefit.

### Covering index (`INCLUDE`)
Adds extra **non-key** columns to the index leaf entries, so a query that needs only those columns can do an **Index Only Scan** and skip the table.

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (
  order_id    int PRIMARY KEY,
  customer_id int NOT NULL,
  status      text NOT NULL,
  email       text NOT NULL,
  amount      numeric(10,2) NOT NULL
);
INSERT INTO orders
SELECT g, 1 + g % 5000,
       CASE WHEN g % 100 = 0 THEN 'pending' ELSE 'delivered' END,
       CASE WHEN g % 2 = 0 THEN 'User' || g || '@Mail.com' ELSE 'user' || g || '@mail.com' END,
       (g % 900) + 100
FROM generate_series(1, 200000) AS g;

CREATE INDEX idx_orders_pending     ON orders (customer_id) WHERE status = 'pending';  -- partial
CREATE INDEX idx_orders_lower_email ON orders (lower(email));                          -- expression
CREATE INDEX idx_orders_cust_incl   ON orders (customer_id) INCLUDE (amount);          -- covering
VACUUM ANALYZE orders;      -- VACUUM sets the visibility map, needed for Index Only Scan

-- 1) Partial index: query repeats the WHERE condition
EXPLAIN (COSTS OFF)
SELECT order_id FROM orders WHERE status = 'pending' AND customer_id = 100;
--  Index Scan using idx_orders_pending on orders
--    Index Cond: (customer_id = 100)

-- other statuses cannot use the partial index (another index is used instead)
EXPLAIN (COSTS OFF)
SELECT order_id FROM orders WHERE status = 'delivered' AND customer_id = 100;
--  Bitmap Heap Scan on orders
--    Recheck Cond: (customer_id = 100)
--    Filter: (status = 'delivered'::text)
--    ->  Bitmap Index Scan on idx_orders_cust_incl
--          Index Cond: (customer_id = 100)

-- 2) Expression index: case-insensitive email lookup
EXPLAIN (COSTS OFF) SELECT order_id FROM orders WHERE lower(email) = 'user42@mail.com';
--  Index Scan using idx_orders_lower_email on orders
--    Index Cond: (lower(email) = 'user42@mail.com'::text)
SELECT order_id, email FROM orders WHERE lower(email) = 'user42@mail.com';
--  order_id |      email
-- ----------+-----------------
--        42 | User42@Mail.com

-- without lower() the expression index does not match
EXPLAIN (COSTS OFF) SELECT order_id FROM orders WHERE email = 'user42@mail.com';
--  Seq Scan on orders
--    Filter: (email = 'user42@mail.com'::text)

-- 3) Covering index: everything comes from the index
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT customer_id, amount FROM orders WHERE customer_id = 100;
--  Index Only Scan using idx_orders_cust_incl on orders (actual rows=40 loops=1)
--    Index Cond: (customer_id = 100)
--    Heap Fetches: 0

SELECT pg_size_pretty(pg_relation_size('idx_orders_pending'))   AS partial_size,
       pg_size_pretty(pg_relation_size('idx_orders_cust_incl')) AS full_size;
--  partial_size | full_size
-- --------------+-----------
--  32 kB        | 6184 kB
```
Plan notes:
- Partial: the `status = 'pending'` part disappears from the plan because the index **only contains** pending rows. It is ~200 times smaller than a full index.
- Expression: `Index Cond: (lower(email) = ...)` — the condition matches the indexed expression exactly.
- Covering: `Heap Fetches: 0` (checked with a real `EXPLAIN ANALYZE` run) proves the table was never read.

| Kind | Syntax | Use when |
|---|---|---|
| Partial | `CREATE INDEX ... (col) WHERE cond` | Queries always target a small subset |
| Expression | `CREATE INDEX ... (lower(col))` | Queries filter on a function of a column |
| Covering | `CREATE INDEX ... (key) INCLUDE (other)` | A hot query needs only a few extra columns |
| Unique partial (bonus) | `CREATE UNIQUE INDEX ... (email) WHERE deleted_at IS NULL` | "Unique among active rows only" |

## ===== CREATE INDEX CONCURRENTLY (my addition) =====
A normal `CREATE INDEX` takes a **SHARE lock**: reads still work, but **all `INSERT`/`UPDATE`/`DELETE` wait** until the build ends. On a big, busy table that can mean minutes of blocked writes.

**`CREATE INDEX CONCURRENTLY`** builds the index **without blocking writes**.

| | `CREATE INDEX` | `CREATE INDEX CONCURRENTLY` |
|---|---|---|
| Blocks writes during build | Yes | **No** |
| Speed | Faster (one pass) | Slower (two table scans + waits) |
| Inside `BEGIN ... COMMIT` | Allowed | **Not allowed** |
| If it fails | Rolled back, nothing left | Leaves an **INVALID** index you must drop |

Steps Postgres follows:
1. Registers the index as **not ready / invalid** in `pg_index`.
2. Waits for running transactions, then scans the table and **builds** the index (writes keep happening).
3. Waits again, scans a second time to **add rows** that changed during step 2.
4. Marks the index **valid**; now the planner can use it.

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, amount numeric(10,2));
INSERT INTO orders SELECT g, (g % 900) + 100 FROM generate_series(1, 100000) AS g;

CREATE INDEX CONCURRENTLY idx_orders_amount ON orders (amount);

SELECT indexrelid::regclass AS index_name, indisvalid
FROM pg_index WHERE indrelid = 'orders'::regclass ORDER BY indexrelid::regclass::text;
--     index_name     | indisvalid
-- -------------------+------------
--  idx_orders_amount | t
--  orders_pkey       | t
```
Inside a transaction it is refused:
```sql
-- no-run
BEGIN;
CREATE INDEX CONCURRENTLY idx_orders_amount ON orders (amount);
-- ERROR:  CREATE INDEX CONCURRENTLY cannot run inside a transaction block
```
If a concurrent build fails (for example a duplicate in a `UNIQUE` build), find invalid indexes and drop them, then try again:
```sql
-- no-run
SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;
DROP INDEX CONCURRENTLY idx_broken;
-- or rebuild it:  REINDEX INDEX CONCURRENTLY idx_broken;
```

**One line to remember:** on a live table, use `CREATE INDEX CONCURRENTLY` (outside a transaction) and check `indisvalid` afterwards.

## ===== Finding unused indexes with pg_stat_user_indexes (my addition) =====
Postgres counts how often each index is used. The view **`pg_stat_user_indexes`** has one row per index:

| Column | Meaning |
|---|---|
| `relname` / `indexrelname` | Table name / index name |
| `idx_scan` | How many times the index was **scanned** since stats were last reset |
| `last_idx_scan` | Time of the last scan (PG 16+) |
| `idx_tup_read` / `idx_tup_fetch` | Index entries read / table rows fetched through it |

Notes:
- Only **real runs** count. Plain `EXPLAIN` does not.
- Stats are sent to the shared stats system a little later; `pg_stat_force_next_flush()` (PG 15+) pushes the current session's counts right away (handy for a demo).
- Counters are kept **per server** and since the last `pg_stat_reset()`. Check on the **primary and on replicas** before dropping anything.

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (
  order_id    int PRIMARY KEY,
  customer_id int NOT NULL,
  status      text NOT NULL,
  amount      numeric(10,2) NOT NULL
);
INSERT INTO orders
SELECT g, 1 + g % 5000,
       CASE WHEN g % 100 = 0 THEN 'pending' ELSE 'delivered' END,
       (g % 900) + 100
FROM generate_series(1, 200000) AS g;
CREATE INDEX idx_orders_customer ON orders (customer_id);
CREATE INDEX idx_orders_status   ON orders (status);      -- nobody will use this one
VACUUM ANALYZE orders;

-- run some real queries
SELECT count(*) FROM orders WHERE customer_id = 100;
--  count
-- -------
--     40
SELECT sum(amount) FROM orders WHERE customer_id = 200;
--    sum
-- ----------
--  23960.00

SELECT pg_stat_force_next_flush();

SELECT indexrelname, idx_scan,
       pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes
WHERE relname = 'orders'
ORDER BY indexrelname;
--     indexrelname     | idx_scan |  size
-- ---------------------+----------+---------
--  idx_orders_customer |        2 | 1400 kB
--  idx_orders_status   |        0 | 1400 kB
--  orders_pkey         |        0 | 4408 kB
```
A query to list **drop candidates** across the whole database (never used, and not backing a constraint):
```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, status text);
CREATE INDEX idx_orders_status ON orders (status);

SELECT s.relname   AS table_name,
       s.indexrelname AS index_name,
       s.idx_scan
FROM pg_stat_user_indexes s
JOIN pg_index i ON i.indexrelid = s.indexrelid
WHERE s.idx_scan = 0
  AND NOT i.indisunique          -- keep PK / UNIQUE indexes, they enforce rules
  AND NOT i.indisprimary
  AND s.relname = 'orders'       -- remove this line to check every table
ORDER BY pg_relation_size(s.indexrelid) DESC;
--  table_name |    index_name     | idx_scan
-- ------------+-------------------+----------
--  orders     | idx_orders_status |        0
```
Before dropping an "unused" index, check: has the server been running long enough to cover monthly/yearly reports? Is it used on a replica? Then drop with `DROP INDEX CONCURRENTLY`.

**One line to remember:** `idx_scan = 0` over a long period (and not a PK/UNIQUE index) = candidate to drop.

## ===== Mini project: indexing a food-delivery orders table =====
Goal: a 200,000-row `deliveries` table and four real queries. For each query, check the plan **before** and **after** adding the right index.

```sql
DROP TABLE IF EXISTS deliveries CASCADE;
CREATE TABLE deliveries (
  delivery_id  int PRIMARY KEY,
  rider_name   text NOT NULL,
  city         text NOT NULL,
  status       text NOT NULL,
  placed_at    timestamp NOT NULL,
  amount       numeric(8,2) NOT NULL,
  customer_ph  text NOT NULL
);
INSERT INTO deliveries
SELECT g,
       (ARRAY['Asha','Ravi','Neha','Karan','Divya','Arjun'])[1 + g % 6],
       (ARRAY['Pune','Delhi','Mumbai','Jaipur'])[1 + g % 4],
       CASE WHEN g % 200 = 0 THEN 'cancelled' WHEN g % 50 = 0 THEN 'on_the_way' ELSE 'delivered' END,
       timestamp '2026-01-01 08:00' + g * interval '2 minutes',
       (g % 500) + 50,
       '98' || lpad((g * 7919 % 100000000)::text, 8, '0')
FROM generate_series(1, 200000) AS g;
VACUUM ANALYZE deliveries;

-- Q1 (support desk): find by phone number -> before: full scan
EXPLAIN (COSTS OFF) SELECT delivery_id FROM deliveries WHERE customer_ph = '9800079190';
--  Seq Scan on deliveries
--    Filter: (customer_ph = '9800079190'::text)

-- Q2 (rider app): a rider's latest 5 deliveries in a city -> before: scan + sort
EXPLAIN (COSTS OFF)
SELECT delivery_id, placed_at FROM deliveries
WHERE city = 'Pune' AND rider_name = 'Ravi' ORDER BY placed_at DESC LIMIT 5;
--  Limit
--    ->  Gather Merge
--          Workers Planned: 1
--          ->  Sort
--                Sort Key: placed_at DESC
--                ->  Parallel Seq Scan on deliveries
--                      Filter: ((city = 'Pune'::text) AND (rider_name = 'Ravi'::text))

-- Add the indexes
CREATE INDEX idx_deliv_phone      ON deliveries (customer_ph);                          -- Q1
CREATE INDEX idx_deliv_city_rider ON deliveries (city, rider_name, placed_at DESC);     -- Q2
CREATE INDEX idx_deliv_open       ON deliveries (placed_at) WHERE status = 'on_the_way';-- Q3
CREATE INDEX idx_deliv_day        ON deliveries USING brin (placed_at);                 -- Q4
VACUUM ANALYZE deliveries;

-- Q1 after
EXPLAIN (COSTS OFF) SELECT delivery_id FROM deliveries WHERE customer_ph = '9800079190';
--  Index Scan using idx_deliv_phone on deliveries
--    Index Cond: (customer_ph = '9800079190'::text)
SELECT delivery_id, rider_name, city FROM deliveries WHERE customer_ph = '9800079190';
--  delivery_id | rider_name | city
-- -------------+------------+--------
--           10 | Divya      | Mumbai

-- Q2 after: no Sort node any more, the index gives the order
EXPLAIN (COSTS OFF)
SELECT delivery_id, placed_at FROM deliveries
WHERE city = 'Pune' AND rider_name = 'Ravi' ORDER BY placed_at DESC LIMIT 5;
--  Limit
--    ->  Index Scan using idx_deliv_city_rider on deliveries
--          Index Cond: ((city = 'Pune'::text) AND (rider_name = 'Ravi'::text))

-- Q3 (dispatcher): orders still on the way, oldest first
EXPLAIN (COSTS OFF)
SELECT delivery_id FROM deliveries WHERE status = 'on_the_way' ORDER BY placed_at LIMIT 10;
--  Limit
--    ->  Index Scan using idx_deliv_open on deliveries
SELECT count(*) AS open_orders FROM deliveries WHERE status = 'on_the_way';
--  open_orders
-- -------------
--         3000

-- Q4 (finance): revenue for one day
EXPLAIN (COSTS OFF)
SELECT sum(amount) AS revenue, count(*) AS orders
FROM deliveries
WHERE placed_at >= '2026-01-02' AND placed_at < '2026-01-03';
--  Aggregate
--    ->  Bitmap Heap Scan on deliveries
--          Recheck Cond: ((placed_at >= '2026-01-02 00:00:00'::timestamp without time zone) AND (placed_at < '2026-01-03 00:00:00'::timestamp without time zone))
--          ->  Bitmap Index Scan on idx_deliv_day
--                Index Cond: ((placed_at >= '2026-01-02 00:00:00'::timestamp without time zone) AND (placed_at < '2026-01-03 00:00:00'::timestamp without time zone))

SELECT sum(amount) AS revenue, count(*) AS orders
FROM deliveries
WHERE placed_at >= '2026-01-02' AND placed_at < '2026-01-03';
--   revenue  | orders
-- -----------+--------
--  190440.00 |    720

-- Index sizes
SELECT indexrelname, pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes WHERE relname = 'deliveries' ORDER BY indexrelname;
--      indexrelname     |  size
-- ----------------------+---------
--  deliveries_pkey      | 4408 kB
--  idx_deliv_city_rider | 7960 kB
--  idx_deliv_day        | 24 kB
--  idx_deliv_open       | 88 kB
--  idx_deliv_phone      | 6184 kB
```
What to notice:
1. **Q1**: Seq Scan becomes Index Scan. Simple single-column B-tree.
2. **Q2**: before, Postgres scanned the whole table (in parallel, `Gather Merge` joins the workers' sorted output) and sorted it. After, the composite index matches the two `=` columns, then `placed_at DESC` gives rows already sorted, so the **Sort node is gone** and `LIMIT 5` stops after 5 index entries.
3. **Q3**: the partial index holds only 3,000 of 200,000 rows and is already in `placed_at` order.
4. **Q4**: `placed_at` grows with `delivery_id`, so a tiny BRIN index (24 kB, compare 6 MB for the phone B-tree) is enough for date-range reports. The plan shows a bitmap scan on `idx_deliv_day`.

## ===== Section summary (my addition) =====
| Command / feature | Purpose |
|---|---|
| `CREATE INDEX i ON t (c)` | Speed up lookups/sorts on `c` |
| `CREATE INDEX i ON t (a, b)` | Composite; follows the leftmost-prefix rule |
| `CREATE UNIQUE INDEX` | Block duplicates (NULLs allowed unless `NULLS NOT DISTINCT`) |
| `DROP INDEX [CONCURRENTLY] [IF EXISTS]` | Remove an index |
| `USING hash / gin / gist / brin` | Other index methods |
| `... WHERE cond` | Partial index |
| `... (lower(c))` | Expression index |
| `... INCLUDE (x)` | Covering index -> Index Only Scan |
| `CREATE INDEX CONCURRENTLY` | Build without blocking writes |
| `pg_stat_user_indexes.idx_scan` | Find unused indexes |
| `EXPLAIN (COSTS OFF)` / `EXPLAIN ANALYZE` | See / verify the plan |

### One line to remember
An index is a sorted shortcut to rows: pick the right type and column order for your `WHERE`/`ORDER BY`, build it `CONCURRENTLY` on live tables, prove it with `EXPLAIN`, and drop the ones `pg_stat_user_indexes` says nobody uses.

## Practice questions

**1.** A table has an index on `(city, signup_date)`. Which of these can use it well: (a) `WHERE city = 'Pune'` (b) `WHERE signup_date > '2026-01-01'` (c) `WHERE city = 'Pune' ORDER BY signup_date DESC LIMIT 10`?

<details><summary>Answer</summary>

(a) yes — `city` is the leading column. (b) usually no on PostgreSQL 17 — `signup_date` is the second column, so matching dates are scattered across all cities; expect a Seq Scan (or add an index on `signup_date`). (c) yes, and very well — the index finds the `Pune` part and reads it backward, already sorted by date, so no Sort node is needed and it stops after 10 rows.
</details>

**2.** You created `CREATE INDEX idx_u_email ON users (lower(email));` but `EXPLAIN SELECT * FROM users WHERE email = 'a@b.com'` still shows a Seq Scan. Why, and how do you fix the query?

<details><summary>Answer</summary>

An expression index is used only when the query uses the **same expression**. Write `WHERE lower(email) = lower('a@b.com')` (or `= 'a@b.com'` if the literal is already lowercase).
</details>

**3.** Which index type would you choose for: (a) `jsonb` column searched with `@>` (b) a 2-billion-row append-only sensor table filtered by time range (c) "5 nearest shops to me" on a `point` column (d) normal `customer_id` lookups?

<details><summary>Answer</summary>

(a) **GIN**, (b) **BRIN** (tiny and fits time-ordered data), (c) **GiST** with `ORDER BY pos <-> point(...) LIMIT 5`, (d) **B-tree** (the default).
</details>

**4.** Write SQL to build an index on `payments(created_at)` on a busy production table without blocking writes, and to check that it finished correctly.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS payments CASCADE;
CREATE TABLE payments (id int PRIMARY KEY, created_at timestamp);
INSERT INTO payments SELECT g, timestamp '2026-06-01' + g * interval '1 second'
FROM generate_series(1, 10000) AS g;

CREATE INDEX CONCURRENTLY idx_payments_created ON payments (created_at);

SELECT indexrelid::regclass AS index_name, indisvalid
FROM pg_index WHERE indexrelid = 'idx_payments_created'::regclass;
--       index_name      | indisvalid
-- ----------------------+------------
--  idx_payments_created | t
```
Run it outside `BEGIN ... COMMIT`. If `indisvalid` is `f`, drop the index (`DROP INDEX CONCURRENTLY`) and build it again.
</details>
