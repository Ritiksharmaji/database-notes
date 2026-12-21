# What is a View (CREATE VIEW)
> Part of **SQL Views** (GeeksforGeeks SQL tutorial, section 10). Notes are in my own words.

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

## Why use views
| Reason | What it means |
|---|---|
| **Simplify queries** | Write a long join once, then just `SELECT * FROM my_view`. |
| **Control access** | Give a user rights on the view only, so they see some columns/rows, not the whole table. |
| **Stable interface** | Apps read the view; you can change base tables behind it. (my addition) |

## Syntax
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

## Example 1: a simple view (one table, a filter)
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

## Example 2: a view built on a join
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

## A view is always "live" (my addition)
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

---
[Section overview](README.md) · [Quick view](notes.md) | [Updating a View](02-updating-a-view.md) →
