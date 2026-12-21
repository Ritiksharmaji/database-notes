# SQL Subqueries
> Source topics: GeeksforGeeks SQL tutorial, section 12. Notes are in my own words.

All runnable examples are written for **PostgreSQL 17**. Each ```sql block creates its own tables, so you can run any block alone in an empty database.

## ===== What is a Subquery =====
A **subquery** (also called an **inner query** or **nested query**) is a SELECT written **inside another SQL statement**. The statement around it is the **outer query**. The result of the inner query is used by the outer one.

We use subqueries to:
- **Filter** rows using a value or list that another query finds (e.g. "above the average").
- Do a **multi-step** question in **one statement**, instead of running two queries by hand.

### First example: students who scored above the class average
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name       TEXT,
    score      INT
);
INSERT INTO students VALUES
 (1, 'Asha', 82), (2, 'Ravi', 64), (3, 'Neha', 91), (4, 'Karan', 55), (5, 'Pooja', 73);

SELECT * FROM students
WHERE score > (SELECT AVG(score) FROM students)
ORDER BY student_id;
-- the inner query gives the average: (82+64+91+55+73)/5 = 73
-- result:
--  student_id | name | score
-- ------------+------+-------
--           1 | Asha |    82
--           3 | Neha |    91
```

How it runs:
1. The inner query `SELECT AVG(score) FROM students` returns **73**.
2. The outer query becomes `WHERE score > 73` and returns Asha and Neha.

### Syntax
The most common form (subquery in WHERE):

```sql
-- no-run
-- syntax template
SELECT column_name
FROM table_name
WHERE column_name operator (SELECT column_name
                            FROM table_name
                            WHERE condition);
```

Rules (some are my addition):
- A subquery is always written in **parentheses** `( )`.
- There is **no single fixed syntax**: a subquery can sit in **SELECT, FROM, WHERE and HAVING** (and inside INSERT / UPDATE / DELETE).
- A subquery in `FROM` **must have an alias** in most databases (PostgreSQL 16+ allows leaving it out, but always give one). (my addition)
- `ORDER BY` inside a subquery usually has no effect on the final order; sort in the **outer** query. (my addition)

## ===== Where a Subquery Can Go =====
| Clause | What the subquery does there |
|---|---|
| **SELECT** | computes an extra **column** value for each row (must return one value) |
| **WHERE** | gives values to **filter** the outer rows |
| **FROM** | acts as a **temporary table** (a **derived table**) |
| **HAVING** | gives a value to **filter groups** after `GROUP BY` |

One example of each, on the same table:

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (
    staff_id   INT PRIMARY KEY,
    name       TEXT,
    department TEXT,
    salary     INT
);
INSERT INTO staff VALUES
 (1, 'Asha', 'IT', 70000), (2, 'Ravi', 'IT', 50000), (3, 'Neha', 'HR', 45000),
 (4, 'Karan', 'HR', 35000), (5, 'Pooja', 'Sales', 60000);

-- 1) in SELECT: show each salary next to the company average
SELECT name, salary,
       (SELECT AVG(salary) FROM staff)::int AS company_avg
FROM staff ORDER BY staff_id;
-- result:
--  name  | salary | company_avg
-- -------+--------+-------------
--  Asha  |  70000 |       52000
--  Ravi  |  50000 |       52000
--  Neha  |  45000 |       52000
--  Karan |  35000 |       52000
--  Pooja |  60000 |       52000

-- 2) in WHERE: who earns more than Ravi?
SELECT name FROM staff
WHERE salary > (SELECT salary FROM staff WHERE name = 'Ravi')
ORDER BY name;
-- result: Asha, Pooja

-- 3) in FROM: average of department totals
SELECT AVG(dept_total)::int AS avg_dept_total
FROM (SELECT department, SUM(salary) AS dept_total
      FROM staff GROUP BY department) AS t;
-- result: 86667      -- (120000 + 80000 + 60000) / 3

-- 4) in HAVING: departments whose average is above the company average
SELECT department, AVG(salary)::int AS dept_avg
FROM staff
GROUP BY department
HAVING AVG(salary) > (SELECT AVG(salary) FROM staff)
ORDER BY department;
-- result:
--  department | dept_avg
-- ------------+----------
--  IT         |    60000
--  Sales      |    60000
```

## ===== Types of Subqueries =====
| Type | Returns | Used with | Runs |
|---|---|---|---|
| **Single-row** (scalar) | at most **one row** | `=`, `<`, `>`, `<=`, `>=`, `<>` | once |
| **Multi-row** | **many rows** | `IN`, `NOT IN`, `ANY`, `ALL`, `EXISTS` | once |
| **Correlated** | depends on the outer row | any of the above | **once per outer row** |

(Some books also name a **multi-column** subquery, e.g. `WHERE (a, b) IN (SELECT x, y ...)`. (my addition))

The examples below use these two tables:

```
 departments                         employees
 +---------+-----------+--------+    +--------+-------+---------+--------+
 | dept_id | dept_name | city   |    | emp_id | name  | dept_id | salary |
 +---------+-----------+--------+    +--------+-------+---------+--------+
 |   10    | IT        | Pune   |    |   1    | Asha  |   10    | 90000  |
 |   20    | HR        | Delhi  |    |   2    | Ravi  |   10    | 60000  |
 |   30    | Sales     | Pune   |    |   3    | Neha  |   20    | 50000  |
 +---------+-----------+--------+    |   4    | Karan |   20    | 40000  |
                                     |   5    | Pooja |   30    | 90000  |
                                     |   6    | Imran |   30    | 50000  |
                                     +--------+-------+---------+--------+
```

### Single-row subquery
Returns **one row**. With a plain comparison operator (`=`, `>` ...) it must also return **one column**.

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name TEXT, city TEXT);
CREATE TABLE employees (emp_id INT PRIMARY KEY, name TEXT, dept_id INT REFERENCES departments, salary INT);
INSERT INTO departments VALUES (10, 'IT', 'Pune'), (20, 'HR', 'Delhi'), (30, 'Sales', 'Pune');
INSERT INTO employees VALUES
 (1, 'Asha', 10, 90000), (2, 'Ravi', 10, 60000), (3, 'Neha', 20, 50000),
 (4, 'Karan', 20, 40000), (5, 'Pooja', 30, 90000), (6, 'Imran', 30, 50000);

-- who has the highest salary? (could be more than one person)
SELECT * FROM employees
WHERE salary = (SELECT MAX(salary) FROM employees)
ORDER BY emp_id;
-- result:
--  emp_id | name  | dept_id | salary
-- --------+-------+---------+--------
--       1 | Asha  |      10 |  90000
--       5 | Pooja |      30 |  90000
```

If a "single-row" subquery returns **more than one row**, you get an error (my addition):

```sql
-- no-run
-- same tables as above; two departments are in Pune
SELECT * FROM employees
WHERE dept_id = (SELECT dept_id FROM departments WHERE city = 'Pune');
-- ERROR:  more than one row returned by a subquery used as an expression
```

Fix: use `IN` instead of `=` (that makes it a multi-row subquery).

### Multi-row subquery
Returns **many rows**, so you need an operator that works with a list: `IN`, `ANY`, `ALL`.

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name TEXT, city TEXT);
CREATE TABLE employees (emp_id INT PRIMARY KEY, name TEXT, dept_id INT REFERENCES departments, salary INT);
INSERT INTO departments VALUES (10, 'IT', 'Pune'), (20, 'HR', 'Delhi'), (30, 'Sales', 'Pune');
INSERT INTO employees VALUES
 (1, 'Asha', 10, 90000), (2, 'Ravi', 10, 60000), (3, 'Neha', 20, 50000),
 (4, 'Karan', 20, 40000), (5, 'Pooja', 30, 90000), (6, 'Imran', 30, 50000);

-- employees working in any department located in Pune
SELECT name FROM employees
WHERE dept_id IN (SELECT dept_id FROM departments WHERE city = 'Pune')
ORDER BY name;
-- inner query returns (10, 30)
-- result: Asha, Imran, Pooja, Ravi
```

### Correlated subquery
The inner query **uses a column of the outer row**, so it cannot run alone. It is run **again for every outer row**, which can be **slow** on large tables.

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name TEXT, city TEXT);
CREATE TABLE employees (emp_id INT PRIMARY KEY, name TEXT, dept_id INT REFERENCES departments, salary INT);
INSERT INTO departments VALUES (10, 'IT', 'Pune'), (20, 'HR', 'Delhi'), (30, 'Sales', 'Pune');
INSERT INTO employees VALUES
 (1, 'Asha', 10, 90000), (2, 'Ravi', 10, 60000), (3, 'Neha', 20, 50000),
 (4, 'Karan', 20, 40000), (5, 'Pooja', 30, 90000), (6, 'Imran', 30, 50000);

-- employees who earn more than the average of THEIR OWN department
SELECT e.name, e.dept_id, e.salary
FROM employees e
WHERE e.salary > (SELECT AVG(x.salary)
                  FROM employees x
                  WHERE x.dept_id = e.dept_id)   -- e.dept_id comes from the outer row
ORDER BY e.dept_id;
-- dept averages: 10 -> 75000, 20 -> 45000, 30 -> 70000
-- result:
--  name  | dept_id | salary
-- -------+---------+--------
--  Asha  |      10 |  90000
--  Neha  |      20 |  50000
--  Pooja |      30 |  90000
```

## ===== Subquery Examples: WHERE, FROM and JOIN =====
Two tables about students: which **section** they are in, and their **contact info**.

```
 student_section            student_info
 +---------+---------+      +---------+-------+----------+------------+
 | roll_no | section |      | roll_no | name  | city     | phone      |
 +---------+---------+      +---------+-------+----------+------------+
 |   1     |   A     |      |   1     | Asha  | Thane    | 9000000001 |
 |   2     |   B     |      |   2     | Ravi  | Delhi    | 9000000002 |
 |   3     |   A     |      |   3     | Neha  | Trichy   | 9000000003 |
 |   4     |   B     |      |   4     | Karan | Tumkur   | 9000000004 |
 |   5     |   A     |      |   5     | Pooja | Agra     | 9000000005 |
 +---------+---------+      +---------+-------+----------+------------+
```

```sql
DROP TABLE IF EXISTS student_section CASCADE;
DROP TABLE IF EXISTS student_info CASCADE;
CREATE TABLE student_section (roll_no INT PRIMARY KEY, section CHAR(1));
CREATE TABLE student_info (roll_no INT PRIMARY KEY, name TEXT, city TEXT, phone TEXT);
INSERT INTO student_section VALUES (1, 'A'), (2, 'B'), (3, 'A'), (4, 'B'), (5, 'A');
INSERT INTO student_info VALUES
 (1, 'Asha',  'Thane',  '9000000001'),
 (2, 'Ravi',  'Delhi',  '9000000002'),
 (3, 'Neha',  'Trichy', '9000000003'),
 (4, 'Karan', 'Tumkur', '9000000004'),
 (5, 'Pooja', 'Agra',   '9000000005');

-- Example 1: subquery in WHERE -> contact details of section A students
SELECT name, city, phone
FROM student_info
WHERE roll_no IN (SELECT roll_no FROM student_section WHERE section = 'A')
ORDER BY name;
-- result:
--  name  |  city  |   phone
-- -------+--------+------------
--  Asha  | Thane  | 9000000001
--  Neha  | Trichy | 9000000003
--  Pooja | Agra   | 9000000005

-- Example 2: subquery in FROM (derived table) -> students from a city starting with 'T'
SELECT t.name, t.phone
FROM (SELECT name, city, phone FROM student_info) AS t
WHERE t.city LIKE 'T%'
ORDER BY t.name;
-- result:
--  name  |   phone
-- -------+------------
--  Asha  | 9000000001
--  Karan | 9000000004
--  Neha  | 9000000003

-- Example 3: JOIN with a subquery -> name, city and section of section A students
SELECT si.name, si.city, sa.section
FROM student_info si
INNER JOIN (SELECT roll_no, section
            FROM student_section
            WHERE section = 'A') AS sa
        ON si.roll_no = sa.roll_no
ORDER BY si.name;
-- result:
--  name  |  city  | section
-- -------+--------+---------
--  Asha  | Thane  | A
--  Neha  | Trichy | A
--  Pooja | Agra   | A
```

(Example 2 is only to show the shape. In real code a plain `WHERE city LIKE 'T%'` on the table is simpler. A derived table is useful when the inner query **aggregates** or **joins** first.)

## ===== Correlated Subqueries in Detail =====
A **correlated subquery** refers to a column from the outer query. So its result is **different for each outer row**, and it is evaluated **once per row** of the outer query.

### How it works (step by step)
1. Take **one row** from the outer query.
2. Run the subquery, using that row's values.
3. Use the subquery's answer to decide about that row (keep / drop / update ...).
4. Go to the next outer row and repeat.

```
 outer row: Asha (dept 10)  --> inner: AVG(salary) WHERE dept_id = 10 --> 75000 --> 90000 > 75000 keep
 outer row: Ravi (dept 10)  --> inner: AVG(salary) WHERE dept_id = 10 --> 75000 --> 60000 > 75000 drop
 outer row: Neha (dept 20)  --> inner: AVG(salary) WHERE dept_id = 20 --> 45000 --> 50000 > 45000 keep
 ...
```

### Syntax
```sql
-- no-run
-- syntax template
SELECT column1, column2, ...
FROM table1 outer_alias
WHERE column1 operator (SELECT column1
                        FROM table2
                        WHERE table2.expr = outer_alias.expr);
```

(my addition) Modern optimizers (PostgreSQL included) often **rewrite** a correlated subquery into a join, so "once per row" is the **meaning**, not always the real execution.

The examples use these tables (note `manager_id`: who is the boss of whom):

```
 departments                    employees
 +---------+-------------+      +--------+-------+---------+--------+------------+
 | dept_id | dept_name   |      | emp_id | name  | dept_id | salary | manager_id |
 +---------+-------------+      +--------+-------+---------+--------+------------+
 |  101    | Engineering |      |   1    | Asha  |  101    | 95000  |   NULL     |
 |  102    | Marketing   |      |   2    | Ravi  |  101    | 70000  |    1       |
 |  103    | Legal       |      |   3    | Neha  |  101    | 64000  |    1       |
 +---------+-------------+      |   4    | Karan |  102    | 58000  |   NULL     |
                                |   5    | Pooja |  102    | 52000  |    4       |
                                +--------+-------+---------+--------+------------+
```

### Example 1: compare each row with its own group
```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name TEXT);
CREATE TABLE employees (
    emp_id INT PRIMARY KEY, name TEXT, dept_id INT REFERENCES departments,
    salary NUMERIC(10,2), manager_id INT REFERENCES employees(emp_id));
INSERT INTO departments VALUES (101, 'Engineering'), (102, 'Marketing'), (103, 'Legal');
INSERT INTO employees VALUES
 (1, 'Asha', 101, 95000, NULL), (2, 'Ravi', 101, 70000, 1), (3, 'Neha', 101, 64000, 1),
 (4, 'Karan', 102, 58000, NULL), (5, 'Pooja', 102, 52000, 4);

SELECT e.name, e.salary, e.dept_id
FROM employees e
WHERE e.salary > (SELECT AVG(x.salary) FROM employees x WHERE x.dept_id = e.dept_id)
ORDER BY e.dept_id;
-- dept 101 avg = 76333.33, dept 102 avg = 55000
-- result:
--  name  |  salary  | dept_id
-- -------+----------+---------
--  Asha  | 95000.00 |     101
--  Karan | 58000.00 |     102
```

### Example 2: correlated subquery in UPDATE
Set the salary of everyone in department 101 to their **department average**, rounded to 2 decimals.

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name TEXT);
CREATE TABLE employees (
    emp_id INT PRIMARY KEY, name TEXT, dept_id INT REFERENCES departments,
    salary NUMERIC(10,2), manager_id INT REFERENCES employees(emp_id));
INSERT INTO departments VALUES (101, 'Engineering'), (102, 'Marketing'), (103, 'Legal');
INSERT INTO employees VALUES
 (1, 'Asha', 101, 95000, NULL), (2, 'Ravi', 101, 70000, 1), (3, 'Neha', 101, 64000, 1),
 (4, 'Karan', 102, 58000, NULL), (5, 'Pooja', 102, 52000, 4);

UPDATE employees e
SET salary = (SELECT ROUND(AVG(x.salary), 2)
              FROM employees x
              WHERE x.dept_id = e.dept_id)
WHERE e.dept_id = 101;

SELECT name, dept_id, salary FROM employees ORDER BY emp_id;
-- result:
--  name  | dept_id |  salary
-- -------+---------+----------
--  Asha  |     101 | 76333.33
--  Ravi  |     101 | 76333.33
--  Neha  |     101 | 76333.33
--  Karan |     102 | 58000.00
--  Pooja |     102 | 52000.00
```

The subquery sees the table **as it was before** the UPDATE started, so all three get the same average.

### Example 3: subquery in DELETE
Delete the employees of department 101 who are **not managers** (nobody reports to them).

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name TEXT);
CREATE TABLE employees (
    emp_id INT PRIMARY KEY, name TEXT, dept_id INT REFERENCES departments,
    salary NUMERIC(10,2), manager_id INT REFERENCES employees(emp_id));
INSERT INTO departments VALUES (101, 'Engineering'), (102, 'Marketing'), (103, 'Legal');
INSERT INTO employees VALUES
 (1, 'Asha', 101, 95000, NULL), (2, 'Ravi', 101, 70000, 1), (3, 'Neha', 101, 64000, 1),
 (4, 'Karan', 102, 58000, NULL), (5, 'Pooja', 102, 52000, 4);

DELETE FROM employees e
WHERE e.dept_id = 101
  AND NOT EXISTS (SELECT 1 FROM employees sub WHERE sub.manager_id = e.emp_id);

SELECT name FROM employees ORDER BY emp_id;
-- result: Asha, Karan, Pooja      (Ravi and Neha were removed)
```

Note: a DELETE like `WHERE emp_id IN (SELECT emp_id FROM employees WHERE dept_id = 101)` also works, but that inner query does **not** use the outer row, so it is a **normal (non-correlated)** subquery. The version above is truly correlated because of `sub.manager_id = e.emp_id`.

### Example 4: EXISTS: find managers
`EXISTS (subquery)` is **TRUE** if the subquery returns **at least one row** (the values do not matter, so people write `SELECT 1`).

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name TEXT);
CREATE TABLE employees (
    emp_id INT PRIMARY KEY, name TEXT, dept_id INT REFERENCES departments,
    salary NUMERIC(10,2), manager_id INT REFERENCES employees(emp_id));
INSERT INTO departments VALUES (101, 'Engineering'), (102, 'Marketing'), (103, 'Legal');
INSERT INTO employees VALUES
 (1, 'Asha', 101, 95000, NULL), (2, 'Ravi', 101, 70000, 1), (3, 'Neha', 101, 64000, 1),
 (4, 'Karan', 102, 58000, NULL), (5, 'Pooja', 102, 52000, 4);

-- employees who have at least one person reporting to them
SELECT m.emp_id, m.name
FROM employees m
WHERE EXISTS (SELECT 1 FROM employees e WHERE e.manager_id = m.emp_id)
ORDER BY m.emp_id;
-- result:
--  emp_id | name
-- --------+-------
--       1 | Asha
--       4 | Karan
```

### Example 5: NOT EXISTS: departments with no employees
`NOT EXISTS` is TRUE when the subquery returns **no rows**. Great for "find what has no match".

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name TEXT);
CREATE TABLE employees (
    emp_id INT PRIMARY KEY, name TEXT, dept_id INT REFERENCES departments,
    salary NUMERIC(10,2), manager_id INT REFERENCES employees(emp_id));
INSERT INTO departments VALUES (101, 'Engineering'), (102, 'Marketing'), (103, 'Legal');
INSERT INTO employees VALUES
 (1, 'Asha', 101, 95000, NULL), (2, 'Ravi', 101, 70000, 1), (3, 'Neha', 101, 64000, 1),
 (4, 'Karan', 102, 58000, NULL), (5, 'Pooja', 102, 52000, 4);

SELECT d.dept_id, d.dept_name
FROM departments d
WHERE NOT EXISTS (SELECT 1 FROM employees e WHERE e.dept_id = d.dept_id);
-- result:
--  dept_id | dept_name
-- ---------+-----------
--      103 | Legal
```

### Nested (independent) vs correlated subqueries
| | Nested / independent | Correlated |
|---|---|---|
| **Runs** | **once**, before the outer query uses it | **once per outer row** (logically) |
| **Depends on outer query?** | No, you can run it alone | Yes, it uses outer columns |
| **Speed** | usually faster on big data | can be slower (repeated work) |
| **Example** | `WHERE dept_id IN (SELECT dept_id FROM departments WHERE city = 'Pune')` | `WHERE salary > (SELECT AVG(salary) FROM employees x WHERE x.dept_id = e.dept_id)` |

**In short:** if the inner query mentions the outer table's alias, it is correlated.

## ===== Nested Queries and Their Operators =====
A **nested query** is a query inside another. For an **independent** nested query the inner part runs **first** and hands its result to the outer part. Nested queries are used to **filter**, **update** and **read** data across related tables.

Example tables: students, courses, and who is enrolled in what.

```
 student                                         course              student_course
 +------+-------+--------+-----------+-----+     +------+-------+    +------+------+
 | s_id | name  | city   | phone     | age |     | c_id | title |    | s_id | c_id |
 +------+-------+--------+-----------+-----+     +------+-------+    +------+------+
 |  S1  | Asha  | Pune   | 900000011 | 19  |     |  C1  | DSA   |    |  S1  |  C1  |
 |  S2  | Ravi  | Indore | 900000012 | 21  |     |  C2  | DBMS  |    |  S1  |  C3  |
 |  S3  | Neha  | Pune   | 900000013 | 22  |     |  C3  | OS    |    |  S2  |  C2  |
 |  S4  | Karan | Nagpur | 900000014 | 20  |     +------+-------+    |  S3  |  C3  |
 |  S5  | Pooja | Indore | 900000015 | 23  |                         |  S4  |  C1  |
 +------+-------+--------+-----------+-----+                         +------+------+
                                                                     (S5 has no course)
```

### Two kinds
| Kind | Inner query | Typical operators |
|---|---|---|
| **Independent** | runs on its own, result used directly | `IN`, `NOT IN`, `ANY`, `ALL` |
| **Correlated** | uses outer columns, runs per outer row | `EXISTS`, `NOT EXISTS`, comparisons |

### Independent example: build it in steps (IN)
Goal: ids of students enrolled in **DSA or DBMS**.

```sql
DROP TABLE IF EXISTS student_course CASCADE;
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS course CASCADE;
CREATE TABLE student (s_id TEXT PRIMARY KEY, name TEXT, city TEXT, phone TEXT, age INT);
CREATE TABLE course (c_id TEXT PRIMARY KEY, title TEXT);
CREATE TABLE student_course (s_id TEXT REFERENCES student, c_id TEXT REFERENCES course);
INSERT INTO student VALUES
 ('S1', 'Asha', 'Pune', '900000011', 19), ('S2', 'Ravi', 'Indore', '900000012', 21),
 ('S3', 'Neha', 'Pune', '900000013', 22), ('S4', 'Karan', 'Nagpur', '900000014', 20),
 ('S5', 'Pooja', 'Indore', '900000015', 23);
INSERT INTO course VALUES ('C1', 'DSA'), ('C2', 'DBMS'), ('C3', 'OS');
INSERT INTO student_course VALUES ('S1', 'C1'), ('S1', 'C3'), ('S2', 'C2'), ('S3', 'C3'), ('S4', 'C1');

-- step 1: which course ids are DSA or DBMS?
SELECT c_id FROM course WHERE title IN ('DSA', 'DBMS') ORDER BY c_id;
-- result: C1, C2

-- step 2: put step 1 inside -> which students take those courses?
SELECT s_id FROM student_course
WHERE c_id IN (SELECT c_id FROM course WHERE title IN ('DSA', 'DBMS'))
ORDER BY s_id;
-- result: S1, S2, S4
```

### Correlated example (EXISTS)
Goal: names of students enrolled in course **C1**.

```sql
DROP TABLE IF EXISTS student_course CASCADE;
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS course CASCADE;
CREATE TABLE student (s_id TEXT PRIMARY KEY, name TEXT, city TEXT, phone TEXT, age INT);
CREATE TABLE course (c_id TEXT PRIMARY KEY, title TEXT);
CREATE TABLE student_course (s_id TEXT REFERENCES student, c_id TEXT REFERENCES course);
INSERT INTO student VALUES
 ('S1', 'Asha', 'Pune', '900000011', 19), ('S2', 'Ravi', 'Indore', '900000012', 21),
 ('S3', 'Neha', 'Pune', '900000013', 22), ('S4', 'Karan', 'Nagpur', '900000014', 20),
 ('S5', 'Pooja', 'Indore', '900000015', 23);
INSERT INTO course VALUES ('C1', 'DSA'), ('C2', 'DBMS'), ('C3', 'OS');
INSERT INTO student_course VALUES ('S1', 'C1'), ('S1', 'C3'), ('S2', 'C2'), ('S3', 'C3'), ('S4', 'C1');

SELECT s.name
FROM student s
WHERE EXISTS (SELECT 1
              FROM student_course sc
              WHERE sc.s_id = s.s_id      -- link to the outer row
                AND sc.c_id = 'C1')
ORDER BY s.name;
-- for each student, the inner query checks "is there an enrolment in C1 for this student?"
-- result: Asha, Karan
```

### Operator 1: IN
`x IN (subquery)` is TRUE if `x` **equals any value** in the list. It replaces a long chain of `OR`s.

Three levels deep: **names** of students in DSA or DBMS.

```sql
DROP TABLE IF EXISTS student_course CASCADE;
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS course CASCADE;
CREATE TABLE student (s_id TEXT PRIMARY KEY, name TEXT, city TEXT, phone TEXT, age INT);
CREATE TABLE course (c_id TEXT PRIMARY KEY, title TEXT);
CREATE TABLE student_course (s_id TEXT REFERENCES student, c_id TEXT REFERENCES course);
INSERT INTO student VALUES
 ('S1', 'Asha', 'Pune', '900000011', 19), ('S2', 'Ravi', 'Indore', '900000012', 21),
 ('S3', 'Neha', 'Pune', '900000013', 22), ('S4', 'Karan', 'Nagpur', '900000014', 20),
 ('S5', 'Pooja', 'Indore', '900000015', 23);
INSERT INTO course VALUES ('C1', 'DSA'), ('C2', 'DBMS'), ('C3', 'OS');
INSERT INTO student_course VALUES ('S1', 'C1'), ('S1', 'C3'), ('S2', 'C2'), ('S3', 'C3'), ('S4', 'C1');

SELECT name FROM student
WHERE s_id IN (                              -- level 1: students
    SELECT s_id FROM student_course
    WHERE c_id IN (                          -- level 2: enrolments
        SELECT c_id FROM course              -- level 3: courses
        WHERE title IN ('DSA', 'DBMS')))
ORDER BY name;
-- level 3 -> C1, C2 ; level 2 -> S1, S2, S4 ; level 1 -> names
-- result: Asha, Karan, Ravi
```

### Operator 2: NOT IN
`x NOT IN (subquery)` keeps rows whose value is **not** in the list.

```sql
DROP TABLE IF EXISTS student_course CASCADE;
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS course CASCADE;
CREATE TABLE student (s_id TEXT PRIMARY KEY, name TEXT, city TEXT, phone TEXT, age INT);
CREATE TABLE course (c_id TEXT PRIMARY KEY, title TEXT);
CREATE TABLE student_course (s_id TEXT REFERENCES student, c_id TEXT REFERENCES course);
INSERT INTO student VALUES
 ('S1', 'Asha', 'Pune', '900000011', 19), ('S2', 'Ravi', 'Indore', '900000012', 21),
 ('S3', 'Neha', 'Pune', '900000013', 22), ('S4', 'Karan', 'Nagpur', '900000014', 20),
 ('S5', 'Pooja', 'Indore', '900000015', 23);
INSERT INTO course VALUES ('C1', 'DSA'), ('C2', 'DBMS'), ('C3', 'OS');
INSERT INTO student_course VALUES ('S1', 'C1'), ('S1', 'C3'), ('S2', 'C2'), ('S3', 'C3'), ('S4', 'C1');

-- students NOT enrolled in DSA or DBMS
SELECT s_id FROM student
WHERE s_id NOT IN (SELECT s_id FROM student_course
                   WHERE c_id IN (SELECT c_id FROM course WHERE title IN ('DSA', 'DBMS')))
ORDER BY s_id;
-- result: S3, S5
```

**The NULL trap.** If the subquery returns even **one NULL**, `NOT IN` returns **no rows at all**. Reason: `x NOT IN (a, NULL)` means `x <> a AND x <> NULL`, and `x <> NULL` is **UNKNOWN**, never TRUE.

```sql
DROP TABLE IF EXISTS student_course CASCADE;
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (s_id TEXT PRIMARY KEY, name TEXT);
CREATE TABLE student_course (s_id TEXT, c_id TEXT);
INSERT INTO student VALUES ('S1', 'Asha'), ('S2', 'Ravi'), ('S3', 'Neha');
INSERT INTO student_course VALUES ('S1', 'C1'), (NULL, 'C2');   -- a row with NULL s_id

-- wrong: returns nothing because of the NULL
SELECT name FROM student
WHERE s_id NOT IN (SELECT s_id FROM student_course);
-- result: (0 rows)

-- fix 1: filter NULLs out inside the subquery
SELECT name FROM student
WHERE s_id NOT IN (SELECT s_id FROM student_course WHERE s_id IS NOT NULL)
ORDER BY name;
-- result: Neha, Ravi

-- fix 2 (my addition, usually best): NOT EXISTS is NULL-safe
SELECT name FROM student s
WHERE NOT EXISTS (SELECT 1 FROM student_course sc WHERE sc.s_id = s.s_id)
ORDER BY name;
-- result: Neha, Ravi
```

### Operator 3: ANY
`x op ANY (subquery)` is TRUE if the comparison is TRUE for **at least one** value in the list. `op` can be `=`, `<>`, `<`, `>`, `<=`, `>=`. (`= ANY` is the same as `IN`.)

### Operator 4: ALL
`x op ALL (subquery)` is TRUE only if the comparison is TRUE for **every** value in the list.

```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (s_id TEXT PRIMARY KEY, name TEXT, city TEXT, age INT);
INSERT INTO student VALUES
 ('S1', 'Asha', 'Pune', 19), ('S2', 'Ravi', 'Indore', 21), ('S3', 'Neha', 'Pune', 22),
 ('S4', 'Karan', 'Nagpur', 20), ('S5', 'Pooja', 'Indore', 23);

-- ages of Pune students: 19, 22

-- ANY: older than AT LEAST ONE Pune student (i.e. older than 19, the minimum)
SELECT name, age FROM student
WHERE age > ANY (SELECT age FROM student WHERE city = 'Pune')
ORDER BY age;
-- result:
--  name  | age
-- -------+-----
--  Karan |  20
--  Ravi  |  21
--  Neha  |  22
--  Pooja |  23

-- ALL: older than EVERY Pune student (i.e. older than 22, the maximum)
SELECT name, age FROM student
WHERE age > ALL (SELECT age FROM student WHERE city = 'Pune')
ORDER BY age;
-- result:
--  name  | age
-- -------+-----
--  Pooja |  23
```

Quick table (my addition):
| Written as | Means the same as |
|---|---|
| `x > ANY (list)` | `x > MIN(list)` |
| `x > ALL (list)` | `x > MAX(list)` |
| `x < ANY (list)` | `x < MAX(list)` |
| `x < ALL (list)` | `x < MIN(list)` |
| `x = ANY (list)` | `x IN (list)` |
| `x <> ALL (list)` | `x NOT IN (list)` |

Edge case (my addition): if the list is **empty**, `ALL` is **TRUE** and `ANY` is **FALSE**.

## ===== Subquery or JOIN? (my addition) =====
Many subqueries can be rewritten as joins, and the result is the same.

| Use a subquery when | Use a JOIN when |
|---|---|
| you only **filter** by another table (`IN`, `EXISTS`) | you need **columns from both** tables in the output |
| you compare with an **aggregate** (avg, max) | the relationship is a simple key match |
| "does **not** exist" questions (`NOT EXISTS`) | you want to avoid repeated work on big tables |

Watch out: a `JOIN` to a "many" side can **duplicate** rows; `IN` / `EXISTS` never duplicates the outer row.

## ===== Mini project: Employee Performance Analysis =====
A small HR database: departments with a **salary budget**, employees with a **manager**, and yearly **performance ratings** (1.0 to 5.0). We answer ten HR questions, each using a subquery.

```
 perf_departments 1 ---< perf_employees 1 ---< perf_reviews
   (dept_id)              (emp_id, dept_id,      (emp_id, review_year, rating)
                           manager_id -> emp_id)
```

The whole project is one block so it runs on its own.

```sql
DROP TABLE IF EXISTS perf_reviews CASCADE;
DROP TABLE IF EXISTS perf_employees CASCADE;
DROP TABLE IF EXISTS perf_departments CASCADE;

CREATE TABLE perf_departments (
    dept_id   INT PRIMARY KEY,
    dept_name TEXT NOT NULL,
    budget    INT NOT NULL            -- yearly salary budget
);
CREATE TABLE perf_employees (
    emp_id     INT PRIMARY KEY,
    name       TEXT NOT NULL,
    dept_id    INT REFERENCES perf_departments(dept_id),
    manager_id INT REFERENCES perf_employees(emp_id),
    salary     INT NOT NULL,          -- yearly salary
    hire_date  DATE NOT NULL
);
CREATE TABLE perf_reviews (
    emp_id      INT REFERENCES perf_employees(emp_id),
    review_year INT,
    rating      NUMERIC(2,1),         -- 1.0 (poor) .. 5.0 (excellent)
    PRIMARY KEY (emp_id, review_year)
);

INSERT INTO perf_departments VALUES
 (1, 'Engineering', 3600000),
 (2, 'Sales',       1500000),
 (3, 'HR',           900000),
 (4, 'Design',       500000);

INSERT INTO perf_employees VALUES
 (1, 'Asha',   1, NULL, 1500000, '2018-03-01'),
 (2, 'Ravi',   1, 1,     900000, '2020-07-15'),
 (3, 'Neha',   1, 1,     650000, '2022-01-10'),
 (4, 'Karan',  2, NULL,  800000, '2019-05-20'),
 (5, 'Pooja',  2, 4,     450000, '2023-02-01'),
 (6, 'Imran',  2, 4,     400000, '2021-11-11'),
 (7, 'Meera',  3, NULL,  600000, '2017-09-01'),
 (8, 'Vikram', 3, 7,     350000, '2024-04-01'),
 (9, 'Sara',   1, 1,     500000, '2025-06-01');

INSERT INTO perf_reviews VALUES
 (1, 2025, 4.5), (1, 2026, 4.6),
 (2, 2025, 3.8), (2, 2026, 4.2),
 (3, 2025, 4.0), (3, 2026, 4.8),
 (4, 2025, 3.5), (4, 2026, 3.2),
 (5, 2025, 4.1), (5, 2026, 4.7),
 (6, 2025, 2.9), (6, 2026, 3.0),
 (7, 2025, 3.9), (7, 2026, 4.0),
 (8, 2026, 3.6);
-- Sara (9) joined in 2025 and has no review yet

-- Q1. Who was rated above the company average in 2026?   (scalar subquery in WHERE)
SELECT e.name, r.rating
FROM perf_employees e
JOIN perf_reviews r ON r.emp_id = e.emp_id
WHERE r.review_year = 2026
  AND r.rating > (SELECT AVG(rating) FROM perf_reviews WHERE review_year = 2026)
ORDER BY r.rating DESC;
-- 2026 average = 4.01
-- result:
--  name  | rating
-- -------+--------
--  Neha  |    4.8
--  Pooja |    4.7
--  Asha  |    4.6
--  Ravi  |    4.2

-- Q2. Raise candidates: top rated (>= 4.5 in 2026) but paid below the company average salary
--     (scalar subquery + IN subquery)
SELECT name, salary
FROM perf_employees
WHERE salary < (SELECT AVG(salary) FROM perf_employees)
  AND emp_id IN (SELECT emp_id FROM perf_reviews
                 WHERE review_year = 2026 AND rating >= 4.5)
ORDER BY name;
-- average salary = 683333
-- result:
--  name  | salary
-- -------+--------
--  Neha  | 650000
--  Pooja | 450000

-- Q3. Top earner of each department   (correlated subquery)
SELECT d.dept_name, e.name, e.salary
FROM perf_employees e
JOIN perf_departments d ON d.dept_id = e.dept_id
WHERE e.salary = (SELECT MAX(e2.salary) FROM perf_employees e2 WHERE e2.dept_id = e.dept_id)
ORDER BY d.dept_name;
-- result:
--   dept_name  | name  | salary
-- -------------+-------+---------
--  Engineering | Asha  | 1500000
--  HR          | Meera |  600000
--  Sales       | Karan |  800000

-- Q4. Rated above their OWN department's 2026 average   (correlated subquery with a join inside)
SELECT e.name, d.dept_name, r.rating
FROM perf_employees e
JOIN perf_departments d ON d.dept_id = e.dept_id
JOIN perf_reviews r ON r.emp_id = e.emp_id AND r.review_year = 2026
WHERE r.rating > (
    SELECT AVG(r2.rating)
    FROM perf_reviews r2
    JOIN perf_employees e2 ON e2.emp_id = r2.emp_id
    WHERE r2.review_year = 2026 AND e2.dept_id = e.dept_id)
ORDER BY d.dept_name, e.name;
-- result:
--  name  |  dept_name  | rating
-- -------+-------------+--------
--  Asha  | Engineering |    4.6
--  Neha  | Engineering |    4.8
--  Meera | HR          |    4.0
--  Pooja | Sales       |    4.7

-- Q5. Departments that spend more on salaries than their budget
--     (correlated subquery in SELECT and in WHERE)
SELECT d.dept_name, d.budget,
       (SELECT SUM(e.salary) FROM perf_employees e WHERE e.dept_id = d.dept_id) AS salary_cost
FROM perf_departments d
WHERE d.budget < (SELECT SUM(e.salary) FROM perf_employees e WHERE e.dept_id = d.dept_id)
ORDER BY d.dept_name;
-- result:
--  dept_name | budget  | salary_cost
-- -----------+---------+-------------
--  HR        |  900000 |      950000
--  Sales     | 1500000 |     1650000

-- Q6. Employees still waiting for their 2026 review   (NOT EXISTS)
SELECT name, hire_date
FROM perf_employees e
WHERE NOT EXISTS (SELECT 1 FROM perf_reviews r
                  WHERE r.emp_id = e.emp_id AND r.review_year = 2026);
-- result:
--  name | hire_date
-- ------+------------
--  Sara | 2025-06-01

-- Q7. Departments with nobody in them   (NOT EXISTS)
SELECT dept_name
FROM perf_departments d
WHERE NOT EXISTS (SELECT 1 FROM perf_employees e WHERE e.dept_id = d.dept_id);
-- result:
--  dept_name
-- -----------
--  Design

-- Q8. Each manager's team size and team average rating in 2026   (subquery in FROM)
SELECT m.name AS manager, t.team_size, t.team_avg
FROM perf_employees m
JOIN (SELECT e.manager_id,
             COUNT(*) AS team_size,
             ROUND(AVG(r.rating), 2) AS team_avg
      FROM perf_employees e
      JOIN perf_reviews r ON r.emp_id = e.emp_id AND r.review_year = 2026
      GROUP BY e.manager_id) AS t
  ON t.manager_id = m.emp_id
ORDER BY t.team_avg DESC;
-- (only reviewed team members are counted, so Sara is not in Asha's team size)
-- result:
--  manager | team_size | team_avg
-- ---------+-----------+----------
--  Asha    |         2 |     4.50
--  Karan   |         2 |     3.85
--  Meera   |         1 |     3.60

-- Q9. Most improved: rating went up by 0.5 or more from 2025 to 2026
--     (several scalar correlated subqueries)
SELECT e.name,
       (SELECT rating FROM perf_reviews r WHERE r.emp_id = e.emp_id AND review_year = 2025) AS r2025,
       (SELECT rating FROM perf_reviews r WHERE r.emp_id = e.emp_id AND review_year = 2026) AS r2026
FROM perf_employees e
WHERE (SELECT rating FROM perf_reviews r WHERE r.emp_id = e.emp_id AND review_year = 2026)
    - (SELECT rating FROM perf_reviews r WHERE r.emp_id = e.emp_id AND review_year = 2025) >= 0.5
ORDER BY e.name;
-- result:
--  name  | r2025 | r2026
-- -------+-------+-------
--  Neha  |   4.0 |   4.8
--  Pooja |   4.1 |   4.7

-- Q10. Seniority: who joined before EVERY Sales employee?   (< ALL)
SELECT name, hire_date
FROM perf_employees
WHERE hire_date < ALL (SELECT hire_date FROM perf_employees WHERE dept_id = 2)
ORDER BY hire_date;
-- earliest Sales hire is Karan, 2019-05-20
-- result:
--  name  | hire_date
-- -------+------------
--  Meera | 2017-09-01
--  Asha  | 2018-03-01
```

What each question practised:

| Q | Technique |
|---|---|
| 1 | scalar subquery in WHERE (compare with an average) |
| 2 | scalar subquery + `IN` subquery together |
| 3 | correlated subquery (max per group) |
| 4 | correlated subquery that itself has a join |
| 5 | correlated subquery in SELECT and WHERE |
| 6, 7 | `NOT EXISTS` (find rows with no match) |
| 8 | derived table (subquery in FROM) with GROUP BY |
| 9 | several scalar correlated subqueries in one row |
| 10 | `< ALL` |

(my addition) Q3, Q4 and Q9 can also be written with **window functions** (`RANK() OVER (PARTITION BY dept_id ...)`, `LAG(rating)`), which is often faster on large tables. That is covered in the window functions section.

## ===== Practice questions =====
1. What is wrong with `SELECT name FROM employees WHERE dept_id = (SELECT dept_id FROM departments WHERE city = 'Pune');` when two departments are in Pune? How do you fix it?
<details><summary>Answer</summary>

The subquery returns **two rows**, but `=` needs a single value, so PostgreSQL raises *"more than one row returned by a subquery used as an expression"*. Fix: use `IN` instead of `=`.
</details>

2. Is this subquery correlated? `SELECT name FROM student s WHERE EXISTS (SELECT 1 FROM student_course sc WHERE sc.s_id = s.s_id);`
<details><summary>Answer</summary>

Yes. The inner query uses `s.s_id`, a column of the **outer** row, so it is evaluated per student. It returns students who have at least one enrolment.
</details>

3. `SELECT name FROM student WHERE s_id NOT IN (SELECT s_id FROM student_course);` returns 0 rows, but you know some students have no course. Why?
<details><summary>Answer</summary>

`student_course.s_id` contains a **NULL**. `x NOT IN (..., NULL)` can never be TRUE (comparison with NULL is UNKNOWN), so every row is filtered out. Fix: add `WHERE s_id IS NOT NULL` in the subquery, or use `NOT EXISTS`.
</details>

4. Ages of Pune students are 19 and 22. Which ages pass `age > ANY (...)` and which pass `age > ALL (...)`?
<details><summary>Answer</summary>

`> ANY` means "greater than at least one", i.e. `> 19` (the minimum): ages 20, 21, 22, 23 pass.
`> ALL` means "greater than every one", i.e. `> 22` (the maximum): only 23 passes.
</details>

### One line to remember
A subquery is a SELECT inside another statement: single-row ones go with `=`/`>`, multi-row ones with `IN`/`ANY`/`ALL`/`EXISTS`, and a correlated one uses the outer row's columns so it is evaluated once per outer row; prefer `NOT EXISTS` over `NOT IN` when NULLs are possible.
