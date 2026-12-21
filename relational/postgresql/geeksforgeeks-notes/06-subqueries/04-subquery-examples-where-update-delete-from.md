# Subquery Examples: WHERE, UPDATE, DELETE, FROM
> Part of **Subqueries** (GeeksforGeeks PostgreSQL tutorial, section 6). Notes are in my own words.


## Subquery in WHERE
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

## Subquery with UPDATE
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

## Subquery with DELETE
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

## Subquery in FROM (derived table)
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

## Subquery or CTE? (my addition)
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

---
← [Types of Subqueries](03-types-of-subqueries.md) | [Section overview](README.md) · [Quick view](notes.md) | [EXISTS Operator](05-exists-operator.md) →
