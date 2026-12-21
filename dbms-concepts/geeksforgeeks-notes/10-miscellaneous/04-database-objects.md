# Database Objects
> Part of **Miscellaneous DBMS Topics** (GeeksforGeeks DBMS tutorial, section 10). Notes are in my own words.

A **database object** is any named thing defined in a database to **store or refer to data**. Simple rule: **anything you make with `CREATE` is a database object**. The main ones: **table, view, sequence, index, synonym**.

## 1. Table
- The **basic unit of storage**: rows and columns.
- Form: `CREATE TABLE [schema.]table_name ( column datatype [DEFAULT value], ... );`
- You can see its structure afterwards (Oracle/MySQL: `DESCRIBE`; PostgreSQL psql: `\d table_name`).

```sql
DROP TABLE IF EXISTS branch CASCADE;
CREATE TABLE branch (
  branch_no   NUMERIC(3),
  branch_name VARCHAR(15),
  city        VARCHAR(15) DEFAULT 'Pune'
);
INSERT INTO branch (branch_no, branch_name) VALUES (10, 'Kothrud');

-- PostgreSQL way to "describe" the table
SELECT column_name, data_type, column_default
FROM information_schema.columns
WHERE table_name = 'branch' ORDER BY ordinal_position;
-- result:
--  column_name | data_type         | column_default
--  branch_no   | numeric           |
--  branch_name | character varying |
--  city        | character varying | 'Pune'::character varying
```

## 2. View
- A **logical (virtual) table** built from one or more tables or other views.
- Stores **no data of its own**; it is a **window** to see or change the base tables.
- Its definition is saved as a **SELECT statement** in the data dictionary.
- Full Oracle form (template):

```sql
-- no-run (Oracle syntax template)
CREATE [OR REPLACE] [FORCE | NOFORCE] VIEW view_name [(alias, ...)]
AS subquery
[WITH CHECK OPTION [CONSTRAINT name]]
[WITH READ ONLY [CONSTRAINT name]];
```
| Option | Meaning |
|---|---|
| `OR REPLACE` | Redefine the view if it already exists |
| `FORCE` / `NOFORCE` | Create even if base tables don't exist yet / only if they exist (default) |
| alias list | New column names for the view |
| `WITH CHECK OPTION` | Inserts/updates through the view must still satisfy the view's WHERE |
| `WITH READ ONLY` | No DML allowed through the view |

My example: yearly pay of staff in department 20.
```sql
DROP VIEW IF EXISTS dept20_pay CASCADE;
DROP TABLE IF EXISTS staff CASCADE;

CREATE TABLE staff (staff_id INT PRIMARY KEY, name VARCHAR(20), monthly_pay INT, dept INT);
INSERT INTO staff VALUES (1, 'Asha', 50000, 20), (2, 'Ravi', 42000, 20), (3, 'Neha', 61000, 30);

CREATE OR REPLACE VIEW dept20_pay AS
SELECT staff_id, name, monthly_pay * 12 AS yearly_pay
FROM staff WHERE dept = 20;

SELECT * FROM dept20_pay ORDER BY staff_id;
-- result:
--  staff_id | name | yearly_pay
--  1        | Asha | 600000
--  2        | Ravi | 504000
```

`WITH CHECK OPTION` in action (my addition): inserting a dept-30 row through a dept-20 view is rejected.
```sql
-- no-run (deliberate error)
CREATE VIEW dept20_staff AS SELECT * FROM staff WHERE dept = 20 WITH CHECK OPTION;
INSERT INTO dept20_staff VALUES (4, 'Karan', 30000, 30);
-- ERROR:  new row violates check option for view "dept20_staff"
```

## 3. Sequence
- A user-created object that **many users can share** to get **unique integers**.
- Most common use: generating **primary key** values.
- The DBMS generates the next number itself (increment or decrement).
- Options: `INCREMENT BY n`, `START WITH n`, `MAXVALUE n | NO MAXVALUE`, `MINVALUE n | NO MINVALUE`, `CYCLE | NO CYCLE`, `CACHE n | NO CACHE`.
- In Oracle you verify it in the `user_sequences` dictionary view; in PostgreSQL use `pg_sequences`.

```sql
DROP TABLE IF EXISTS departments CASCADE;
DROP SEQUENCE IF EXISTS dept_no_seq;

CREATE SEQUENCE dept_no_seq INCREMENT BY 10 START WITH 200 MAXVALUE 9990 NO CYCLE;
CREATE TABLE departments (dept_no INT PRIMARY KEY DEFAULT nextval('dept_no_seq'), name VARCHAR(20));

INSERT INTO departments (name) VALUES ('Accounts'), ('Design'), ('Support');
SELECT * FROM departments ORDER BY dept_no;
-- result:
--  dept_no | name
--  200     | Accounts
--  210     | Design
--  220     | Support

SELECT sequencename, min_value, max_value, increment_by, last_value
FROM pg_sequences WHERE sequencename = 'dept_no_seq';
-- result:
--  sequencename | min_value | max_value | increment_by | last_value
--  dept_no_seq  | 1         | 9990      | 10           | 220
```
(Note: PostgreSQL's `CACHE` default is 1, which already means "no caching"; there is no `NOCACHE` keyword.)

## 4. Index
- A schema object that **speeds up finding rows**; it works like a **pointer** to the data (like the index at the back of a book).
- Created **explicitly** (`CREATE INDEX`) or **automatically** (for PRIMARY KEY / UNIQUE).
- Without an index on the searched column → **full table scan**.
- Gives **fast, direct access** and **less disk I/O**.
- The DBMS **uses and maintains** it automatically; users do nothing extra.
- **Independent** of the table, logically and physically: you can create or drop it anytime without affecting the table or other indexes.
- Form: `CREATE INDEX index_name ON table (column[, column]...);`

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id INT PRIMARY KEY, last_name VARCHAR(20));
INSERT INTO employees VALUES (1, 'Sharma'), (2, 'Verma'), (3, 'Iyer');

CREATE INDEX emp_lastname_idx ON employees(last_name);

SELECT indexname FROM pg_indexes WHERE tablename = 'employees' ORDER BY indexname;
-- result:
--  indexname
--  emp_lastname_idx      <- made by us
--  employees_pkey        <- made automatically for the PRIMARY KEY

DROP INDEX emp_lastname_idx;                 -- table and its data are untouched
SELECT COUNT(*) AS still_there FROM employees;
-- result: still_there = 3
```

## 5. Synonym
- An **alias (second name)** for an object.
- Makes it easy to use **another user's tables** without writing `owner.table` every time.
- Makes **long names short** (useful for long view names).
- Can point to **tables, views, sequences, procedures** and more.
- Form (Oracle): `CREATE [PUBLIC] SYNONYM syn_name FOR object;` - `PUBLIC` makes it usable by **all users**.

```sql
-- no-run (Oracle only; PostgreSQL has no synonyms)
CREATE SYNONYM pay20 FOR dept20_yearly_pay_summary_vw;
SELECT * FROM pay20;
```
PostgreSQL alternatives (my addition): put the other schema in `search_path`, or create a tiny view with the short name.

| Object | Stores data? | Main purpose |
|---|---|---|
| Table | Yes | Store rows |
| View | No (only the query) | Simplify / restrict what users see |
| Sequence | Only its counter | Generate unique numbers |
| Index | Yes (keys + pointers) | Faster lookups |
| Synonym | No | Short / alternate name |

**One line to remember:** anything you `CREATE` is an object: table stores, view shows, sequence counts, index speeds up, synonym renames.

---
← [Data Abstraction and Data Independence](03-data-abstraction-and-data-independence.md) | [Section overview](README.md) · [Quick view](notes.md) | [Impedance Mismatch](05-impedance-mismatch.md) →
