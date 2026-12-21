# SQL Outer Join
> Part of **SQL Joins** (GeeksforGeeks SQL tutorial, section 9). Notes are in my own words.

An **outer join** returns the matching rows **plus** the rows that did not match, filling the missing side with **NULL**. So it keeps more data than an INNER JOIN.

Three kinds:
| Outer join | Keeps unmatched rows from |
|---|---|
| LEFT OUTER JOIN | left table |
| RIGHT OUTER JOIN | right table |
| FULL OUTER JOIN | both tables |

## Sample: employees and departments
```
employees                                  departments
+--------+-------+---------+               +---------+-----------+--------+
| emp_id | name  | dept_id |               | dept_id | dept_name | city   |
+--------+-------+---------+               +---------+-----------+--------+
|  101   | Asha  |   10    |               |   10    | Sales     | Pune   |
|  102   | Ravi  |   20    |               |   20    | IT        | London |
|  103   | Neha  |   20    |               |   30    | HR        | Delhi  |
|  104   | Karan |  NULL   |  <- no dept   |   40    | Legal     | London |  <- no staff
|  105   | Meera |   10    |               +---------+-----------+--------+
+--------+-------+---------+               (HR and Legal have nobody)
```

## LEFT OUTER JOIN — all employees
```sql
DROP TABLE IF EXISTS employees, departments CASCADE;
CREATE TABLE departments (dept_id int PRIMARY KEY, dept_name text, city text);
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int REFERENCES departments);
INSERT INTO departments VALUES (10,'Sales','Pune'), (20,'IT','London'), (30,'HR','Delhi'), (40,'Legal','London');
INSERT INTO employees VALUES (101,'Asha',10), (102,'Ravi',20), (103,'Neha',20), (104,'Karan',NULL), (105,'Meera',10);

SELECT e.name, e.dept_id, d.dept_name
FROM employees e
LEFT OUTER JOIN departments d ON e.dept_id = d.dept_id
ORDER BY e.emp_id;
--  name  | dept_id | dept_name
-- -------+---------+-----------
--  Asha  |      10 | Sales
--  Ravi  |      20 | IT
--  Neha  |      20 | IT
--  Karan |         |
--  Meera |      10 | Sales
```

## RIGHT OUTER JOIN — all departments
```sql
DROP TABLE IF EXISTS employees, departments CASCADE;
CREATE TABLE departments (dept_id int PRIMARY KEY, dept_name text, city text);
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int REFERENCES departments);
INSERT INTO departments VALUES (10,'Sales','Pune'), (20,'IT','London'), (30,'HR','Delhi'), (40,'Legal','London');
INSERT INTO employees VALUES (101,'Asha',10), (102,'Ravi',20), (103,'Neha',20), (104,'Karan',NULL), (105,'Meera',10);

SELECT e.name, d.dept_id, d.dept_name
FROM employees e
RIGHT OUTER JOIN departments d ON e.dept_id = d.dept_id
ORDER BY d.dept_id, e.name;
--  name  | dept_id | dept_name
-- -------+---------+-----------
--  Asha  |      10 | Sales
--  Meera |      10 | Sales
--  Neha  |      20 | IT
--  Ravi  |      20 | IT
--        |      30 | HR
--        |      40 | Legal
```

## FULL OUTER JOIN — everybody and every department
```sql
DROP TABLE IF EXISTS employees, departments CASCADE;
CREATE TABLE departments (dept_id int PRIMARY KEY, dept_name text, city text);
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int REFERENCES departments);
INSERT INTO departments VALUES (10,'Sales','Pune'), (20,'IT','London'), (30,'HR','Delhi'), (40,'Legal','London');
INSERT INTO employees VALUES (101,'Asha',10), (102,'Ravi',20), (103,'Neha',20), (104,'Karan',NULL), (105,'Meera',10);

SELECT e.name, d.dept_name
FROM employees e
FULL OUTER JOIN departments d ON e.dept_id = d.dept_id
ORDER BY d.dept_id NULLS LAST, e.name;
--  name  | dept_name
-- -------+-----------
--  Asha  | Sales
--  Meera | Sales
--  Neha  | IT
--  Ravi  | IT
--        | HR
--        | Legal
--  Karan |
```
FULL JOIN works in PostgreSQL, SQL Server and Oracle — **not in MySQL**.

**In short:** "outer" = keep the rows that did not match and fill the gaps with NULL.

---
← [SQL Joins (INNER, LEFT, RIGHT, FULL, NATURAL)](01-sql-joins.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL LEFT JOIN](03-sql-left-join.md) →
