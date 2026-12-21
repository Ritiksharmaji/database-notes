# SQL Views
> Source topics: GeeksforGeeks SQL tutorial, section 10. Notes are in my own words.

All runnable examples are written for **PostgreSQL 17**. Each ```sql block creates its own tables, so you can run any block alone in an empty database.

## ===== What is a View (CREATE VIEW) =====
A **view** is a **virtual table**. It is just a **saved SELECT query** with a name.

- A view **does not store rows** of its own (a normal view, not a materialized one).
- Every time you read from the view, the database **runs the saved query** on the real tables (the **base tables**) and shows the result.
- A view can read from **one table or many tables** (with joins).

```
   base table(s)                       view
 +------------------+    saved     +------------------+
 | courses          |   SELECT     | costly_courses   |
 | (all rows)       | -----------> | (only rows that  |
 +------------------+   runs on    |  match the query)|
                        every read +------------------+
                                   no data stored here
```

### Why use views
| Reason | What it means |
|---|---|
| **Simplify queries** | Write a long join once, then just `SELECT * FROM my_view`. |
| **Control access** | Give a user rights on the view only, so they see some columns/rows, not the whole table. |
| **Stable interface** | Apps read the view; you can change base tables behind it. (my addition) |

### Syntax
```sql
-- no-run
-- syntax template
CREATE VIEW view_name AS
SELECT column_1, column_2, ...
FROM table_name
WHERE condition;          -- WHERE is optional
```

| Part | Meaning |
|---|---|
| `CREATE VIEW view_name` | makes a new view with this name |
| `AS` | starts the query that defines the view |
| `SELECT column_1, ...` | the columns the view will show |
| `FROM table_name` | the source table(s) |
| `WHERE condition` | (optional) which rows the view shows |

### Example 1: a simple view (one table, a filter)
A view that shows only courses whose fee is more than 5000.

```sql
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE courses (
    course_id   INT PRIMARY KEY,
    course_name TEXT,
    fee         INT
);
INSERT INTO courses VALUES
 (1, 'SQL Basics',      3000),
 (2, 'Data Science',    9000),
 (3, 'Web Development', 6000),
 (4, 'Excel',           1500);

CREATE VIEW costly_courses AS
SELECT course_id, course_name, fee
FROM courses
WHERE fee > 5000;

SELECT * FROM costly_courses ORDER BY course_id;
-- result:
--  course_id |   course_name   | fee
-- -----------+-----------------+------
--          2 | Data Science    | 9000
--          3 | Web Development | 6000
```

### Example 2: a view built on a join
A view that shows each employee with the **name** of their department (not just the id).

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (
    dept_id   INT PRIMARY KEY,
    dept_name TEXT
);
CREATE TABLE employees (
    emp_id     INT PRIMARY KEY,
    first_name TEXT,
    last_name  TEXT,
    dept_id    INT REFERENCES departments(dept_id)
);
INSERT INTO departments VALUES (10, 'IT'), (20, 'HR'), (30, 'Sales');
INSERT INTO employees VALUES
 (1, 'Asha',  'Verma',  10),
 (2, 'Ravi',  'Kumar',  20),
 (3, 'Neha',  'Singh',  10),
 (4, 'Karan', 'Mehta',  30);

CREATE VIEW emp_with_dept AS
SELECT e.emp_id, e.first_name, e.last_name, d.dept_name
FROM employees e
INNER JOIN departments d ON e.dept_id = d.dept_id;

SELECT * FROM emp_with_dept ORDER BY emp_id;
-- result:
--  emp_id | first_name | last_name | dept_name
-- --------+------------+-----------+-----------
--       1 | Asha       | Verma     | IT
--       2 | Ravi       | Kumar     | HR
--       3 | Neha       | Singh     | IT
--       4 | Karan      | Mehta     | Sales
```

What the view does:
1. It is named `emp_with_dept`.
2. It shows `emp_id`, `first_name`, `last_name` and `dept_name`.
3. It uses an **INNER JOIN** of `employees` and `departments` on `dept_id`.

### A view is always "live" (my addition)
Because a view stores only the query, a change in the base table shows up in the view at once.

```sql
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE courses (course_id INT PRIMARY KEY, course_name TEXT, fee INT);
INSERT INTO courses VALUES (1, 'SQL Basics', 3000), (2, 'Data Science', 9000);
CREATE VIEW costly_courses AS SELECT * FROM courses WHERE fee > 5000;

SELECT count(*) FROM costly_courses;   -- result: 1
INSERT INTO courses VALUES (3, 'Cloud', 7000);
SELECT count(*) FROM costly_courses;   -- result: 2  (new row shows up, no refresh needed)
```

**In short:** a view = a named SELECT. No data stored, always shows current data.

## ===== Updating a View =====
"Updating a view" can mean two different things:

| Goal | How |
|---|---|
| Change the **data** seen through the view | `UPDATE view_name SET ... WHERE ...` (works only for simple views) |
| Change the **definition** (the query) of the view | `CREATE OR REPLACE VIEW view_name AS SELECT ...` |

Changing the definition does **not** change any data in the base tables.

### Syntax
```sql
-- no-run
-- 1) change data through a simple view
UPDATE view_name
SET column1 = value1, column2 = value2, ...
WHERE condition;

-- 2) change the view's query
CREATE OR REPLACE VIEW view_name AS
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

### Example 1: UPDATE through a view, using IN
When you update a simple view, the database really updates the **base table** under it.

```sql
DROP TABLE IF EXISTS student_marks CASCADE;
CREATE TABLE student_marks (
    roll_no INT PRIMARY KEY,
    name    TEXT,
    subject TEXT,
    marks   NUMERIC(5,2)
);
INSERT INTO student_marks VALUES
 (1, 'Asha',  'Maths',   78),
 (2, 'Ravi',  'Science', 64),
 (3, 'Neha',  'Maths',   45),
 (4, 'Karan', 'Science', 88),
 (5, 'Pooja', 'Maths',   39);

CREATE VIEW marks_view AS
SELECT roll_no, name, subject, marks FROM student_marks;

UPDATE marks_view SET marks = 50 WHERE roll_no IN (3, 5);

SELECT roll_no, name, marks FROM student_marks ORDER BY roll_no;   -- the base table changed
-- result:
--  roll_no | name  | marks
-- ---------+-------+-------
--        1 | Asha  | 78.00
--        2 | Ravi  | 64.00
--        3 | Neha  | 50.00
--        4 | Karan | 88.00
--        5 | Pooja | 50.00
```

### Example 2: UPDATE through a view, using arithmetic
Cut every mark by 5% (multiply by 0.95).

```sql
DROP TABLE IF EXISTS student_marks CASCADE;
CREATE TABLE student_marks (roll_no INT PRIMARY KEY, name TEXT, subject TEXT, marks NUMERIC(5,2));
INSERT INTO student_marks VALUES
 (1, 'Asha', 'Maths', 80), (2, 'Ravi', 'Science', 60), (3, 'Neha', 'Maths', 40);
CREATE VIEW marks_view AS SELECT roll_no, name, subject, marks FROM student_marks;

UPDATE marks_view SET marks = marks * 0.95;

SELECT roll_no, name, marks FROM marks_view ORDER BY roll_no;
-- result:
--  roll_no | name | marks
-- ---------+------+-------
--        1 | Asha | 76.00
--        2 | Ravi | 57.00
--        3 | Neha | 38.00
```

### Example 3: CREATE OR REPLACE VIEW with an aggregate
Now we change the **shape** of the view: one row per subject with the total marks.

```sql
DROP TABLE IF EXISTS student_marks CASCADE;
CREATE TABLE student_marks (roll_no INT PRIMARY KEY, name TEXT, subject TEXT, marks NUMERIC(5,2));
INSERT INTO student_marks VALUES
 (1, 'Asha', 'Maths', 78), (2, 'Ravi', 'Science', 64), (3, 'Neha', 'Maths', 45),
 (4, 'Karan', 'Science', 88), (5, 'Pooja', 'Maths', 39);

CREATE VIEW subject_view AS SELECT subject FROM student_marks;   -- first version

CREATE OR REPLACE VIEW subject_view AS                            -- new version
SELECT subject, SUM(marks) AS total_marks
FROM student_marks
GROUP BY subject;

SELECT * FROM subject_view ORDER BY subject;
-- result:
--  subject | total_marks
-- ---------+-------------
--  Maths   |      162.00
--  Science |      152.00
```

### Example 4: CREATE OR REPLACE VIEW with a subquery
Each student's name, plus the total marks of **their subject** (found by a subquery that looks at the outer row).

```sql
DROP TABLE IF EXISTS student_marks CASCADE;
CREATE TABLE student_marks (roll_no INT PRIMARY KEY, name TEXT, subject TEXT, marks NUMERIC(5,2));
INSERT INTO student_marks VALUES
 (1, 'Asha', 'Maths', 78), (2, 'Ravi', 'Science', 64), (3, 'Neha', 'Maths', 45),
 (4, 'Karan', 'Science', 88), (5, 'Pooja', 'Maths', 39);

CREATE OR REPLACE VIEW name_subject_total AS
SELECT sm.name,
       (SELECT SUM(x.marks)
        FROM student_marks x
        WHERE x.subject = sm.subject) AS subject_total
FROM student_marks sm;

SELECT * FROM name_subject_total ORDER BY name;
-- result:
--  name  | subject_total
-- -------+---------------
--  Asha  |        162.00
--  Karan |        152.00
--  Neha  |        162.00
--  Pooja |        162.00
--  Ravi  |        152.00
```

### Limits of CREATE OR REPLACE in PostgreSQL (my addition)
PostgreSQL lets `CREATE OR REPLACE VIEW` only **add new columns at the end**. You cannot remove a column, rename it, or change its type. In those cases, `DROP VIEW` and `CREATE VIEW` again.

```sql
-- no-run
-- PostgreSQL error demo (old view had columns: subject, total_marks)
CREATE OR REPLACE VIEW subject_view AS
SELECT subject FROM student_marks;
-- ERROR:  cannot drop columns from view
```

Note: Example 3 above worked because the first version had only `subject`, and the new version **kept** `subject` first and **added** `total_marks` at the end.

### Which views can be updated? (my addition)
A view is **automatically updatable** in PostgreSQL only if it is "simple":

1. Exactly **one table (or updatable view)** in `FROM`.
2. No `GROUP BY`, `HAVING`, `DISTINCT`, aggregates (`SUM`, `COUNT` ...) or window functions at the top level.
3. No `LIMIT` / `OFFSET`.
4. No `UNION`, `INTERSECT`, `EXCEPT` at the top level.
5. Only plain columns can be updated; a computed column like `marks * 2` cannot be written to.

So `marks_view` (Examples 1 and 2) is updatable, but `subject_view` (Example 3) is not:

```sql
-- no-run
UPDATE subject_view SET total_marks = 0;
-- ERROR:  cannot update view "subject_view"
-- DETAIL:  Views containing GROUP BY are not automatically updatable.
```

For non-simple views you can write an `INSTEAD OF` trigger that says what to do (advanced, not covered here).

### WITH CHECK OPTION (my addition)
Problem: with a filtered view, you can insert or update a row so that it **falls out of the view**. The row "disappears" from what you can see.

`WITH CHECK OPTION` stops this. Any `INSERT`/`UPDATE` through the view must produce a row that **still matches the view's WHERE**.

```sql
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE courses (course_id INT PRIMARY KEY, course_name TEXT, fee INT);
INSERT INTO courses VALUES (1, 'SQL Basics', 3000), (2, 'Data Science', 9000);

CREATE VIEW costly_courses AS
SELECT course_id, course_name, fee FROM courses
WHERE fee > 5000
WITH CHECK OPTION;

INSERT INTO costly_courses VALUES (3, 'Cloud', 7000);   -- OK, 7000 > 5000
SELECT * FROM costly_courses ORDER BY course_id;
-- result:
--  course_id | course_name  | fee
-- -----------+--------------+------
--          2 | Data Science | 9000
--          3 | Cloud        | 7000
```

```sql
-- no-run
-- continuing the block above: these are rejected
INSERT INTO costly_courses VALUES (4, 'Excel', 1500);
-- ERROR:  new row violates check option for view "costly_courses"
-- DETAIL:  Failing row contains (4, Excel, 1500).

UPDATE costly_courses SET fee = 2000 WHERE course_id = 2;
-- ERROR:  new row violates check option for view "costly_courses"
-- DETAIL:  Failing row contains (2, Data Science, 2000).
```

| Option | Checks |
|---|---|
| `WITH LOCAL CHECK OPTION` | only this view's own WHERE |
| `WITH CASCADED CHECK OPTION` (the default when you just write `WITH CHECK OPTION`) | this view's WHERE **and** the WHERE of every view it is built on |

**In short:** `UPDATE view` changes base-table data (simple views only). `CREATE OR REPLACE VIEW` changes the view's query. `WITH CHECK OPTION` keeps writes inside the view's filter.

## ===== Renaming a View =====
Renaming changes **only the name**. The query, the columns and the data stay the same.

### SQL Server form
SQL Server has no `RENAME` statement for views; it uses the system procedure `sp_rename`.

```sql
-- no-run
-- SQL Server only
EXEC sp_rename 'old_view_name', 'new_view_name';
```

| Part | Meaning |
|---|---|
| `sp_rename` | built-in procedure that renames an object |
| `'old_view_name'` | the current name |
| `'new_view_name'` | the name you want |

### Same thing in MySQL / SQL Server / PostgreSQL
| Database | Rename a view |
|---|---|
| PostgreSQL | `ALTER VIEW old_name RENAME TO new_name;` |
| MySQL | `RENAME TABLE old_name TO new_name;` |
| SQL Server | `EXEC sp_rename 'old_name', 'new_name';` |
| Oracle (my addition) | `RENAME old_name TO new_name;` |

### Example: rename a report view (PostgreSQL)
A view that totals units sold per product, then gets a clearer name.

```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (
    product_id INT,
    quantity   INT
);
INSERT INTO sales VALUES (101, 5), (102, 3), (101, 7), (103, 2), (102, 4);

CREATE VIEW sales_summary AS
SELECT product_id, SUM(quantity) AS total_quantity
FROM sales
GROUP BY product_id;

ALTER VIEW sales_summary RENAME TO product_sales_summary;

SELECT * FROM product_sales_summary ORDER BY product_id;
-- result:
--  product_id | total_quantity
-- ------------+----------------
--         101 |             12
--         102 |              7
--         103 |              2

-- the old name is gone:
SELECT count(*) FROM information_schema.views WHERE table_name = 'sales_summary';
-- result: 0
```

(my addition) In PostgreSQL you can also rename one **column** of a view: `ALTER VIEW v RENAME COLUMN old_col TO new_col;`

### Why rename a view
- **Adaptability:** the name can follow changes in business rules.
- **Consistency:** names can follow the team's naming standard.
- **Clarity:** a good name makes the schema easier to read.
- **Safe for dependents:** permissions (and in SQL Server, stored procedures that use it) stay in place. In PostgreSQL, other views that use it keep working, because they point to the view's internal id, not its name. (my addition)
- **Faster than drop + create:** no need to rebuild the view and re-grant rights.

**In short:** rename = new name, same view. PostgreSQL: `ALTER VIEW ... RENAME TO ...`.

## ===== Dropping a View =====
`DROP VIEW` deletes **only the view's definition**. The base tables and their data are **not touched**.

When to drop a view:
- It is **no longer needed** (less clutter, less to maintain).
- It shows data that **should not be visible** any more (security).
- You want to **keep only the views that are used**, so the schema is easy to manage.

### Syntax
```sql
-- no-run
DROP VIEW view_name;
DROP VIEW IF EXISTS view_name;              -- no error if it does not exist (my addition)
DROP VIEW view_name CASCADE;                -- also drops views built on it (my addition)
```

| Part | Meaning |
|---|---|
| `DROP VIEW` | removes an existing view |
| `view_name` | the view to delete |

### Example: create three views, then drop two
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (
    staff_id   INT PRIMARY KEY,
    name       TEXT,
    position   TEXT,
    department TEXT,
    salary     INT
);
INSERT INTO staff VALUES
 (1, 'Asha',  'Backend Developer',  'IT',    72000),
 (2, 'Ravi',  'HR Executive',       'HR',    38000),
 (3, 'Neha',  'Frontend Developer', 'IT',    55000),
 (4, 'Karan', 'Sales Manager',      'Sales', 61000);

-- view 1: high earners
CREATE VIEW high_paid_staff AS
SELECT * FROM staff WHERE salary > 60000;

-- view 2: developers only
CREATE VIEW developers AS
SELECT name, position, department FROM staff WHERE position LIKE '%Developer%';

-- view 3: IT department
CREATE VIEW it_staff AS
SELECT * FROM staff WHERE department = 'IT';

-- list the views in the current schema
SELECT table_name FROM information_schema.views
WHERE table_schema = 'public' AND table_name IN ('high_paid_staff', 'developers', 'it_staff')
ORDER BY table_name;
-- result:
--    table_name
-- -----------------
--  developers
--  high_paid_staff
--  it_staff

DROP VIEW high_paid_staff;
DROP VIEW it_staff;

-- check again: only one is left
SELECT table_name FROM information_schema.views
WHERE table_schema = 'public' AND table_name IN ('high_paid_staff', 'developers', 'it_staff');
-- result:
--  table_name
-- ------------
--  developers

SELECT count(*) FROM staff;   -- result: 4   (table data is safe)
```

(my addition) In psql you can also list views with `\dv`.

### Dependent views and CASCADE (my addition)
If another view is built on top of a view, PostgreSQL will not let you drop the lower one without `CASCADE`.

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, department TEXT, salary INT);
INSERT INTO staff VALUES (1, 'Asha', 'IT', 72000), (2, 'Neha', 'IT', 55000);

CREATE VIEW it_staff AS SELECT * FROM staff WHERE department = 'IT';
CREATE VIEW it_high_paid AS SELECT * FROM it_staff WHERE salary > 60000;  -- built on it_staff

-- DROP VIEW it_staff;  would fail:
-- ERROR:  cannot drop view it_staff because other objects depend on it
DROP VIEW it_staff CASCADE;    -- drops it_staff AND it_high_paid

SELECT count(*) FROM information_schema.views
WHERE table_name IN ('it_staff', 'it_high_paid');
-- result: 0
```

**In short:** `DROP VIEW` removes the saved query only; data stays. Use `IF EXISTS` and `CASCADE` when needed.

## ===== Materialized Views (my addition) =====
A **materialized view** runs its query **once** and **stores the result** on disk, like a table. Reading it is fast, but the data is a **snapshot**: it does not change until you **refresh** it.

```
 normal view:        read -> run query on base tables -> result   (always fresh, can be slow)
 materialized view:  read -> stored snapshot                       (fast, may be stale)
                     REFRESH -> run query again -> replace snapshot
```

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (
    order_id    INT PRIMARY KEY,
    customer    TEXT,
    amount      INT
);
INSERT INTO orders VALUES (1, 'Asha', 500), (2, 'Ravi', 300), (3, 'Asha', 200);

CREATE MATERIALIZED VIEW customer_totals AS
SELECT customer, SUM(amount) AS total
FROM orders
GROUP BY customer;

SELECT * FROM customer_totals ORDER BY customer;
-- result:
--  customer | total
-- ----------+-------
--  Asha     |   700
--  Ravi     |   300

INSERT INTO orders VALUES (4, 'Ravi', 1000);
SELECT total FROM customer_totals WHERE customer = 'Ravi';
-- result: 300      <- still the old snapshot!

REFRESH MATERIALIZED VIEW customer_totals;
SELECT total FROM customer_totals WHERE customer = 'Ravi';
-- result: 1300     <- fresh after refresh
```

Useful facts:
1. You can put **indexes** on a materialized view (you cannot on a normal view).
2. `REFRESH MATERIALIZED VIEW name` **locks** it so nobody can read it during the refresh.
3. `REFRESH MATERIALIZED VIEW CONCURRENTLY name` lets readers keep reading, but the view must have a **UNIQUE index** on plain columns.
4. You cannot `INSERT`/`UPDATE` a materialized view directly.
5. Drop it with `DROP MATERIALIZED VIEW name;` and list them with `\dm` in psql.

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id INT PRIMARY KEY, customer TEXT, amount INT);
INSERT INTO orders VALUES (1, 'Asha', 500), (2, 'Ravi', 300);
CREATE MATERIALIZED VIEW customer_totals AS
SELECT customer, SUM(amount) AS total FROM orders GROUP BY customer;

CREATE UNIQUE INDEX customer_totals_uq ON customer_totals (customer);  -- needed for CONCURRENTLY
INSERT INTO orders VALUES (3, 'Neha', 900);
REFRESH MATERIALIZED VIEW CONCURRENTLY customer_totals;

SELECT * FROM customer_totals ORDER BY customer;
-- result:
--  customer | total
-- ----------+-------
--  Asha     |   500
--  Neha     |   900
--  Ravi     |   300
```

| | Normal view | Materialized view |
|---|---|---|
| Stores data? | No, only the query | Yes, the result rows |
| Data freshness | Always current | Only as fresh as the last `REFRESH` |
| Read speed | Same as running the query | Fast (like reading a table) |
| Indexes | Not possible | Possible |
| Writes through it | Yes, if simple | No |
| Good for | Hiding complexity, security | Heavy reports, dashboards |

MySQL has no materialized views; SQL Server has a similar thing called an **indexed view**; Oracle has materialized views with auto-refresh options.

**One line to remember:** a materialized view is a cached query result that you refresh yourself.

## ===== Practice questions =====
1. You created `CREATE VIEW v AS SELECT dept, COUNT(*) AS n FROM emp GROUP BY dept;`. Can you run `UPDATE v SET n = 0;`? Why?
<details><summary>Answer</summary>

No. The view has `GROUP BY` and an aggregate, so it is not automatically updatable. PostgreSQL says *"Views containing GROUP BY are not automatically updatable."* A row of the view does not map to one row of `emp`.
</details>

2. A view is `SELECT * FROM courses WHERE fee > 5000 WITH CHECK OPTION`. What happens with `UPDATE view SET fee = 4000 WHERE course_id = 2;`?
<details><summary>Answer</summary>

It fails with *"new row violates check option"*, because the changed row (fee 4000) would no longer match `fee > 5000`. Without `WITH CHECK OPTION` the update would succeed and the row would vanish from the view.
</details>

3. Write the PostgreSQL command to rename view `sales_summary` to `product_sales_summary`. What is the SQL Server way?
<details><summary>Answer</summary>

PostgreSQL: `ALTER VIEW sales_summary RENAME TO product_sales_summary;`
SQL Server: `EXEC sp_rename 'sales_summary', 'product_sales_summary';`
</details>

4. After `DROP VIEW it_staff;`, is the data in table `staff` lost? When would you choose a materialized view instead of a normal view?
<details><summary>Answer</summary>

No, dropping a view removes only the saved query; `staff` keeps all its rows. Choose a materialized view when the query is heavy (big joins/aggregates), it is read often, and slightly old data is OK (e.g. a daily dashboard). Refresh it on a schedule.
</details>

### One line to remember
A view is a named, saved SELECT: it stores no data (unless materialized), simple ones can be updated, `CREATE OR REPLACE` changes it, `ALTER VIEW ... RENAME TO` renames it, and `DROP VIEW` removes only the definition.
