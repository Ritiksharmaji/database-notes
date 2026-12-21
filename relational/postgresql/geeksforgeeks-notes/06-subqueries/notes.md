# Subqueries
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 6. Notes are in my own words.

A **subquery** (also called an **inner query** or **nested query**) is a `SELECT` written **inside another SQL statement**, inside parentheses. The outer statement uses the subquery's result to **filter**, **compare** or **calculate**.

This section covers subqueries in general, then the four operators that are made for them: **EXISTS**, **ANY**, **ALL** (and **IN**, from section 4). It ends with two Postgres extras: **ANY/ALL with arrays** and **LATERAL** subqueries.

All runnable examples are for **PostgreSQL 17**. Every ```sql block drops and creates its own tables. NULLs are shown as `(null)`.

## ===== What is a Subquery =====
```
SELECT employee_name                          <- outer query
FROM   employees
WHERE  salary > ( SELECT AVG(salary)          <- inner query (subquery)
                  FROM   employees );
                  \___________________/
                   runs first, gives one number,
                   the outer query compares each row with it
```

With subqueries you can:
- Use **aggregate** results (`SUM()`, `COUNT()`, `AVG()`, `MIN()`, `MAX()`) inside a row-level condition, e.g. "salary above the average".
- **Update** or **delete** rows based on data in **another table**.
- Break a hard question into smaller steps.

Rules (my addition):
1. A subquery is always inside **parentheses**.
2. A subquery in `FROM` **must have an alias** in most databases (Postgres 16+ allows leaving it out, but an alias is still good style).
3. A subquery used with `=`, `<`, `>` must return **at most one row and one column**.
4. A subquery used with `IN`, `ANY`, `ALL` must return **one column** (any number of rows).

## ===== Where a Subquery Can Go =====
| Clause | What the subquery does there | Typical shape |
|---|---|---|
| `SELECT` | returns one calculated value per row (a **scalar subquery**) | `SELECT name, (SELECT MAX(x) FROM t) ...` |
| `FROM` | acts as a **temporary table** (a **derived table**) | `FROM (SELECT ...) AS d` |
| `WHERE` | gives values to filter rows | `WHERE col IN (SELECT ...)` |
| `HAVING` | gives values to filter **groups** | `HAVING AVG(x) > (SELECT AVG(x) ...)` |
| `INSERT` | supplies the rows to insert | `INSERT INTO t SELECT ...` |
| `UPDATE` | picks the rows to change, or the new value | `UPDATE t SET ... WHERE id IN (SELECT ...)` |
| `DELETE` | picks the rows to remove | `DELETE FROM t WHERE id IN (SELECT ...)` |

All examples in this section use these two tables:
```
employees                                       departments
+--------+---------------+------------+--------+   +---------+-----------------+----------+
| emp_id | employee_name | department | salary |   | dept_id | department_name | location |
+--------+---------------+------------+--------+   +---------+-----------------+----------+
|      1 | Asha          | IT         |  85000 |   |       1 | IT              | Pune     |
|      2 | Ravi          | IT         |  62000 |   |       2 | Sales           | Mumbai   |
|      3 | Neha          | Sales      |  48000 |   |       3 | HR              | Pune     |
|      4 | Karan         | Sales      |  55000 |   |       4 | Finance         | Delhi    |
|      5 | Diya          | HR         |  40000 |   +---------+-----------------+----------+
|      6 | Om            | Finance    |  70000 |
|      7 | Meera         | HR         |  45000 |   company average salary = 457000 / 8 = 57125
|      8 | Arjun         | Finance    |  52000 |
+--------+---------------+------------+--------+
```

### Subquery in SELECT, HAVING and INSERT
```sql
DROP TABLE IF EXISTS high_earners CASCADE;
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, department text, salary int);
INSERT INTO employees VALUES
  (1, 'Asha', 'IT', 85000), (2, 'Ravi', 'IT', 62000), (3, 'Neha', 'Sales', 48000),
  (4, 'Karan', 'Sales', 55000), (5, 'Diya', 'HR', 40000), (6, 'Om', 'Finance', 70000),
  (7, 'Meera', 'HR', 45000), (8, 'Arjun', 'Finance', 52000);

-- SELECT: a scalar subquery gives one value for every output row
SELECT employee_name, salary,
       (SELECT MAX(salary) FROM employees) - salary AS gap_to_top
FROM employees
WHERE department = 'Sales';
--  employee_name | salary | gap_to_top
-- ---------------+--------+------------
--  Neha          |  48000 |      37000
--  Karan         |  55000 |      30000

-- HAVING: departments whose average is above the company average
SELECT department, ROUND(AVG(salary)) AS dept_avg
FROM employees
GROUP BY department
HAVING AVG(salary) > (SELECT AVG(salary) FROM employees)
ORDER BY department;
--  department | dept_avg
-- ------------+----------
--  Finance    |    61000
--  IT         |    73500

-- INSERT: copy the above-average earners into another table
CREATE TABLE high_earners (emp_id int PRIMARY KEY, employee_name text, salary int);
INSERT INTO high_earners
SELECT emp_id, employee_name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees)
RETURNING *;
--  emp_id | employee_name | salary
-- --------+---------------+--------
--       1 | Asha          |  85000
--       2 | Ravi          |  62000
--       6 | Om            |  70000
```

One line to remember: a subquery can sit almost anywhere a value, a list or a table can sit.

## ===== Types of Subqueries =====
| Type | Returns | Used with | Runs |
|---|---|---|---|
| **Single-row** (scalar) | one value (1 row, 1 column) | `=`, `<>`, `>`, `<`, `>=`, `<=` | once |
| **Multi-row** | one column, many rows | `IN`, `ANY`, `ALL` | once |
| **Correlated** | depends on the current outer row | any operator, `EXISTS` | (logically) once **per outer row** |

### 1. Single-row subquery
Returns exactly **one value**, so you can compare with normal operators.

```sql
-- no-run
WHERE column = (SELECT MAX(column) FROM table_name);
```

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, department text, salary int);
INSERT INTO employees VALUES
  (1, 'Asha', 'IT', 85000), (2, 'Ravi', 'IT', 62000), (3, 'Neha', 'Sales', 48000),
  (4, 'Karan', 'Sales', 55000), (5, 'Diya', 'HR', 40000), (6, 'Om', 'Finance', 70000),
  (7, 'Meera', 'HR', 45000), (8, 'Arjun', 'Finance', 52000);

-- who earns the highest salary?
SELECT employee_name, salary
FROM employees
WHERE salary = (SELECT MAX(salary) FROM employees);
--  employee_name | salary
-- ---------------+--------
--  Asha          |  85000

-- a scalar subquery that finds no row gives NULL (my addition)
SELECT (SELECT salary FROM employees WHERE employee_name = 'Nobody') AS result;
--  result
-- --------
--  (null)
```
Steps:
1. The inner query runs: `MAX(salary)` = 85000.
2. The outer query becomes `WHERE salary = 85000`.
3. Asha's row is returned (if two people shared the top salary, both would be).

If the subquery returns **more than one row**, Postgres stops with an error (my addition):
```sql
-- no-run
SELECT employee_name FROM employees
WHERE salary = (SELECT salary FROM employees WHERE department = 'IT');
-- ERROR:  more than one row returned by a subquery used as an expression
```
Fix: use `IN` / `= ANY` (many values), or make the subquery return one value (`MAX`, `LIMIT 1`, a unique key).

### 2. Multi-row subquery
Returns **many rows** (one column). Use `IN`, `ANY` or `ALL`.

```sql
-- no-run
WHERE column IN (SELECT ...);
```

```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, department text, salary int);
CREATE TABLE departments (dept_id int PRIMARY KEY, department_name text, location text);
INSERT INTO employees VALUES
  (1, 'Asha', 'IT', 85000), (2, 'Ravi', 'IT', 62000), (3, 'Neha', 'Sales', 48000),
  (4, 'Karan', 'Sales', 55000), (5, 'Diya', 'HR', 40000), (6, 'Om', 'Finance', 70000),
  (7, 'Meera', 'HR', 45000), (8, 'Arjun', 'Finance', 52000);
INSERT INTO departments VALUES (1, 'IT', 'Pune'), (2, 'Sales', 'Mumbai'), (3, 'HR', 'Pune'), (4, 'Finance', 'Delhi');

-- employees whose department is located in Pune
SELECT employee_name, department
FROM employees
WHERE department IN (SELECT department_name FROM departments WHERE location = 'Pune')
ORDER BY emp_id;
--  employee_name | department
-- ---------------+------------
--  Asha          | IT
--  Ravi          | IT
--  Diya          | HR
--  Meera         | HR
```
Steps:
1. Inner query: departments in Pune -> `('IT', 'HR')`.
2. Outer query: `WHERE department IN ('IT', 'HR')`.

### 3. Correlated subquery
A **correlated** subquery **uses a column of the outer query**. So it cannot run alone; logically it runs **once for each outer row**, with that row's values plugged in.

Features:
- Refers to columns of the **outer** query (here `e.department`).
- Is evaluated **for each row** the outer query looks at.
- Good for **row-by-row** comparisons such as "compared with **my own** group".

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, department text, salary int);
INSERT INTO employees VALUES
  (1, 'Asha', 'IT', 85000), (2, 'Ravi', 'IT', 62000), (3, 'Neha', 'Sales', 48000),
  (4, 'Karan', 'Sales', 55000), (5, 'Diya', 'HR', 40000), (6, 'Om', 'Finance', 70000),
  (7, 'Meera', 'HR', 45000), (8, 'Arjun', 'Finance', 52000);

-- employees who earn more than the average of THEIR OWN department
SELECT e.employee_name, e.department, e.salary
FROM employees e
WHERE e.salary > (SELECT AVG(x.salary)
                  FROM employees x
                  WHERE x.department = e.department)   -- link to the outer row
ORDER BY e.emp_id;
--  employee_name | department | salary
-- ---------------+------------+--------
--  Asha          | IT         |  85000
--  Karan         | Sales      |  55000
--  Om            | Finance    |  70000
--  Meera         | HR         |  45000
```

What happens row by row:
```
outer row             inner query runs with...         dept avg   salary > avg ?
Asha   IT     85000   x.department = 'IT'              73500      yes -> keep
Ravi   IT     62000   x.department = 'IT'              73500      no
Neha   Sales  48000   x.department = 'Sales'           51500      no
Karan  Sales  55000   x.department = 'Sales'           51500      yes -> keep
Diya   HR     40000   x.department = 'HR'              42500      no
Om     Finance 70000  x.department = 'Finance'         61000      yes -> keep
Meera  HR     45000   x.department = 'HR'              42500      yes -> keep
Arjun  Finance 52000  x.department = 'Finance'         61000      no
```
**Aliases** (`e`, `x`) are important here: they tell Postgres which `employees` you mean in each place.

**Performance (my addition):** "once per row" is the logical meaning. The Postgres planner often rewrites correlated `EXISTS`/`IN` subqueries into joins, and it caches results in some cases. For big tables, check with `EXPLAIN`; a `JOIN` to a pre-grouped subquery is often faster than a correlated scalar subquery.

## ===== Subquery Examples: WHERE, UPDATE, DELETE, FROM =====

### Subquery in WHERE
```sql
-- no-run
SELECT ... FROM employees WHERE salary > (SELECT AVG(salary) FROM employees);
```
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, department text, salary int);
INSERT INTO employees VALUES
  (1, 'Asha', 'IT', 85000), (2, 'Ravi', 'IT', 62000), (3, 'Neha', 'Sales', 48000),
  (4, 'Karan', 'Sales', 55000), (5, 'Diya', 'HR', 40000), (6, 'Om', 'Finance', 70000),
  (7, 'Meera', 'HR', 45000), (8, 'Arjun', 'Finance', 52000);

-- employees above the company-wide average (57125)
SELECT employee_name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees)
ORDER BY salary DESC;
--  employee_name | salary
-- ---------------+--------
--  Asha          |  85000
--  Om            |  70000
--  Ravi          |  62000
```

### Subquery with UPDATE
```sql
-- no-run
UPDATE employees SET salary = salary + 5000 WHERE department IN (SELECT ...);
```
```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, department text, salary int);
CREATE TABLE departments (dept_id int PRIMARY KEY, department_name text, location text);
INSERT INTO employees VALUES
  (1, 'Asha', 'IT', 85000), (2, 'Ravi', 'IT', 62000), (3, 'Neha', 'Sales', 48000),
  (4, 'Karan', 'Sales', 55000), (5, 'Diya', 'HR', 40000), (6, 'Om', 'Finance', 70000),
  (7, 'Meera', 'HR', 45000), (8, 'Arjun', 'Finance', 52000);
INSERT INTO departments VALUES (1, 'IT', 'Pune'), (2, 'Sales', 'Mumbai'), (3, 'HR', 'Pune'), (4, 'Finance', 'Delhi');

-- a 5000 raise for everyone working in a Pune department
UPDATE employees
SET salary = salary + 5000
WHERE department IN (SELECT department_name FROM departments WHERE location = 'Pune')
RETURNING employee_name, department, salary;
--  employee_name | department | salary
-- ---------------+------------+--------
--  Asha          | IT         |  90000
--  Ravi          | IT         |  67000
--  Diya          | HR         |  45000
--  Meera         | HR         |  50000

-- a subquery can also give the NEW value (my addition): set Arjun to his department's max
UPDATE employees e
SET salary = (SELECT MAX(x.salary) FROM employees x WHERE x.department = e.department)
WHERE e.employee_name = 'Arjun'
RETURNING employee_name, salary;
--  employee_name | salary
-- ---------------+--------
--  Arjun         |  70000
```

### Subquery with DELETE
```sql
-- no-run
DELETE FROM employees WHERE department IN (SELECT ...);
```
```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, department text, salary int);
CREATE TABLE departments (dept_id int PRIMARY KEY, department_name text, location text);
INSERT INTO employees VALUES
  (1, 'Asha', 'IT', 85000), (2, 'Ravi', 'IT', 62000), (3, 'Neha', 'Sales', 48000),
  (4, 'Karan', 'Sales', 55000), (5, 'Diya', 'HR', 40000), (6, 'Om', 'Finance', 70000),
  (7, 'Meera', 'HR', 45000), (8, 'Arjun', 'Finance', 52000);
INSERT INTO departments VALUES (1, 'IT', 'Pune'), (2, 'Sales', 'Mumbai'), (3, 'HR', 'Pune'), (4, 'Finance', 'Delhi');

-- the Delhi office closes: remove its employees
DELETE FROM employees
WHERE department IN (SELECT department_name FROM departments WHERE location = 'Delhi')
RETURNING employee_name, department;
--  employee_name | department
-- ---------------+------------
--  Om            | Finance
--  Arjun         | Finance

SELECT COUNT(*) AS left_count FROM employees;
--  left_count
-- ------------
--           6
```

### Subquery in FROM (derived table)
The subquery's result is used **like a table**. Give it an alias.

```sql
-- no-run
SELECT AVG(salary) FROM (SELECT ... ) AS high_salary_employees;
```
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, department text, salary int);
INSERT INTO employees VALUES
  (1, 'Asha', 'IT', 85000), (2, 'Ravi', 'IT', 62000), (3, 'Neha', 'Sales', 48000),
  (4, 'Karan', 'Sales', 55000), (5, 'Diya', 'HR', 40000), (6, 'Om', 'Finance', 70000),
  (7, 'Meera', 'HR', 45000), (8, 'Arjun', 'Finance', 52000);

-- average salary of only the people earning more than 50000
SELECT ROUND(AVG(salary), 2) AS avg_high_salary
FROM (SELECT salary FROM employees WHERE salary > 50000) AS high_salary_employees;
--  avg_high_salary
-- -----------------
--         64800.00

-- a derived table that is grouped first, then joined back (my addition)
SELECT e.employee_name, e.salary, d.dept_avg
FROM employees e
JOIN (SELECT department, ROUND(AVG(salary)) AS dept_avg
      FROM employees GROUP BY department) AS d
  ON d.department = e.department
WHERE e.salary > d.dept_avg
ORDER BY e.emp_id;
--  employee_name | salary | dept_avg
-- ---------------+--------+----------
--  Asha          |  85000 |    73500
--  Karan         |  55000 |    51500
--  Om            |  70000 |    61000
--  Meera         |  45000 |    42500
```
Steps for the first query:
1. Inner query builds a temporary table of salaries above 50000: 85000, 62000, 55000, 70000, 52000.
2. Outer query averages them: 324000 / 5 = 64800.

The second query gives the same answer as the correlated example above, but the grouping runs only once.

### Subquery or CTE? (my addition)
A `WITH` clause (a **CTE**) is a named subquery written at the top. It reads better when the subquery is long or used twice.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, salary int);
INSERT INTO employees VALUES (1, 'Asha', 85000), (2, 'Ravi', 62000), (3, 'Neha', 48000);

WITH company AS (SELECT AVG(salary) AS avg_sal FROM employees)
SELECT e.employee_name, e.salary
FROM employees e, company c
WHERE e.salary > c.avg_sal;
--  employee_name | salary
-- ---------------+--------
--  Asha          |  85000
```

One line to remember: a subquery in WHERE filters, in FROM acts as a table, in SELECT gives one value per row, and in UPDATE/DELETE picks the target rows.

## ===== EXISTS Operator =====
**EXISTS (subquery)** is TRUE if the subquery returns **at least one row**, FALSE if it returns **none**. It does not care **what** the rows contain, only **whether** there are any.

Key points:
- Usually used with a **correlated** subquery (the inner query refers to the outer table).
- Postgres **stops** reading the subquery as soon as it finds the **first** matching row, so it is efficient.
- `NOT EXISTS` is TRUE when the subquery returns no rows (my addition).

### Syntax
```sql
-- no-run
SELECT column_1, column_2, ...
FROM   table_name t
WHERE  EXISTS (SELECT 1
               FROM   another_table a
               WHERE  condition);       -- usually links a.col to t.col
```
- `table_name` - the table you return rows from.
- `SELECT 1` - a constant. The value does not matter (only "is there a row?"), so `1` is the usual choice. `SELECT *` or `SELECT NULL` work the same.
- `another_table` - the table checked inside the subquery.
- `condition` - how rows of the two tables are matched.

### Examples
```sql
DROP TABLE IF EXISTS students CASCADE;
DROP TABLE IF EXISTS enrollments CASCADE;
CREATE TABLE students (student_id int PRIMARY KEY, name text, fees int);
CREATE TABLE enrollments (enroll_id int PRIMARY KEY, student_id int, course text);   -- no FK, so the DELETE below works
INSERT INTO students VALUES (1, 'Asha', 30000), (2, 'Ravi', 28000), (3, 'Neha', 30000), (4, 'Karan', 25000), (5, 'Diya', 27000);
INSERT INTO enrollments VALUES (1, 1, 'SQL'), (2, 1, 'Java'), (3, 3, 'Python'), (4, 5, 'SQL');

-- Example 1: EXISTS with SELECT - students with at least one enrollment
SELECT s.student_id, s.name
FROM students s
WHERE EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id)
ORDER BY s.student_id;
--  student_id | name
-- ------------+------
--           1 | Asha
--           3 | Neha
--           5 | Diya

-- Example 2: EXISTS with UPDATE - enrolled students pay 2000 more
UPDATE students s
SET fees = fees + 2000
WHERE EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id)
RETURNING s.name, s.fees;
--  name | fees
-- ------+-------
--  Asha | 32000
--  Neha | 32000
--  Diya | 29000

-- Example 3: EXISTS with DELETE - remove students that have an enrollment
DELETE FROM students s
WHERE EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id)
RETURNING s.name;
--  name
-- ------
--  Asha
--  Neha
--  Diya

SELECT name FROM students ORDER BY student_id;
--  name
-- -------
--  Ravi
--  Karan
```
Notes:
- In Example 1, Asha has **two** enrollments but appears **once**. A `JOIN` would return her twice. EXISTS answers yes/no per student, so it never duplicates the outer rows.
- **Always keep the WHERE inside a DELETE with EXISTS.** `DELETE FROM students s;` on its own deletes every student.
- In a real schema, `enrollments.student_id` would be a **foreign key** to `students`. Then Example 3 would fail unless the FK has `ON DELETE CASCADE` or you delete the enrollments first.

### NOT EXISTS (my addition)
"Rows with **no** match" - the classic **anti-join**.
```sql
DROP TABLE IF EXISTS students CASCADE;
DROP TABLE IF EXISTS enrollments CASCADE;
CREATE TABLE students (student_id int PRIMARY KEY, name text);
CREATE TABLE enrollments (enroll_id int PRIMARY KEY, student_id int, course text);
INSERT INTO students VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha'), (4, 'Karan'), (5, 'Diya');
INSERT INTO enrollments VALUES (1, 1, 'SQL'), (2, 1, 'Java'), (3, 3, 'Python'), (4, 5, 'SQL'), (5, NULL, 'Guest pass');

-- students with no enrollment
SELECT s.name
FROM students s
WHERE NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id)
ORDER BY s.student_id;
--  name
-- -------
--  Ravi
--  Karan

-- the NOT IN version breaks because enrollments.student_id contains a NULL
SELECT s.name
FROM students s
WHERE s.student_id NOT IN (SELECT student_id FROM enrollments);
--  name
-- ------
-- (0 rows)

-- EXISTS with a subquery that returns a NULL row is still TRUE
SELECT EXISTS (SELECT NULL) AS has_row, EXISTS (SELECT 1 WHERE false) AS no_row;
--  has_row | no_row
-- ---------+--------
--  t       | f
```

### EXISTS vs IN vs JOIN (my addition)
| | `EXISTS` | `IN (subquery)` | `JOIN` |
|---|---|---|---|
| Question | "is there any matching row?" | "is my value in this list?" | "give me columns from both tables" |
| Duplicates in outer result | never | never | yes, one per match |
| Negated form with NULLs | `NOT EXISTS` is safe | `NOT IN` returns nothing if the list has a NULL | `LEFT JOIN ... WHERE b.id IS NULL` is safe |
| Can return inner columns | no | no | yes |

One line to remember: EXISTS asks "is there at least one row?"; use NOT EXISTS (not NOT IN) to find rows with no match.

## ===== ANY Operator =====
**ANY** compares one value with **a set of values** (from a subquery or an array). The result is TRUE if the comparison is TRUE for **at least one** value in the set.

Key points:
- Works with `=`, `>`, `<`, `>=`, `<=`, `<>`.
- Most often used with a **subquery**; in Postgres it also works with an **array**.
- `SOME` is a synonym of `ANY` (my addition).

### Syntax
```sql
-- no-run
SELECT columns
FROM   table_name
WHERE  expression comparison_operator ANY (subquery);    -- or ANY (array)
```
- `expression` - the value being compared.
- `comparison_operator` - one of `=`, `>`, `<`, `>=`, `<=`, `<>`.
- `ANY` - TRUE when **at least one** comparison is TRUE.
- `subquery` - must return **exactly one column**.

### What each form means
| Condition | Same as | Plain words |
|---|---|---|
| `x = ANY (set)` | `x IN (set)` | x equals some value |
| `x > ANY (set)` | `x > MIN(set)` | x is bigger than the smallest |
| `x < ANY (set)` | `x < MAX(set)` | x is smaller than the biggest |
| `x <> ANY (set)` | - | x differs from at least one value (true for almost everything, rarely what you want) |

### Examples
```sql
DROP TABLE IF EXISTS employee CASCADE;
DROP TABLE IF EXISTS department CASCADE;
CREATE TABLE department (dept_id int PRIMARY KEY, dept_name text);
CREATE TABLE employee (employee_id int PRIMARY KEY, name text, salary int, dept_id int);
INSERT INTO department VALUES (1, 'IT'), (2, 'Sales'), (3, 'HR');
INSERT INTO employee VALUES
  (101, 'Asha',  45000, 1),
  (102, 'Ravi',  65000, 1),
  (103, 'Neha',  52000, 2),
  (104, 'Karan', 38000, 2),
  (105, 'Diya',  65000, 3),
  (106, 'Om',    41000, 3);

-- Example 1: ANY with an array - salary is 45000 or 65000
SELECT * FROM employee WHERE salary = ANY (ARRAY[45000, 65000]);
--  employee_id | name | salary | dept_id
-- -------------+------+--------+---------
--          101 | Asha |  45000 |       1
--          102 | Ravi |  65000 |       1
--          105 | Diya |  65000 |       3

-- Example 2: ANY with a subquery - salary above the lowest salary of at least one department
--   department minimums: IT 45000, Sales 38000, HR 41000  ->  "> ANY" = "> 38000"
SELECT name, salary
FROM employee
WHERE salary > ANY (SELECT MIN(salary) FROM employee GROUP BY dept_id)
ORDER BY employee_id;
--  name | salary
-- ------+--------
--  Asha |  45000
--  Ravi |  65000
--  Neha |  52000
--  Diya |  65000
--  Om   |  41000

-- Example 3: NOT ( ... = ANY ...) - salary is neither 45000 nor 65000
SELECT name, salary FROM employee WHERE NOT (salary = ANY (ARRAY[45000, 65000]));
--  name  | salary
-- -------+--------
--  Neha  |  52000
--  Karan |  38000
--  Om    |  41000

-- Example 4: ANY combined with another condition
SELECT name, salary
FROM employee
WHERE salary > ANY (ARRAY[40000, 60000])      -- i.e. salary > 40000
  AND employee_id > 101;
--  name | salary
-- ------+--------
--  Ravi |  65000
--  Neha |  52000
--  Diya |  65000
--  Om   |  41000
```
Note on Example 3: `NOT (x = ANY (set))` is the same as `x <> ALL (set)`, which is the same as `NOT IN`.

### ANY with an empty set (my addition)
If the subquery returns **no rows**, `x op ANY (...)` is **FALSE** (there is no value that makes it true).
```sql
SELECT 5 = ANY (SELECT 1 WHERE false) AS any_empty;
--  any_empty
-- -----------
--  f
```

One line to remember: ANY = "true for at least one"; `= ANY` is IN, `> ANY` is "bigger than the minimum".

## ===== ALL Operator =====
**ALL** compares one value with **every value** in a set (subquery or array). The result is TRUE only if the comparison is TRUE for **all** of them.

Key points:
- Works with `=`, `>`, `<`, `>=`, `<=`, `<>`.
- Most often used with a **subquery**; Postgres also accepts an **array**.

### Syntax
```sql
-- no-run
SELECT columns
FROM   table_name
WHERE  expression comparison_operator ALL (subquery);    -- or ALL (array)
```
- `expression` - the value being compared.
- `comparison_operator` - one of `=`, `>`, `<`, `>=`, `<=`, `<>`.
- `ALL` - TRUE only if **every** comparison is TRUE.
- `subquery` - must return **exactly one column**.

### What each form means
| Condition | Same as | Plain words |
|---|---|---|
| `x > ALL (set)` | `x > MAX(set)` | bigger than the biggest |
| `x < ALL (set)` | `x < MIN(set)` | smaller than the smallest |
| `x <> ALL (set)` | `x NOT IN (set)` | different from every value |
| `x = ALL (set)` | - | true only if every value in the set equals x |

### Examples
```sql
DROP TABLE IF EXISTS products CASCADE;
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE products (product_id int PRIMARY KEY, product_name text, price int);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_name text, order_amount int);
INSERT INTO products VALUES (1, 'Pen', 20), (2, 'Notebook', 60), (3, 'Backpack', 1500), (4, 'Lamp', 900);
INSERT INTO orders VALUES
  (101, 'Asha',   2500),
  (102, 'Ravi',    900),
  (103, 'Neha',  12000),
  (104, 'Karan',  1600),
  (105, 'Diya',   1800),
  (106, 'Om',      700);

-- Example 1: ALL with an array - order bigger than both 2000 and 10000
SELECT * FROM orders WHERE order_amount > ALL (ARRAY[2000, 10000]);
--  order_id | customer_name | order_amount
-- ----------+---------------+--------------
--       103 | Neha          |        12000

-- Example 2: ALL with a subquery - order bigger than every product price (> 1500)
SELECT customer_name, order_amount
FROM orders
WHERE order_amount > ALL (SELECT price FROM products)
ORDER BY order_id;
--  customer_name | order_amount
-- ---------------+--------------
--  Asha          |         2500
--  Neha          |        12000
--  Karan         |         1600
--  Diya          |         1800

-- Example 3: NOT with ALL. Careful - these two look alike but ask different things.
-- (a) NOT (amount <> ALL prices)  =  amount equals SOME price  =  amount IN prices
SELECT customer_name, order_amount
FROM orders
WHERE NOT (order_amount <> ALL (SELECT price FROM products));
--  customer_name | order_amount
-- ---------------+--------------
--  Ravi          |          900

-- (b) NOT (amount > ALL prices)  =  amount is NOT bigger than every price (<= 1500)
SELECT customer_name, order_amount
FROM orders
WHERE NOT (order_amount > ALL (SELECT price FROM products))
ORDER BY order_id;
--  customer_name | order_amount
-- ---------------+--------------
--  Ravi          |          900
--  Om            |          700

-- Example 4: ALL combined with another condition
SELECT customer_name, order_amount
FROM orders
WHERE order_amount >= ALL (SELECT price FROM products)
  AND order_id > 102
ORDER BY order_id;
--  customer_name | order_amount
-- ---------------+--------------
--  Neha          |        12000
--  Karan         |         1600
--  Diya          |         1800
```
About Example 3: the idea "orders that are **not greater than all** product prices" is query (b). Query (a), with `<>`, is a different question ("does the amount match some price?"). Pick the operator inside `NOT (...)` carefully.

### The empty-set trap (my addition)
If the subquery returns **no rows**, `x op ALL (...)` is **TRUE** for every x ("all of nothing" is vacuously true). This can return rows you did not expect.
```sql
DROP TABLE IF EXISTS products CASCADE;
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE products (product_id int PRIMARY KEY, category text, price int);
CREATE TABLE orders (order_id int PRIMARY KEY, order_amount int);
INSERT INTO products VALUES (1, 'Books', 500), (2, 'Books', 800);
INSERT INTO orders VALUES (101, 100), (102, 1000);

-- no product is in 'Toys', so the subquery is empty and EVERY order passes
SELECT order_id FROM orders
WHERE order_amount > ALL (SELECT price FROM products WHERE category = 'Toys')
ORDER BY order_id;
--  order_id
-- ----------
--       101
--       102

-- MAX() of an empty set is NULL, and "> NULL" is never true - the opposite behaviour
SELECT order_id FROM orders
WHERE order_amount > (SELECT MAX(price) FROM products WHERE category = 'Toys');
--  order_id
-- ----------
-- (0 rows)
```

| Set is... | `x > ANY (set)` | `x > ALL (set)` |
|---|---|---|
| empty | FALSE | TRUE |
| has values, no NULL | x > min | x > max |
| contains a NULL | TRUE if some value is beaten, else NULL | FALSE if some value is not beaten, else NULL |

One line to remember: ALL = "true for every value"; `> ALL` is "bigger than the maximum", and ALL over an empty set is always TRUE.

## ===== ANY and ALL with arrays (my addition) =====
Postgres has real **array** columns (`int[]`, `text[]`). `ANY` and `ALL` work directly on them, which makes "is this value in the list?" easy, and lets an app send a whole list as **one parameter**.

### Checking values inside an array column
```sql
DROP TABLE IF EXISTS posts CASCADE;
DROP TABLE IF EXISTS exam_scores CASCADE;
CREATE TABLE posts (post_id int PRIMARY KEY, title text, tags text[]);
CREATE TABLE exam_scores (student text PRIMARY KEY, scores int[]);
INSERT INTO posts VALUES
  (1, 'Intro to joins',   ARRAY['sql', 'postgres']),
  (2, 'React hooks',      ARRAY['react', 'js']),
  (3, 'Window functions', ARRAY['sql', 'analytics']),
  (4, 'Node streams',     ARRAY['js', 'node']);
INSERT INTO exam_scores VALUES
  ('Asha', ARRAY[72, 85, 90]),
  ('Ravi', ARRAY[35, 60, 58]),
  ('Neha', ARRAY[40, 41, 99]);

-- posts tagged 'sql'
SELECT title FROM posts WHERE 'sql' = ANY (tags) ORDER BY post_id;
--       title
-- ------------------
--  Intro to joins
--  Window functions

-- posts with no 'js' tag
SELECT title FROM posts WHERE 'js' <> ALL (tags) ORDER BY post_id;
--       title
-- ------------------
--  Intro to joins
--  Window functions

-- array operators: && = "share at least one element", @> = "contains all of"
SELECT title FROM posts WHERE tags && ARRAY['js', 'analytics'] ORDER BY post_id;
--       title
-- ------------------
--  React hooks
--  Window functions
--  Node streams
SELECT title FROM posts WHERE tags @> ARRAY['js', 'node'];
--     title
-- --------------
--  Node streams

-- students who scored at least 40 in EVERY exam
SELECT student FROM exam_scores WHERE 40 <= ALL (scores) ORDER BY student;
--  student
-- ---------
--  Asha
--  Neha
```
Note the order: the single value goes on the **left**, `ANY(array)` / `ALL(array)` on the **right**. `tags = ANY('sql')` is wrong.

### Passing a list as one parameter
In application code (JDBC, node-postgres, psycopg), `WHERE id IN ($1)` cannot take a list. `WHERE id = ANY($1)` with an array parameter can. `PREPARE` lets you try this in psql:

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text);
INSERT INTO employees VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha'), (4, 'Karan');

PREPARE find_emps(int[]) AS
  SELECT employee_name FROM employees WHERE emp_id = ANY ($1) ORDER BY emp_id;

EXECUTE find_emps(ARRAY[1, 3]);
--  employee_name
-- ---------------
--  Asha
--  Neha

EXECUTE find_emps('{2,4}');          -- array literal in text form
--  employee_name
-- ---------------
--  Ravi
--  Karan

DEALLOCATE find_emps;
```

### Building an array from rows, NULLs and empty arrays
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, department text, salary int);
INSERT INTO employees VALUES (1, 'Asha', 'IT', 85000), (2, 'Ravi', 'IT', 62000), (3, 'Neha', 'HR', 48000);

-- ARRAY_AGG turns rows into one array per group
SELECT department, ARRAY_AGG(employee_name ORDER BY employee_name) AS people
FROM employees GROUP BY department ORDER BY department;
--  department |   people
-- ------------+-------------
--  HR         | {Neha}
--  IT         | {Asha,Ravi}

-- ARRAY(subquery) turns a subquery into an array, then ANY tests it
SELECT 62000 = ANY (ARRAY(SELECT salary FROM employees WHERE department = 'IT')) AS in_it;
--  in_it
-- -------
--  t

-- NULL inside the array: a definite match still wins, otherwise the answer is NULL
SELECT 1 = ANY (ARRAY[1, NULL])  AS found,
       5 = ANY (ARRAY[1, NULL])  AS unknown,
       5 <> ALL (ARRAY[1, NULL]) AS also_unknown,
       5 = ANY ('{}'::int[])     AS empty_any,
       5 > ALL ('{}'::int[])     AS empty_all;
--  found | unknown | also_unknown | empty_any | empty_all
-- -------+---------+--------------+-----------+-----------
--  t     | (null)  | (null)       | f         | t
```

In short: `value = ANY(array)` is Postgres's "IN for arrays"; `value op ALL(array)` checks every element; the same NULL and empty-set rules apply as with subqueries.

## ===== LATERAL subqueries (my addition) =====
A normal subquery in `FROM` **cannot see** the other tables in the same `FROM`. Adding the keyword **`LATERAL`** lets it **refer to columns of the tables listed before it**. So it runs (logically) **once per row** of the earlier table, like a `for each` loop.

```
FROM departments d
CROSS JOIN LATERAL (SELECT ... WHERE e.department = d.department_name LIMIT 2) t
                                                    ^ uses the current d row
for each d in departments:
    run the subquery with that d
    join d with every row the subquery returned
```

Typical uses:
- **Top-N per group** ("2 best paid per department").
- Reusing a calculated value in WHERE without repeating the expression.
- Calling a set-returning function per row (`generate_series`, `unnest`).

### Top-N per group
```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, department text, salary int);
CREATE TABLE departments (dept_id int PRIMARY KEY, department_name text, location text);
INSERT INTO employees VALUES
  (1, 'Asha', 'IT', 85000), (2, 'Ravi', 'IT', 62000), (3, 'Neha', 'Sales', 48000),
  (4, 'Karan', 'Sales', 55000), (5, 'Diya', 'HR', 40000), (6, 'Om', 'Finance', 70000),
  (7, 'Meera', 'HR', 45000), (8, 'Arjun', 'Finance', 52000);
INSERT INTO departments VALUES
  (1, 'IT', 'Pune'), (2, 'Sales', 'Mumbai'), (3, 'HR', 'Pune'), (4, 'Finance', 'Delhi'), (5, 'Legal', 'Delhi');

-- the 2 best-paid employees of every department
SELECT d.department_name, t.employee_name, t.salary
FROM departments d
CROSS JOIN LATERAL (
  SELECT e.employee_name, e.salary
  FROM employees e
  WHERE e.department = d.department_name     -- refers to d: only allowed with LATERAL
  ORDER BY e.salary DESC
  LIMIT 2
) AS t
ORDER BY d.department_name, t.salary DESC;
--  department_name | employee_name | salary
-- -----------------+---------------+--------
--  Finance         | Om            |  70000
--  Finance         | Arjun         |  52000
--  HR              | Meera         |  45000
--  HR              | Diya          |  40000
--  IT              | Asha          |  85000
--  IT              | Ravi          |  62000
--  Sales           | Karan         |  55000
--  Sales           | Neha          |  48000

-- LEFT JOIN LATERAL ... ON true keeps departments with no employees (Legal)
SELECT d.department_name, t.employee_name
FROM departments d
LEFT JOIN LATERAL (
  SELECT e.employee_name FROM employees e
  WHERE e.department = d.department_name
  ORDER BY e.salary DESC LIMIT 1
) AS t ON true
ORDER BY d.dept_id;
--  department_name | employee_name
-- -----------------+---------------
--  IT              | Asha
--  Sales           | Karan
--  HR              | Meera
--  Finance         | Om
--  Legal           | (null)
```
Without `LATERAL` the first query fails with an error like `invalid reference to FROM-clause entry for table "d"`.

### Reusing a computed value, and functions per row
```sql
DROP TABLE IF EXISTS employees CASCADE;
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, salary int);
CREATE TABLE courses (course text PRIMARY KEY, weeks int);
INSERT INTO employees VALUES (1, 'Asha', 85000), (2, 'Ravi', 62000), (3, 'Neha', 48000);
INSERT INTO courses VALUES ('SQL', 2), ('Java', 3);

-- compute "annual" once, then use it in SELECT, WHERE and ORDER BY
SELECT e.employee_name, a.annual
FROM employees e
CROSS JOIN LATERAL (SELECT e.salary * 12 AS annual) AS a
WHERE a.annual > 700000
ORDER BY a.annual DESC;
--  employee_name | annual
-- ---------------+---------
--  Asha          | 1020000
--  Ravi          |  744000

-- one row per week of each course (functions in FROM are lateral automatically)
SELECT c.course, w AS week
FROM courses c, generate_series(1, c.weeks) AS w
ORDER BY c.course, w;
--  course | week
-- --------+------
--  Java   |    1
--  Java   |    2
--  Java   |    3
--  SQL    |    1
--  SQL    |    2
```

| Need | Simplest Postgres tool |
|---|---|
| 1 top row per group | `DISTINCT ON` (section 4) |
| N top rows per group | `LATERAL ... ORDER BY ... LIMIT N` (or a window function with `ROW_NUMBER()`) |
| A value per row from another table | correlated scalar subquery or `LATERAL` |
| Several columns per row from another table | `LATERAL` (a scalar subquery can return only one column) |

One line to remember: LATERAL = a subquery in FROM that can see the current row of the tables before it, like a for-each loop.

See also: [SQL subqueries](../../../sql/geeksforgeeks-notes/12-sql-subqueries/notes.md) and [SQL operators (EXISTS, ANY, ALL)](../../../sql/geeksforgeeks-notes/07-sql-operators/notes.md).

## ===== Mini project: Online course platform =====
A small learning platform has students, courses and enrollments. A score is NULL until the course is graded. We answer eight questions using subqueries, EXISTS, ANY/ALL and LATERAL.

```
students                     courses                          enrollments
+----+-------+--------+      +-----+--------------+------+    +------------+-----------+--------+
| id | name  | city   |      | id  | title        | fee  |    | student_id | course_id | score  |
+----+-------+--------+      +-----+--------------+------+    +------------+-----------+--------+
|  1 | Asha  | Pune   |      |  10 | SQL Basics   | 2000 |    | 1 Asha     | 10, 20, 30| 88,92,75
|  2 | Ravi  | Delhi  |      |  20 | Postgres Pro | 3500 |    | 2 Ravi     | 10, 30    | 55,NULL
|  3 | Neha  | Pune   |      |  30 | Python       | 2500 |    | 3 Neha     | 10, 20    | 91,67
|  4 | Karan | Mumbai |      |  40 | Data Viz     | 1500 |    | 4 Karan    | 30        | 82
|  5 | Diya  | Delhi  |      +-----+--------------+------+    | 5 Diya     | 20        | 48
|  6 | Om    | Mumbai |                                       | 6 Om       | (none)    |
+----+-------+--------+                                       +------------+-----------+--------+
```

```sql
DROP TABLE IF EXISTS enrollments CASCADE;
DROP TABLE IF EXISTS students CASCADE;
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE students (student_id int PRIMARY KEY, name text NOT NULL, city text NOT NULL);
CREATE TABLE courses  (course_id int PRIMARY KEY, title text NOT NULL, fee int NOT NULL);
CREATE TABLE enrollments (
  student_id int REFERENCES students,
  course_id  int REFERENCES courses,
  score      int,                       -- NULL = not graded yet
  PRIMARY KEY (student_id, course_id)
);
INSERT INTO students VALUES
  (1, 'Asha', 'Pune'), (2, 'Ravi', 'Delhi'), (3, 'Neha', 'Pune'),
  (4, 'Karan', 'Mumbai'), (5, 'Diya', 'Delhi'), (6, 'Om', 'Mumbai');
INSERT INTO courses VALUES (10, 'SQL Basics', 2000), (20, 'Postgres Pro', 3500), (30, 'Python', 2500), (40, 'Data Viz', 1500);
INSERT INTO enrollments VALUES
  (1, 10, 88), (1, 20, 92), (1, 30, 75),
  (2, 10, 55), (2, 30, NULL),
  (3, 10, 91), (3, 20, 67),
  (4, 30, 82),
  (5, 20, 48);

-- Q1. Courses nobody has joined (NOT EXISTS)
SELECT c.title
FROM courses c
WHERE NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.course_id = c.course_id);
--   title
-- ----------
--  Data Viz

-- Q2. Students who have not joined any course (NOT EXISTS)
SELECT s.name
FROM students s
WHERE NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id);
--  name
-- ------
--  Om

-- Q3. Students taking more courses than the average enrolled student (subquery in FROM + HAVING)
SELECT s.name, COUNT(*) AS courses_taken
FROM students s
JOIN enrollments e ON e.student_id = s.student_id
GROUP BY s.student_id, s.name
HAVING COUNT(*) > (SELECT AVG(cnt)
                   FROM (SELECT COUNT(*) AS cnt FROM enrollments GROUP BY student_id) AS per_student)
ORDER BY s.student_id;
--  name | courses_taken
-- ------+---------------
--  Asha |             3
--  Ravi |             2
--  Neha |             2

-- Q4. Top scorer of each course; ungraded scores go last; keep courses with no students (LEFT JOIN LATERAL)
SELECT c.title, best.name, best.score
FROM courses c
LEFT JOIN LATERAL (
  SELECT s.name, e.score
  FROM enrollments e JOIN students s ON s.student_id = e.student_id
  WHERE e.course_id = c.course_id
  ORDER BY e.score DESC NULLS LAST
  LIMIT 1
) AS best ON true
ORDER BY c.course_id;
--     title     |  name  | score
-- --------------+--------+--------
--  SQL Basics   | Neha   |     91
--  Postgres Pro | Asha   |     92
--  Python       | Karan  |     82
--  Data Viz     | (null) | (null)

-- Q5. Students who scored 60+ in EVERY graded course (ALL + correlated subquery)
--     EXISTS is needed: without it Om (no courses = empty set) would pass "ALL"
SELECT s.name
FROM students s
WHERE 60 <= ALL (SELECT e.score FROM enrollments e
                 WHERE e.student_id = s.student_id AND e.score IS NOT NULL)
  AND EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id)
ORDER BY s.student_id;
--  name
-- -------
--  Asha
--  Neha
--  Karan

-- Q6. Students and revenue per course (scalar subqueries in SELECT)
SELECT c.title, c.fee,
       (SELECT COUNT(*) FROM enrollments e WHERE e.course_id = c.course_id)         AS students,
       c.fee * (SELECT COUNT(*) FROM enrollments e WHERE e.course_id = c.course_id) AS revenue
FROM courses c
ORDER BY revenue DESC;
--     title     | fee  | students | revenue
-- --------------+------+----------+---------
--  Postgres Pro | 3500 |        3 |   10500
--  Python       | 2500 |        3 |    7500
--  SQL Basics   | 2000 |        3 |    6000
--  Data Viz     | 1500 |        0 |       0

-- Q7. Enrollments where the student beat that course's average score (correlated subquery)
SELECT s.name, c.title, e.score
FROM enrollments e
JOIN students s ON s.student_id = e.student_id
JOIN courses  c ON c.course_id  = e.course_id
WHERE e.score > (SELECT AVG(x.score) FROM enrollments x WHERE x.course_id = e.course_id)
ORDER BY s.student_id, c.course_id;
--  name  |    title     | score
-- -------+--------------+-------
--  Asha  | SQL Basics   |    88
--  Asha  | Postgres Pro |    92
--  Neha  | SQL Basics   |    91
--  Karan | Python       |    82

-- Q8. Pune students enrolled in any course that costs more than 3000 (= ANY with a nested subquery)
SELECT s.name
FROM students s
WHERE s.city = 'Pune'
  AND s.student_id = ANY (SELECT e.student_id FROM enrollments e
                          WHERE e.course_id IN (SELECT course_id FROM courses WHERE fee > 3000))
ORDER BY s.student_id;
--  name
-- ------
--  Asha
--  Neha
```
How Q7 gets its averages (AVG skips the NULL score):
```
SQL Basics   : (88 + 55 + 91) / 3 = 78     -> Asha 88, Neha 91 beat it
Postgres Pro : (92 + 67 + 48) / 3 = 69     -> Asha 92 beats it
Python       : (75 + 82) / 2      = 78.5   -> Karan 82 beats it (Ravi's NULL is ignored)
```

What the platform learns:
- "Data Viz" has no students, and Om has never enrolled, so both need a marketing push.
- Postgres Pro brings the most revenue.
- Asha, Neha and Karan are passing everything they have been graded on.

### One line to remember
A subquery is a query inside a query: single-row ones pair with `=`/`>`, multi-row ones with `IN`/`ANY`/`ALL`, correlated ones run per outer row; use `EXISTS`/`NOT EXISTS` for "is there a match?", remember ALL over an empty set is TRUE, and reach for `LATERAL` when a FROM-subquery must see the current row.

## ===== Practice questions =====
**1.** Find products priced higher than **every** product in the 'Stationery' category, in two different ways.
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS products CASCADE;
CREATE TABLE products (product_id int PRIMARY KEY, name text, category text, price int);
INSERT INTO products VALUES
  (1, 'Pen', 'Stationery', 20), (2, 'Notebook', 'Stationery', 60),
  (3, 'Lamp', 'Home', 900), (4, 'Mug', 'Home', 50);

SELECT name FROM products
WHERE price > ALL (SELECT price FROM products WHERE category = 'Stationery')
ORDER BY product_id;
--  name
-- ------
--  Lamp

SELECT name FROM products
WHERE price > (SELECT MAX(price) FROM products WHERE category = 'Stationery')
ORDER BY product_id;
--  name
-- ------
--  Lamp
```
Both give Lamp. They differ only when the category has **no** products: `> ALL (empty)` is TRUE (every product returned), `> (SELECT MAX ...)` is `> NULL` (nothing returned).
</details>

**2.** `SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders);` returns nothing, even though some customers clearly have no orders. What is the likely cause and the fix?
<details><summary>Answer</summary>

`orders.customer_id` contains at least one **NULL**. `id NOT IN (..., NULL)` is never TRUE, so no row passes. Fix with `NOT EXISTS`:

```sql
DROP TABLE IF EXISTS customers CASCADE;
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE customers (id int PRIMARY KEY, name text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int);
INSERT INTO customers VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha');
INSERT INTO orders VALUES (10, 1), (11, NULL);

SELECT name FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)
ORDER BY id;
--  name
-- ------
--  Ravi
--  Neha
```
(Or add `WHERE customer_id IS NOT NULL` inside the NOT IN subquery.)
</details>

**3.** Is this subquery correlated? `SELECT name FROM employees WHERE dept_id IN (SELECT dept_id FROM departments WHERE location = 'Pune');`
<details><summary>Answer</summary>

No. The inner query uses only `departments` columns and can run on its own, once. It is a **multi-row, non-correlated** subquery. It would be correlated only if it referred to an outer column such as `employees.salary`.
</details>

**4.** Write "the latest 2 orders of each customer" in Postgres.
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS customers CASCADE;
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, name text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, ordered_on date);
INSERT INTO customers VALUES (1, 'Asha'), (2, 'Ravi');
INSERT INTO orders VALUES
  (1, 1, '2026-01-01'), (2, 1, '2026-02-01'), (3, 1, '2026-03-01'),
  (4, 2, '2026-01-15');

SELECT c.name, o.order_id, o.ordered_on
FROM customers c
CROSS JOIN LATERAL (
  SELECT order_id, ordered_on FROM orders
  WHERE orders.customer_id = c.customer_id
  ORDER BY ordered_on DESC LIMIT 2
) AS o
ORDER BY c.name, o.ordered_on DESC;
--  name | order_id | ordered_on
-- ------+----------+------------
--  Asha |        3 | 2026-03-01
--  Asha |        2 | 2026-02-01
--  Ravi |        4 | 2026-01-15
```
`LATERAL` lets the subquery use `c.customer_id`, and `LIMIT 2` picks two rows per customer.
</details>
