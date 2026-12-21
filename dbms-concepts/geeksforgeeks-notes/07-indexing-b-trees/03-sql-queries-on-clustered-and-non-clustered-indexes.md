# SQL Queries on Clustered and Non-Clustered Indexes
> Part of **File Organization, Indexing, B and B+ Trees** (GeeksforGeeks DBMS tutorial, section 7). Notes are in my own words.

Clustered and non-clustered indexes organise and reach table data in different ways. Both help the database find rows faster. Which one to use depends on how the table is shaped and how it is queried.

| Point | Clustered index | Non-clustered index |
|---|---|---|
| Row order on disk | Rows are **physically stored in index order** | Rows stay where they are |
| Structure | The index **is** (or defines) the table order | **Separate** structure: key + pointer to the row |
| How many per table | **Only one** | **Many** |
| Extra lookup | No (leaf = data row) | Yes: index → then the row |
| Best for | Range scans, ORDER BY on that key | Exact lookups on other columns |

(This table is my own summary of the page's two concepts.)

## Clustered index (SQL Server style)
- The table rows are stored in the order of the clustered key. That is why there can be **only one** per table.
- In SQL Server, a `PRIMARY KEY` becomes the clustered index by default.
- To cluster on another column, you must **first drop** the primary key's clustered index, then create the new one.

```sql
-- no-run
-- SQL Server (T-SQL) syntax, not PostgreSQL
CREATE TABLE employees (
  emp_id   INT PRIMARY KEY CLUSTERED,
  name     VARCHAR(50),
  dept     VARCHAR(50),
  salary   INT
);

-- switch the clustered index from emp_id to name
ALTER TABLE employees DROP CONSTRAINT PK__employees__xxxx;   -- name of the PK constraint
CREATE CLUSTERED INDEX ix_emp_name ON employees (name ASC);
EXEC sp_helpindex 'employees';                              -- list indexes

-- a non-clustered index on another column
CREATE NONCLUSTERED INDEX ix_emp_dept ON employees (dept ASC);
```

(my addition) **MySQL InnoDB** works the same way: the table **is** a B+ tree ordered by the primary key (the clustered index), and every secondary index stores the primary key value as its "pointer".

## Non-clustered index
- A **separate** structure holding the indexed values and **pointers** to the rows.
- It does **not** change the physical order of the rows.
- Useful for speeding up searches on columns like `name` or `email`.

## PostgreSQL: no automatic clustered index (my addition)
- In Postgres, **every** index — including the primary key — is a **secondary (non-clustered)** index. The table is always a **heap**.
- The `CLUSTER` command **rewrites the table once** in the order of an index. It is a **one-time** sort: new rows inserted later are **not** kept in that order. You must run `CLUSTER` again to re-sort.
- `CLUSTER` takes an exclusive lock on the table while it runs.

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept text, salary int);
-- inserted in a random order
INSERT INTO employees VALUES
  (3,'Neha','IT',70000), (1,'Asha','HR',50000), (4,'Karan','Finance',65000), (2,'Ravi','IT',60000);

-- physical order = insertion order (it is a heap)
SELECT ctid, * FROM employees ORDER BY ctid;
-- result:
--  ctid  | emp_id | name  |  dept   | salary
--  (0,1) |      3 | Neha  | IT      |  70000
--  (0,2) |      1 | Asha  | HR      |  50000
--  (0,3) |      4 | Karan | Finance |  65000
--  (0,4) |      2 | Ravi  | IT      |  60000

-- a "clustered-style" index: create it, then physically reorder the table by it
CREATE INDEX idx_emp_name ON employees (name);
CLUSTER employees USING idx_emp_name;

SELECT ctid, * FROM employees ORDER BY ctid;
-- result (rows are now stored in name order):
--  ctid  | emp_id | name  |  dept   | salary
--  (0,1) |      1 | Asha  | HR      |  50000
--  (0,2) |      4 | Karan | Finance |  65000
--  (0,3) |      3 | Neha  | IT      |  70000
--  (0,4) |      2 | Ravi  | IT      |  60000

-- Postgres remembers which index was used for CLUSTER
SELECT indexrelid::regclass AS index_name, indisclustered
FROM pg_index WHERE indrelid = 'employees'::regclass ORDER BY 1;
-- result:
--    index_name   | indisclustered
--  employees_pkey | f
--  idx_emp_name   | t
```

## Using the indexes in queries
The page shows four kinds of queries that benefit from indexes: **SELECT with WHERE, UPDATE, JOIN, and views**. Here they are in Postgres. The table is small, so `enable_seqscan = off` is used to make the planner show the index path.

```sql
DROP TABLE IF EXISTS projects CASCADE;
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept text, salary int);
INSERT INTO employees VALUES
  (3,'Neha','IT',70000), (1,'Asha','HR',50000), (4,'Karan','Finance',65000), (2,'Ravi','IT',60000);
CREATE INDEX idx_emp_name ON employees (name);         -- non-clustered index on name
CREATE TABLE projects (project_id int PRIMARY KEY, emp_id int, project_name text);
INSERT INTO projects VALUES (101,1,'Payroll'), (102,3,'Website'), (103,2,'Mobile App'), (104,3,'Data Lake');
CREATE INDEX idx_proj_emp ON projects (emp_id);
ANALYZE employees; ANALYZE projects;
SET enable_seqscan = off;

-- 1) SELECT with WHERE on the indexed column
EXPLAIN (COSTS OFF) SELECT * FROM employees WHERE name = 'Karan';
-- plan:
--  Index Scan using idx_emp_name on employees
--    Index Cond: (name = 'Karan'::text)
SELECT * FROM employees WHERE name = 'Karan';
-- result: (4, Karan, Finance, 65000)

-- 2) UPDATE: the index finds the row to change
UPDATE employees SET dept = 'Finance' WHERE name = 'Asha';
SELECT name, dept FROM employees WHERE name = 'Asha';
-- result: (Asha, Finance)

-- 3) JOIN on emp_id (primary-key index on one side, idx_proj_emp on the other)
SELECT e.emp_id, e.name, p.project_name
FROM employees e JOIN projects p ON p.emp_id = e.emp_id
ORDER BY p.project_id;
-- result:
--  emp_id | name | project_name
--       1 | Asha | Payroll
--       3 | Neha | Website
--       2 | Ravi | Mobile App
--       3 | Neha | Data Lake

-- 4) VIEW: a view is a saved query, so it uses the base table's indexes
CREATE VIEW employee_view AS SELECT emp_id, name, dept, salary FROM employees;
EXPLAIN (COSTS OFF) SELECT * FROM employee_view WHERE name = 'Ravi';
-- plan:
--  Index Scan using idx_emp_name on employees
--    Index Cond: (name = 'Ravi'::text)
SELECT * FROM employee_view WHERE name = 'Ravi';
-- result: (2, Ravi, IT, 60000)
RESET enable_seqscan;
```

## Multi-column (composite) index (my addition)
An index on `(city, amount)` is sorted by `city` first, then by `amount` inside each city — like a phone book sorted by surname, then first name.
- Fast for `WHERE city = ?` and `WHERE city = ? AND amount = ?` (the **leftmost prefix**).
- Weak for `WHERE amount = ?` alone: the amounts are scattered across all cities, so the whole index must be scanned. Put the **most often filtered / most selective** column first.

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int, customer text, city text, amount int);
INSERT INTO orders
SELECT g, 'cust_' || (g % 1000), (ARRAY['Pune','Delhi','Mumbai','Goa'])[1 + g % 4], (g * 37) % 5000
FROM generate_series(1, 100000) AS g;
CREATE INDEX idx_city_amount ON orders (city, amount);
ANALYZE orders;
SET enable_bitmapscan = off;

-- both columns: the composite index is used for both conditions
EXPLAIN (COSTS OFF) SELECT * FROM orders WHERE city = 'Goa' AND amount = 7;
-- plan:
--  Index Scan using idx_city_amount on orders
--    Index Cond: ((city = 'Goa'::text) AND (amount = 7))

SELECT count(*) FROM orders WHERE city = 'Goa' AND amount = 7;
-- result: 20
RESET enable_bitmapscan;
```

**One line to remember:** clustered = the table is stored in index order (only one); non-clustered = separate key→pointer structure (many). Postgres only has the second kind, plus a one-time `CLUSTER`.

---
← [Indexing in Databases](02-indexing-in-databases.md) | [Section overview](README.md) · [Quick view](notes.md) | [B-Tree](04-b-tree.md) →
