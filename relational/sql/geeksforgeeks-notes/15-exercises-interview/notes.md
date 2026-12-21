# SQL Exercises, Interview Questions and Cheat Sheet
> Source topics: GeeksforGeeks SQL tutorial, section 15. Notes are in my own words.

This section is **my own practice material**. I only looked at which topics the exercise, interview and cheat-sheet pages test, then wrote new questions, data, answers and layout. Everything below is therefore (my addition).

Topics in this file:
1. Practice schema
2. 40 exercises (easy → hard) with runnable answers
3. 40 interview questions with short answers
4. Cheat sheet (PostgreSQL) + MySQL / SQL Server differences
5. Projects to build

## ===== Practice Schema =====

One small company + shop database. Run this block once to explore freely.

```
departments 1 ──< employees >── self (manager_id)
     │               │
     └──< projects >─┴──< assignments (emp_id, project_id, hours)

customers 1 ──< orders
```

Things hidden in the data on purpose (they make the exercises interesting):
- **Sara** has no department (`dept_id` NULL). **Research** has no employees.
- **Ravi and Karan** earn the same salary (ties for ranking).
- **Dev** earns more than his manager Priya.
- Project **Archive** has no department and nobody assigned.
- **Omar** never ordered. Orders **8 and 9** are duplicates. Order ids **4 and 10** are missing (gaps).

```sql
DROP TABLE IF EXISTS assignments, projects, orders, customers, employees, departments CASCADE;

CREATE TABLE departments (
    dept_id   int PRIMARY KEY,
    dept_name text NOT NULL,
    location  text
);
CREATE TABLE employees (
    emp_id     int PRIMARY KEY,
    name       text NOT NULL,
    dept_id    int REFERENCES departments(dept_id),
    manager_id int REFERENCES employees(emp_id),
    salary     int CHECK (salary > 0),
    hire_date  date
);
CREATE TABLE projects (
    project_id int PRIMARY KEY,
    name       text NOT NULL,
    dept_id    int REFERENCES departments(dept_id),
    budget     int
);
CREATE TABLE assignments (
    emp_id     int REFERENCES employees(emp_id),
    project_id int REFERENCES projects(project_id),
    hours      int,
    PRIMARY KEY (emp_id, project_id)
);
CREATE TABLE customers (
    customer_id int PRIMARY KEY,
    name        text NOT NULL,
    city        text,
    signup_date date
);
CREATE TABLE orders (
    order_id    int PRIMARY KEY,
    customer_id int REFERENCES customers(customer_id),
    order_date  date,
    amount      int,
    status      text
);

INSERT INTO departments VALUES (1,'Engineering','Pune'), (2,'HR','Delhi'), (3,'Sales','Mumbai'), (4,'Research','Pune');
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');
INSERT INTO projects VALUES
  (101,'Portal',1,500000), (102,'Payroll',2,200000), (103,'CRM',3,300000),
  (104,'AI Lab',1,800000), (105,'Archive',NULL,50000);
INSERT INTO assignments VALUES
  (2,101,120), (3,101,80), (3,104,40), (4,104,100),
  (5,102,60),  (7,103,90), (8,103,30), (2,104,20);
INSERT INTO customers VALUES
  (1,'Asha Rao','Pune','2025-11-01'), (2,'Vikram Shah','Delhi','2025-12-10'),
  (3,'Lina Das','Mumbai','2026-01-02'), (4,'Omar Khan','Pune','2026-02-20');
INSERT INTO orders VALUES
  (1,1,'2026-01-05',1200,'delivered'), (2,1,'2026-01-20',800,'delivered'),
  (3,2,'2026-01-22',450,'cancelled'),  (5,2,'2026-02-03',1500,'shipped'),
  (6,3,'2026-02-14',2500,'delivered'), (7,1,'2026-02-28',600,'shipped'),
  (8,3,'2026-03-02',900,'pending'),    (9,3,'2026-03-02',900,'pending'),
  (11,2,'2026-03-15',700,'delivered');

SELECT (SELECT count(*) FROM employees) AS employees,
       (SELECT count(*) FROM orders)    AS orders;
--  employees | orders
-- -----------+--------
--          9 |      9
```

**How the answers work:** every answer block below **re-creates only the tables it needs** (same data as above) and then runs the query, so you can paste any single answer into an empty database. The output is in comments.

## ===== Exercises =====

### Level 1 — Filtering and sorting

**Ex 1.** List employees earning more than 70,000, highest salary first.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

SELECT name, salary
FROM employees
WHERE salary > 70000
ORDER BY salary DESC, name;
--  name  | salary
-- -------+--------
--  Meera | 150000
--  Asha  |  90000
--  Karan |  75000
--  Ravi  |  75000
```
</details>

**Ex 2.** List employees hired in 2020 or 2021, oldest hire first.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

SELECT name, hire_date
FROM employees
WHERE hire_date >= '2020-01-01' AND hire_date < '2022-01-01'   -- half-open range: safe for timestamps too
ORDER BY hire_date;
--  name  | hire_date
-- -------+------------
--  Ravi  | 2020-01-10
--  Priya | 2020-09-09
--  Karan | 2021-06-01
```
</details>

**Ex 3.** Find employees who are not in any department.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

SELECT name FROM employees WHERE dept_id IS NULL;   -- "= NULL" would return nothing
--  name
-- ------
--  Sara
```
</details>

**Ex 4.** Show the 3 highest-paid employees. If salaries tie, sort by name.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

SELECT name, salary
FROM employees
ORDER BY salary DESC, name
LIMIT 3;
--  name  | salary
-- -------+--------
--  Meera | 150000
--  Asha  |  90000
--  Karan |  75000

-- Include everyone tied with the 3rd row (Postgres 13+):
SELECT name, salary
FROM employees
ORDER BY salary DESC
FETCH FIRST 3 ROWS WITH TIES;
-- (Ravi and Karan are tied, so their order between themselves may vary)
--  name  | salary
-- -------+--------
--  Meera | 150000
--  Asha  |  90000
--  Ravi  |  75000
--  Karan |  75000
```
</details>

**Ex 5.** Show every name in upper case with its length, only for names containing the letter "a" (any case).

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

SELECT UPPER(name) AS name_upper, LENGTH(name) AS len
FROM employees
WHERE name ILIKE '%a%'
ORDER BY name;
--  name_upper | len
-- ------------+-----
--  ASHA       |   4
--  IMRAN      |   5
--  KARAN      |   5
--  MEERA      |   5
--  NEHA       |   4
--  PRIYA      |   5
--  RAVI       |   4
--  SARA       |   4
```
</details>

**Ex 6.** List the distinct customer cities in alphabetical order.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, name text, city text, signup_date date);
INSERT INTO customers VALUES
  (1,'Asha Rao','Pune','2025-11-01'), (2,'Vikram Shah','Delhi','2025-12-10'),
  (3,'Lina Das','Mumbai','2026-01-02'), (4,'Omar Khan','Pune','2026-02-20');

SELECT DISTINCT city FROM customers ORDER BY city;
--   city
-- --------
--  Delhi
--  Mumbai
--  Pune
```
</details>

**Ex 7.** Orders that are shipped or delivered and have an amount between 500 and 1,500 (inclusive).

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, order_date date, amount int, status text);
INSERT INTO orders VALUES
  (1,1,'2026-01-05',1200,'delivered'), (2,1,'2026-01-20',800,'delivered'),
  (3,2,'2026-01-22',450,'cancelled'),  (5,2,'2026-02-03',1500,'shipped'),
  (6,3,'2026-02-14',2500,'delivered'), (7,1,'2026-02-28',600,'shipped'),
  (8,3,'2026-03-02',900,'pending'),    (9,3,'2026-03-02',900,'pending'),
  (11,2,'2026-03-15',700,'delivered');

SELECT order_id, amount, status
FROM orders
WHERE status IN ('shipped', 'delivered')
  AND amount BETWEEN 500 AND 1500
ORDER BY order_id;
--  order_id | amount |  status
-- ----------+--------+-----------
--         1 |   1200 | delivered
--         2 |    800 | delivered
--         5 |   1500 | shipped
--         7 |    600 | shipped
--        11 |    700 | delivered
```
</details>

**Ex 8.** Pagination: show page 2 of employees sorted by name, 3 per page.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

SELECT emp_id, name
FROM employees
ORDER BY name
LIMIT 3 OFFSET 3;          -- page n → OFFSET (n - 1) * 3
--  emp_id | name
-- --------+-------
--       4 | Karan
--       1 | Meera
--       5 | Neha
```
</details>

### Level 2 — Aggregates and grouping

**Ex 9.** For each department id (including "no department"), show head count and total salary.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

SELECT COALESCE(dept_id::text, 'none') AS dept, COUNT(*) AS head_count, SUM(salary) AS total_salary
FROM employees
GROUP BY dept_id
ORDER BY dept_id NULLS LAST;
--  dept | head_count | total_salary
-- ------+------------+--------------
--  1    |          4 |       390000
--  2    |          2 |       112000
--  3    |          2 |       138000
--  none |          1 |        40000
```
</details>

**Ex 10.** Department ids whose average salary is above 65,000.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

SELECT dept_id, ROUND(AVG(salary)) AS avg_salary
FROM employees
WHERE dept_id IS NOT NULL
GROUP BY dept_id
HAVING AVG(salary) > 65000          -- condition on an aggregate → HAVING
ORDER BY dept_id;
--  dept_id | avg_salary
-- ---------+------------
--        1 |      97500
--        3 |      69000
```
</details>

**Ex 11.** For each customer id: number of orders, smallest, largest and average amount (ignore cancelled orders).

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, order_date date, amount int, status text);
INSERT INTO orders VALUES
  (1,1,'2026-01-05',1200,'delivered'), (2,1,'2026-01-20',800,'delivered'),
  (3,2,'2026-01-22',450,'cancelled'),  (5,2,'2026-02-03',1500,'shipped'),
  (6,3,'2026-02-14',2500,'delivered'), (7,1,'2026-02-28',600,'shipped'),
  (8,3,'2026-03-02',900,'pending'),    (9,3,'2026-03-02',900,'pending'),
  (11,2,'2026-03-15',700,'delivered');

SELECT customer_id,
       COUNT(*)              AS orders,
       MIN(amount)           AS smallest,
       MAX(amount)           AS largest,
       ROUND(AVG(amount), 1) AS average
FROM orders
WHERE status <> 'cancelled'
GROUP BY customer_id
ORDER BY customer_id;
--  customer_id | orders | smallest | largest | average
-- -------------+--------+----------+---------+---------
--            1 |      3 |      600 |    1200 |   866.7
--            2 |      2 |      700 |    1500 |  1100.0
--            3 |      3 |      900 |    2500 |  1433.3
```
</details>

**Ex 12.** Number of orders and revenue per month.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, order_date date, amount int, status text);
INSERT INTO orders VALUES
  (1,1,'2026-01-05',1200,'delivered'), (2,1,'2026-01-20',800,'delivered'),
  (3,2,'2026-01-22',450,'cancelled'),  (5,2,'2026-02-03',1500,'shipped'),
  (6,3,'2026-02-14',2500,'delivered'), (7,1,'2026-02-28',600,'shipped'),
  (8,3,'2026-03-02',900,'pending'),    (9,3,'2026-03-02',900,'pending'),
  (11,2,'2026-03-15',700,'delivered');

SELECT to_char(date_trunc('month', order_date), 'YYYY-MM') AS month,
       COUNT(*)    AS orders,
       SUM(amount) AS revenue
FROM orders
GROUP BY date_trunc('month', order_date)
ORDER BY 1;
--   month  | orders | revenue
-- ---------+--------+---------
--  2026-01 |      3 |    2450
--  2026-02 |      3 |    4600
--  2026-03 |      3 |    2500
```
</details>

**Ex 13.** How many employees were hired each year?

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

SELECT EXTRACT(YEAR FROM hire_date)::int AS year, COUNT(*) AS hired
FROM employees
GROUP BY 1
ORDER BY 1;
--  year | hired
-- ------+-------
--  2018 |     1
--  2019 |     2
--  2020 |     2
--  2021 |     1
--  2022 |     1
--  2023 |     1
--  2024 |     1
```
</details>

### Level 3 — Joins

**Ex 14.** Show each employee with their department name (only employees that have a department).

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id int PRIMARY KEY, dept_name text, location text);
INSERT INTO departments VALUES (1,'Engineering','Pune'), (2,'HR','Delhi'), (3,'Sales','Mumbai'), (4,'Research','Pune');

SELECT e.name, d.dept_name
FROM employees e
JOIN departments d ON d.dept_id = e.dept_id
ORDER BY d.dept_name, e.name;
--  name  |  dept_name
-- -------+-------------
--  Asha  | Engineering
--  Karan | Engineering
--  Meera | Engineering
--  Ravi  | Engineering
--  Imran | HR
--  Neha  | HR
--  Dev   | Sales
--  Priya | Sales
```
</details>

**Ex 15.** Same as Ex 14 but keep employees without a department; show "No department" for them.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id int PRIMARY KEY, dept_name text, location text);
INSERT INTO departments VALUES (1,'Engineering','Pune'), (2,'HR','Delhi'), (3,'Sales','Mumbai'), (4,'Research','Pune');

SELECT e.name, COALESCE(d.dept_name, 'No department') AS dept_name
FROM employees e
LEFT JOIN departments d ON d.dept_id = e.dept_id
WHERE e.dept_id IS NULL OR d.dept_name = 'HR'      -- just to keep the output short
ORDER BY e.name;
--  name  |   dept_name
-- -------+---------------
--  Imran | HR
--  Neha  | HR
--  Sara  | No department
```
</details>

**Ex 16.** Which departments have no employees? (anti-join)

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id int PRIMARY KEY, dept_name text, location text);
INSERT INTO departments VALUES (1,'Engineering','Pune'), (2,'HR','Delhi'), (3,'Sales','Mumbai'), (4,'Research','Pune');

-- Way 1: LEFT JOIN + IS NULL
SELECT d.dept_name
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id
WHERE e.emp_id IS NULL;
--  dept_name
-- -----------
--  Research

-- Way 2: NOT EXISTS (usually the clearest)
SELECT d.dept_name
FROM departments d
WHERE NOT EXISTS (SELECT 1 FROM employees e WHERE e.dept_id = d.dept_id);
--  dept_name
-- -----------
--  Research
```
</details>

**Ex 17.** Show each employee with their manager's name (self join). The top boss shows "-".

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

SELECT e.name AS employee, COALESCE(m.name, '-') AS manager
FROM employees e
LEFT JOIN employees m ON m.emp_id = e.manager_id
ORDER BY e.emp_id;
--  employee | manager
-- ----------+---------
--  Meera    | -
--  Asha     | Meera
--  Ravi     | Asha
--  Karan    | Asha
--  Neha     | Meera
--  Imran    | Neha
--  Priya    | Meera
--  Dev      | Priya
--  Sara     | Meera
```
</details>

**Ex 18.** Find employees who earn more than their manager.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

SELECT e.name, e.salary, m.name AS manager, m.salary AS manager_salary
FROM employees e
JOIN employees m ON m.emp_id = e.manager_id
WHERE e.salary > m.salary;
--  name | salary | manager | manager_salary
-- ------+--------+---------+----------------
--  Dev  |  70000 | Priya   |          68000
```
</details>

**Ex 19.** Total hours booked on every project, including projects with no hours (show 0).

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS projects CASCADE;
CREATE TABLE projects (project_id int PRIMARY KEY, name text, dept_id int, budget int);
INSERT INTO projects VALUES
  (101,'Portal',1,500000), (102,'Payroll',2,200000), (103,'CRM',3,300000),
  (104,'AI Lab',1,800000), (105,'Archive',NULL,50000);
DROP TABLE IF EXISTS assignments CASCADE;
CREATE TABLE assignments (emp_id int, project_id int, hours int, PRIMARY KEY (emp_id, project_id));
INSERT INTO assignments VALUES
  (2,101,120), (3,101,80), (3,104,40), (4,104,100),
  (5,102,60),  (7,103,90), (8,103,30), (2,104,20);

SELECT p.name, COALESCE(SUM(a.hours), 0) AS total_hours
FROM projects p
LEFT JOIN assignments a ON a.project_id = p.project_id
GROUP BY p.project_id, p.name
ORDER BY total_hours DESC, p.name;
--   name   | total_hours
-- ---------+-------------
--  Portal  |         200
--  AI Lab  |         160
--  CRM     |         120
--  Payroll |          60
--  Archive |           0
```
</details>

**Ex 20.** Total amount spent by every customer, including customers with no orders.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, name text, city text, signup_date date);
INSERT INTO customers VALUES
  (1,'Asha Rao','Pune','2025-11-01'), (2,'Vikram Shah','Delhi','2025-12-10'),
  (3,'Lina Das','Mumbai','2026-01-02'), (4,'Omar Khan','Pune','2026-02-20');
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, order_date date, amount int, status text);
INSERT INTO orders VALUES
  (1,1,'2026-01-05',1200,'delivered'), (2,1,'2026-01-20',800,'delivered'),
  (3,2,'2026-01-22',450,'cancelled'),  (5,2,'2026-02-03',1500,'shipped'),
  (6,3,'2026-02-14',2500,'delivered'), (7,1,'2026-02-28',600,'shipped'),
  (8,3,'2026-03-02',900,'pending'),    (9,3,'2026-03-02',900,'pending'),
  (11,2,'2026-03-15',700,'delivered');

SELECT c.name, COUNT(o.order_id) AS orders, COALESCE(SUM(o.amount), 0) AS spent
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id     -- COUNT(o.order_id), not COUNT(*): gives 0 for Omar
GROUP BY c.customer_id, c.name
ORDER BY spent DESC;
--     name     | orders | spent
-- -------------+--------+-------
--  Lina Das    |      3 |  4300
--  Vikram Shah |      3 |  2650
--  Asha Rao    |      3 |  2600
--  Omar Khan   |      0 |     0
```
</details>

**Ex 21.** Employees working on more than one project, with the project names in one column.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');
DROP TABLE IF EXISTS projects CASCADE;
CREATE TABLE projects (project_id int PRIMARY KEY, name text, dept_id int, budget int);
INSERT INTO projects VALUES
  (101,'Portal',1,500000), (102,'Payroll',2,200000), (103,'CRM',3,300000),
  (104,'AI Lab',1,800000), (105,'Archive',NULL,50000);
DROP TABLE IF EXISTS assignments CASCADE;
CREATE TABLE assignments (emp_id int, project_id int, hours int, PRIMARY KEY (emp_id, project_id));
INSERT INTO assignments VALUES
  (2,101,120), (3,101,80), (3,104,40), (4,104,100),
  (5,102,60),  (7,103,90), (8,103,30), (2,104,20);

SELECT e.name, COUNT(*) AS projects, string_agg(p.name, ', ' ORDER BY p.name) AS project_names
FROM assignments a
JOIN employees e ON e.emp_id = a.emp_id
JOIN projects  p ON p.project_id = a.project_id
GROUP BY e.emp_id, e.name
HAVING COUNT(*) > 1
ORDER BY e.name;
--  name | projects | project_names
-- ------+----------+----------------
--  Asha |        2 | AI Lab, Portal
--  Ravi |        2 | AI Lab, Portal
```
</details>

### Level 4 — Subqueries

**Ex 22.** Employees who earn more than the company average.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees)
ORDER BY salary DESC;
--  name  | salary
-- -------+--------
--  Meera | 150000
--  Asha  |  90000
```
</details>

**Ex 23.** Employees who earn more than the average of **their own** department (correlated subquery).

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

SELECT e.name, e.dept_id, e.salary
FROM employees e
WHERE e.salary > (SELECT AVG(x.salary) FROM employees x WHERE x.dept_id = e.dept_id)
ORDER BY e.dept_id, e.name;
--  name  | dept_id | salary
-- -------+---------+--------
--  Meera |       1 | 150000
--  Neha  |       2 |  60000
--  Dev   |       3 |  70000
```
</details>

**Ex 24.** Customers who have never placed an order.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, name text, city text, signup_date date);
INSERT INTO customers VALUES
  (1,'Asha Rao','Pune','2025-11-01'), (2,'Vikram Shah','Delhi','2025-12-10'),
  (3,'Lina Das','Mumbai','2026-01-02'), (4,'Omar Khan','Pune','2026-02-20');
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, order_date date, amount int, status text);
INSERT INTO orders VALUES
  (1,1,'2026-01-05',1200,'delivered'), (2,1,'2026-01-20',800,'delivered'),
  (3,2,'2026-01-22',450,'cancelled'),  (5,2,'2026-02-03',1500,'shipped'),
  (6,3,'2026-02-14',2500,'delivered'), (7,1,'2026-02-28',600,'shipped'),
  (8,3,'2026-03-02',900,'pending'),    (9,3,'2026-03-02',900,'pending'),
  (11,2,'2026-03-15',700,'delivered');

SELECT name
FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);
--    name
-- -----------
--  Omar Khan
-- Avoid NOT IN here if the subquery column can be NULL: one NULL makes NOT IN return no rows.
```
</details>

**Ex 25.** Projects whose budget is bigger than **every** project of department 3.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS projects CASCADE;
CREATE TABLE projects (project_id int PRIMARY KEY, name text, dept_id int, budget int);
INSERT INTO projects VALUES
  (101,'Portal',1,500000), (102,'Payroll',2,200000), (103,'CRM',3,300000),
  (104,'AI Lab',1,800000), (105,'Archive',NULL,50000);

SELECT name, budget
FROM projects
WHERE budget > ALL (SELECT budget FROM projects WHERE dept_id = 3)
ORDER BY budget DESC;
--   name  | budget
-- --------+--------
--  AI Lab | 800000
--  Portal | 500000
```
</details>

### Level 5 — Window functions

**Ex 26.** Rank employees by salary inside each department (ties share a rank, no gaps).

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

SELECT dept_id, name, salary,
       DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk
FROM employees
WHERE dept_id IS NOT NULL
ORDER BY dept_id, rnk, name;
--  dept_id | name  | salary | rnk
-- ---------+-------+--------+-----
--        1 | Meera | 150000 |   1
--        1 | Asha  |  90000 |   2
--        1 | Karan |  75000 |   3
--        1 | Ravi  |  75000 |   3
--        2 | Neha  |  60000 |   1
--        2 | Imran |  52000 |   2
--        3 | Dev   |  70000 |   1
--        3 | Priya |  68000 |   2
```
</details>

**Ex 27.** The highest-paid employee(s) in each department.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

WITH ranked AS (
    SELECT dept_id, name, salary,
           RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS r
    FROM employees
    WHERE dept_id IS NOT NULL
)
SELECT dept_id, name, salary FROM ranked WHERE r = 1 ORDER BY dept_id;
--  dept_id | name  | salary
-- ---------+-------+--------
--        1 | Meera | 150000
--        2 | Neha  |  60000
--        3 | Dev   |  70000

-- Postgres shortcut: DISTINCT ON keeps the first row per group (only one row even on ties)
SELECT DISTINCT ON (dept_id) dept_id, name, salary
FROM employees
WHERE dept_id IS NOT NULL
ORDER BY dept_id, salary DESC, name;
--  dept_id | name  | salary
-- ---------+-------+--------
--        1 | Meera | 150000
--        2 | Neha  |  60000
--        3 | Dev   |  70000
```
</details>

**Ex 28.** The second-highest **distinct** salary. Give three ways.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

-- Way 1: subquery with MAX
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
--  second_highest
-- ----------------
--           90000

-- Way 2: DISTINCT + OFFSET
SELECT DISTINCT salary AS second_highest
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
--  second_highest
-- ----------------
--           90000

-- Way 3: DENSE_RANK (works for any N)
SELECT DISTINCT salary AS second_highest
FROM (SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS dr FROM employees) t
WHERE dr = 2;
--  second_highest
-- ----------------
--           90000
```
</details>

**Ex 29.** Write a reusable function that returns the Nth-highest distinct salary (NULL if there is none). Test N = 3 and N = 20.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

CREATE OR REPLACE FUNCTION nth_highest_salary(n int) RETURNS int
LANGUAGE sql STABLE AS $$
    SELECT salary
    FROM (SELECT DISTINCT salary FROM employees) s
    ORDER BY salary DESC
    LIMIT 1 OFFSET n - 1;
$$;

SELECT nth_highest_salary(3) AS third, nth_highest_salary(20) AS twentieth;
--  third | twentieth
-- -------+-----------
--  75000 |
-- Third distinct value is 75000 (150000, 90000, 75000); Ravi and Karan count once.
```
</details>

**Ex 30.** Running total of revenue by order date (ignore cancelled orders).

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, order_date date, amount int, status text);
INSERT INTO orders VALUES
  (1,1,'2026-01-05',1200,'delivered'), (2,1,'2026-01-20',800,'delivered'),
  (3,2,'2026-01-22',450,'cancelled'),  (5,2,'2026-02-03',1500,'shipped'),
  (6,3,'2026-02-14',2500,'delivered'), (7,1,'2026-02-28',600,'shipped'),
  (8,3,'2026-03-02',900,'pending'),    (9,3,'2026-03-02',900,'pending'),
  (11,2,'2026-03-15',700,'delivered');

SELECT order_id, order_date, amount,
       SUM(amount) OVER (ORDER BY order_date, order_id
                         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM orders
WHERE status <> 'cancelled'
ORDER BY order_date, order_id;
--  order_id | order_date | amount | running_total
-- ----------+------------+--------+---------------
--         1 | 2026-01-05 |   1200 |          1200
--         2 | 2026-01-20 |    800 |          2000
--         5 | 2026-02-03 |   1500 |          3500
--         6 | 2026-02-14 |   2500 |          6000
--         7 | 2026-02-28 |    600 |          6600
--         8 | 2026-03-02 |    900 |          7500
--         9 | 2026-03-02 |    900 |          8400
--        11 | 2026-03-15 |    700 |          9100
```
</details>

**Ex 31.** For each order, show the customer's previous order amount and the number of days since that order.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, order_date date, amount int, status text);
INSERT INTO orders VALUES
  (1,1,'2026-01-05',1200,'delivered'), (2,1,'2026-01-20',800,'delivered'),
  (3,2,'2026-01-22',450,'cancelled'),  (5,2,'2026-02-03',1500,'shipped'),
  (6,3,'2026-02-14',2500,'delivered'), (7,1,'2026-02-28',600,'shipped'),
  (8,3,'2026-03-02',900,'pending'),    (9,3,'2026-03-02',900,'pending'),
  (11,2,'2026-03-15',700,'delivered');

SELECT customer_id, order_id, order_date, amount,
       LAG(amount)     OVER w AS prev_amount,
       order_date - LAG(order_date) OVER w AS days_since_prev
FROM orders
WINDOW w AS (PARTITION BY customer_id ORDER BY order_date, order_id)
ORDER BY customer_id, order_date, order_id;
--  customer_id | order_id | order_date | amount | prev_amount | days_since_prev
-- -------------+----------+------------+--------+-------------+-----------------
--            1 |        1 | 2026-01-05 |   1200 |             |
--            1 |        2 | 2026-01-20 |    800 |        1200 |              15
--            1 |        7 | 2026-02-28 |    600 |         800 |              39
--            2 |        3 | 2026-01-22 |    450 |             |
--            2 |        5 | 2026-02-03 |   1500 |         450 |              12
--            2 |       11 | 2026-03-15 |    700 |        1500 |              40
--            3 |        6 | 2026-02-14 |   2500 |             |
--            3 |        8 | 2026-03-02 |    900 |        2500 |              16
--            3 |        9 | 2026-03-02 |    900 |         900 |               0
```
</details>

**Ex 32.** What percentage of their department's salary bill does each employee earn?

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

SELECT dept_id, name, salary,
       ROUND(100.0 * salary / SUM(salary) OVER (PARTITION BY dept_id), 1) AS pct_of_dept
FROM employees
WHERE dept_id IS NOT NULL
ORDER BY dept_id, salary DESC, name;
--  dept_id | name  | salary | pct_of_dept
-- ---------+-------+--------+-------------
--        1 | Meera | 150000 |        38.5
--        1 | Asha  |  90000 |        23.1
--        1 | Karan |  75000 |        19.2
--        1 | Ravi  |  75000 |        19.2
--        2 | Neha  |  60000 |        53.6
--        2 | Imran |  52000 |        46.4
--        3 | Dev   |  70000 |        50.7
--        3 | Priya |  68000 |        49.3
```
</details>

### Level 6 — CTEs and recursion

**Ex 33.** Using CTEs, list departments whose total salary bill is above the average department bill.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');
DROP TABLE IF EXISTS departments CASCADE;
CREATE TABLE departments (dept_id int PRIMARY KEY, dept_name text, location text);
INSERT INTO departments VALUES (1,'Engineering','Pune'), (2,'HR','Delhi'), (3,'Sales','Mumbai'), (4,'Research','Pune');

WITH dept_bill AS (
    SELECT dept_id, SUM(salary) AS bill
    FROM employees
    WHERE dept_id IS NOT NULL
    GROUP BY dept_id
),
avg_bill AS (
    SELECT AVG(bill) AS avg_bill FROM dept_bill
)
SELECT d.dept_name, b.bill, ROUND(a.avg_bill) AS avg_bill
FROM dept_bill b
JOIN departments d ON d.dept_id = b.dept_id
CROSS JOIN avg_bill a
WHERE b.bill > a.avg_bill;
--   dept_name  |  bill  | avg_bill
-- -------------+--------+----------
--  Engineering | 390000 |   213333
```
</details>

**Ex 34.** Show Dev's full reporting chain up to the top boss (recursive CTE going **up** the tree).

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

WITH RECURSIVE chain AS (
    SELECT emp_id, name, manager_id, 0 AS steps_up
    FROM employees WHERE name = 'Dev'                 -- anchor: start at Dev
    UNION ALL
    SELECT m.emp_id, m.name, m.manager_id, c.steps_up + 1
    FROM employees m
    JOIN chain c ON m.emp_id = c.manager_id           -- go to the manager
)
SELECT string_agg(name, ' -> ' ORDER BY steps_up) AS chain FROM chain;
--          chain
-- -----------------------
--  Dev -> Priya -> Meera
```
</details>

**Ex 35.** For each manager, count **all** people under them (direct and indirect reports).

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

WITH RECURSIVE tree AS (
    -- every (manager, report) pair, starting with direct reports
    SELECT manager_id AS boss, emp_id AS report
    FROM employees WHERE manager_id IS NOT NULL
    UNION ALL
    -- extend: the reports of my reports are also mine
    SELECT t.boss, e.emp_id
    FROM tree t
    JOIN employees e ON e.manager_id = t.report
)
SELECT m.name AS manager, COUNT(*) AS total_reports
FROM tree t
JOIN employees m ON m.emp_id = t.boss
GROUP BY m.name
ORDER BY total_reports DESC, m.name;
--  manager | total_reports
-- ---------+---------------
--  Meera   |             8
--  Asha    |             2
--  Neha    |             1
--  Priya   |             1
```
</details>

### Level 7 — Cleaning, gaps and reshaping

**Ex 36.** Find duplicate orders (same customer, date and amount) and how many copies each has.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, order_date date, amount int, status text);
INSERT INTO orders VALUES
  (1,1,'2026-01-05',1200,'delivered'), (2,1,'2026-01-20',800,'delivered'),
  (3,2,'2026-01-22',450,'cancelled'),  (5,2,'2026-02-03',1500,'shipped'),
  (6,3,'2026-02-14',2500,'delivered'), (7,1,'2026-02-28',600,'shipped'),
  (8,3,'2026-03-02',900,'pending'),    (9,3,'2026-03-02',900,'pending'),
  (11,2,'2026-03-15',700,'delivered');

SELECT customer_id, order_date, amount, COUNT(*) AS copies, array_agg(order_id ORDER BY order_id) AS ids
FROM orders
GROUP BY customer_id, order_date, amount
HAVING COUNT(*) > 1;
--  customer_id | order_date | amount | copies |  ids
-- -------------+------------+--------+--------+-------
--            3 | 2026-03-02 |    900 |      2 | {8,9}
```
</details>

**Ex 37.** Delete the duplicates, keeping the copy with the lowest `order_id`.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, order_date date, amount int, status text);
INSERT INTO orders VALUES
  (1,1,'2026-01-05',1200,'delivered'), (2,1,'2026-01-20',800,'delivered'),
  (3,2,'2026-01-22',450,'cancelled'),  (5,2,'2026-02-03',1500,'shipped'),
  (6,3,'2026-02-14',2500,'delivered'), (7,1,'2026-02-28',600,'shipped'),
  (8,3,'2026-03-02',900,'pending'),    (9,3,'2026-03-02',900,'pending'),
  (11,2,'2026-03-15',700,'delivered');

DELETE FROM orders
WHERE order_id IN (
    SELECT order_id
    FROM (SELECT order_id,
                 ROW_NUMBER() OVER (PARTITION BY customer_id, order_date, amount ORDER BY order_id) AS rn
          FROM orders) t
    WHERE rn > 1
)
RETURNING order_id AS deleted_id;
--  deleted_id
-- ------------
--           9

SELECT COUNT(*) AS orders_left FROM orders;
--  orders_left
-- -------------
--            8
```
</details>

**Ex 38.** Which `order_id` values are missing between the smallest and largest id?

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, order_date date, amount int, status text);
INSERT INTO orders VALUES
  (1,1,'2026-01-05',1200,'delivered'), (2,1,'2026-01-20',800,'delivered'),
  (3,2,'2026-01-22',450,'cancelled'),  (5,2,'2026-02-03',1500,'shipped'),
  (6,3,'2026-02-14',2500,'delivered'), (7,1,'2026-02-28',600,'shipped'),
  (8,3,'2026-03-02',900,'pending'),    (9,3,'2026-03-02',900,'pending'),
  (11,2,'2026-03-15',700,'delivered');

SELECT g AS missing_id
FROM generate_series((SELECT MIN(order_id) FROM orders), (SELECT MAX(order_id) FROM orders)) g
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.order_id = g)
ORDER BY g;
--  missing_id
-- ------------
--           4
--          10

-- Without generate_series (works in any DB): show each gap as a range
SELECT order_id + 1 AS gap_start, next_id - 1 AS gap_end
FROM (SELECT order_id, LEAD(order_id) OVER (ORDER BY order_id) AS next_id FROM orders) t
WHERE next_id - order_id > 1;
--  gap_start | gap_end
-- -----------+---------
--          4 |       4
--         10 |      10
```
</details>

**Ex 39.** Gaps and islands: from a login log, find each user's streaks of **consecutive** login days (start, end, length).

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS logins CASCADE;
CREATE TABLE logins (username text, login_day date);
INSERT INTO logins VALUES
  ('asha','2026-12-01'), ('asha','2026-12-02'), ('asha','2026-12-03'),
  ('asha','2026-12-06'), ('asha','2026-12-07'),
  ('ravi','2026-12-02'), ('ravi','2026-12-04');

-- Trick: day minus its row number is constant inside a run of consecutive days.
WITH numbered AS (
    SELECT DISTINCT username, login_day,
           login_day - (DENSE_RANK() OVER (PARTITION BY username ORDER BY login_day))::int AS grp
    FROM logins
)
SELECT username, MIN(login_day) AS streak_start, MAX(login_day) AS streak_end, COUNT(*) AS days
FROM numbered
GROUP BY username, grp
ORDER BY username, streak_start;
--  username | streak_start | streak_end | days
-- ----------+--------------+------------+------
--  asha     | 2026-12-01   | 2026-12-03 |    3
--  asha     | 2026-12-06   | 2026-12-07 |    2
--  ravi     | 2026-12-02   | 2026-12-02 |    1
--  ravi     | 2026-12-04   | 2026-12-04 |    1
```
</details>

**Ex 40.** Pivot: one row per customer, one column per month (Jan, Feb, Mar 2026) with revenue, plus a total. Show customers without orders too.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, name text, city text, signup_date date);
INSERT INTO customers VALUES
  (1,'Asha Rao','Pune','2025-11-01'), (2,'Vikram Shah','Delhi','2025-12-10'),
  (3,'Lina Das','Mumbai','2026-01-02'), (4,'Omar Khan','Pune','2026-02-20');
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, order_date date, amount int, status text);
INSERT INTO orders VALUES
  (1,1,'2026-01-05',1200,'delivered'), (2,1,'2026-01-20',800,'delivered'),
  (3,2,'2026-01-22',450,'cancelled'),  (5,2,'2026-02-03',1500,'shipped'),
  (6,3,'2026-02-14',2500,'delivered'), (7,1,'2026-02-28',600,'shipped'),
  (8,3,'2026-03-02',900,'pending'),    (9,3,'2026-03-02',900,'pending'),
  (11,2,'2026-03-15',700,'delivered');

SELECT c.name,
       COALESCE(SUM(o.amount) FILTER (WHERE o.order_date >= '2026-01-01' AND o.order_date < '2026-02-01'), 0) AS jan,
       COALESCE(SUM(o.amount) FILTER (WHERE o.order_date >= '2026-02-01' AND o.order_date < '2026-03-01'), 0) AS feb,
       COALESCE(SUM(o.amount) FILTER (WHERE o.order_date >= '2026-03-01' AND o.order_date < '2026-04-01'), 0) AS mar,
       COALESCE(SUM(o.amount), 0) AS total
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id AND o.status <> 'cancelled'
GROUP BY c.customer_id, c.name
ORDER BY total DESC;
--     name     | jan  | feb  | mar  | total
-- -------------+------+------+------+-------
--  Lina Das    |    0 | 2500 | 1800 |  4300
--  Asha Rao    | 2000 |  600 |    0 |  2600
--  Vikram Shah |    0 | 1500 |  700 |  2200
--  Omar Khan   |    0 |    0 |    0 |     0
```
</details>

## ===== Interview Questions =====

Short answers I can say out loud. Grouped by topic.

### Basics and commands

**Q1. What are the SQL command groups?**
**DDL** (define structure: `CREATE`, `ALTER`, `DROP`, `TRUNCATE`), **DML** (change data: `INSERT`, `UPDATE`, `DELETE`, `MERGE`), **DQL** (`SELECT`), **DCL** (rights: `GRANT`, `REVOKE`), **TCL** (transactions: `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`).

**Q2. `DELETE` vs `TRUNCATE` vs `DROP`?**
`DELETE` removes chosen rows (has `WHERE`, fires row triggers, slower). `TRUNCATE` empties the whole table fast (no `WHERE`, resets storage; in Postgres it is transactional and can be rolled back). `DROP` removes the table itself.

**Q3. `CHAR` vs `VARCHAR` vs `TEXT`?**
`CHAR(n)` is fixed length and pads with spaces. `VARCHAR(n)` is variable length with a limit. In Postgres `TEXT` is variable with no limit and performs the same as `VARCHAR` — the limit is just a check.

**Q4. What is NULL, and how do you compare with it?**
NULL means "unknown / missing", not zero or empty. Any comparison with NULL gives unknown, so use `IS NULL` / `IS NOT NULL` (or `IS DISTINCT FROM`). `COALESCE(x, default)` replaces NULLs. Aggregates like `SUM`/`AVG` skip NULLs; `COUNT(*)` counts rows, `COUNT(col)` counts non-NULL values.

**Q5. In what order is a SELECT evaluated?**
`FROM/JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` (window functions here) → `DISTINCT` → `ORDER BY` → `LIMIT/OFFSET`. That is why you can't use a `SELECT` alias in `WHERE`, but you can in `ORDER BY`.

### Keys and constraints

**Q6. Primary key vs unique key?**
Both forbid duplicates. A **primary key** is one per table and can't be NULL; it identifies the row. A **unique** constraint can appear many times per table and allows NULLs (in Postgres many NULLs, unless `NULLS NOT DISTINCT`).

**Q7. What is a foreign key and what do `ON DELETE` options do?**
A column that must match a key in another table (referential integrity). `ON DELETE CASCADE` deletes child rows too, `SET NULL` clears the link, `RESTRICT`/`NO ACTION` blocks the delete.

**Q8. Name the main constraints.**
`NOT NULL`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY`, `CHECK`, `DEFAULT` (and in Postgres `EXCLUDE`).

**Q9. Candidate, super, composite and surrogate key?**
**Super key**: any column set that identifies a row. **Candidate key**: a minimal super key. **Composite key**: a key made of 2+ columns (e.g. `(emp_id, project_id)`). **Surrogate key**: an artificial id (`GENERATED ... AS IDENTITY`) with no business meaning.

### Filtering, joins and set operations

**Q10. `WHERE` vs `HAVING`?**
`WHERE` filters rows before grouping and can't use aggregates. `HAVING` filters groups after `GROUP BY` and can.

**Q11. Explain the join types.**
`INNER` = only matching rows. `LEFT` = all left rows + matches (NULL if none). `RIGHT` = mirror. `FULL` = all rows from both. `CROSS` = every combination. **Self join** = a table joined with itself (employee → manager).

**Q12. What is an anti-join and how do you write it?**
Rows in A with **no** match in B. Write `NOT EXISTS (...)` or `LEFT JOIN ... WHERE b.key IS NULL` (Ex 16, Ex 24).

**Q13. `IN` vs `EXISTS`; why is `NOT IN` risky?**
`IN` compares to a list of values; `EXISTS` only checks whether the subquery returns any row and stops at the first match. `NOT IN` returns **nothing** if the subquery contains a NULL — prefer `NOT EXISTS`.

**Q14. `UNION` vs `UNION ALL`; `INTERSECT`; `EXCEPT`?**
`UNION` merges and removes duplicates (extra sort/hash). `UNION ALL` keeps duplicates and is faster. `INTERSECT` = rows in both. `EXCEPT` (`MINUS` in Oracle) = rows in the first but not the second. Column count and types must match.

**Q15. How does `LIKE` pattern matching work?**
`%` = any number of characters, `_` = exactly one. `ILIKE` is case-insensitive in Postgres. For full regex use `~` / `~*`. A leading `%` can't use a normal B-tree index.

### Aggregates and functions

**Q16. Scalar vs aggregate functions?**
**Scalar** works on one value per row (`UPPER`, `ROUND`, `COALESCE`, `NOW`). **Aggregate** turns many rows into one value (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `string_agg`).

**Q17. How does `CASE` work?**
`CASE WHEN cond THEN x WHEN ... ELSE y END` returns the first matching branch. Used for labels, conditional sums (`SUM(CASE WHEN ... THEN 1 ELSE 0 END)`) and pivots.

**Q18. Useful date functions in Postgres?**
`now()`, `current_date`, `date_trunc('month', d)`, `EXTRACT(YEAR FROM d)`, `age(a, b)`, `d + INTERVAL '7 days'`, `d2 - d1` (days between dates), `to_char(d, 'YYYY-MM')`.

### Subqueries, CTEs and windows

**Q19. Correlated vs non-correlated subquery?**
A **non-correlated** subquery runs once on its own. A **correlated** one uses columns of the outer row, so it is (logically) re-run per row — e.g. "salary above *my* department's average" (Ex 23).

**Q20. What is a CTE and when is a recursive CTE used?**
A named temporary result defined with `WITH` for one statement — improves readability and can be referenced many times. `WITH RECURSIVE` (anchor `UNION ALL` recursive part) walks hierarchies like org charts or category trees (Ex 34, 35).

**Q21. What is a window function? How is it different from GROUP BY?**
It computes over a set of related rows (`OVER (PARTITION BY ... ORDER BY ...)`) but **keeps every row**. `GROUP BY` collapses rows into one per group.

**Q22. `ROW_NUMBER` vs `RANK` vs `DENSE_RANK`?**
For values 100, 90, 90, 80: `ROW_NUMBER` 1,2,3,4; `RANK` 1,2,2,4 (gap); `DENSE_RANK` 1,2,2,3 (no gap). Nth-highest *distinct* value → `DENSE_RANK`.

**Q23. What are `LAG` and `LEAD` used for?**
Reading the previous / next row's value without a self join — day-over-day change, time between orders, detecting gaps (Ex 31, Ex 38).

**Q24. How do you compute a running total?**
`SUM(amount) OVER (ORDER BY date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)`. Add `PARTITION BY` for a per-group running total (Ex 30).

**Q25. How do you find and remove duplicate rows?**
Find: `GROUP BY all_columns HAVING COUNT(*) > 1`. Remove: number the copies with `ROW_NUMBER() OVER (PARTITION BY all_columns ORDER BY id)` and delete where `rn > 1` (Ex 36, 37). Then add a `UNIQUE` constraint so it can't happen again.

**Q26. How do you pivot in Postgres?**
No `PIVOT` keyword: use conditional aggregation `SUM(x) FILTER (WHERE ...)` / `SUM(CASE ...)`, or `crosstab()` from the `tablefunc` extension (Ex 40).

### Database objects

**Q27. View vs materialized view?**
A **view** is a saved query, run fresh each time (no stored data). A **materialized view** stores the result on disk — fast to read but stale until `REFRESH MATERIALIZED VIEW` (add `CONCURRENTLY` to avoid blocking readers; needs a unique index).

**Q28. Stored procedure vs function?**
In Postgres a **function** returns a value/rows and is used inside queries (`SELECT f()`); a **procedure** is run with `CALL` and may `COMMIT`/`ROLLBACK` inside. Both keep logic close to the data and reduce round trips.

**Q29. What is a trigger? BEFORE vs AFTER?**
Code run automatically on `INSERT/UPDATE/DELETE`. **BEFORE** triggers can validate or change the row (`NEW`); **AFTER** triggers are for audit logs and updating other tables.

**Q30. What is a cursor and why avoid it?**
A pointer that processes a result **row by row** (`DECLARE`, `OPEN`, `FETCH`, `CLOSE`). It is slow and holds resources; a single set-based statement is almost always faster.

**Q31. Temporary table vs CTE?**
A **temp table** (`CREATE TEMP TABLE`) lives for the session, can be indexed and reused across many statements. A **CTE** lives for one statement only.

**Q32. What is a sequence / identity column?**
A sequence is a counter object that hands out unique numbers (`nextval`). `GENERATED ALWAYS AS IDENTITY` is the standard way to auto-number a column (`SERIAL` is the older Postgres shortcut, `AUTO_INCREMENT` in MySQL, `IDENTITY(1,1)` in SQL Server). Sequences can have gaps (rollbacks don't return numbers).

**Q33. What is dynamic SQL, and how do you prevent SQL injection?**
Dynamic SQL is a query built as a string at run time (`EXECUTE` in PL/pgSQL). Injection happens when user input is glued into that string. Prevent it with **parameters / prepared statements** (`$1`, `USING`), `format('%I', name)` / `quote_ident` for identifiers, least-privilege DB users, and input validation.

### Design and performance

**Q34. What is normalization? Why denormalize?**
Splitting data into related tables to remove redundancy and update anomalies (1NF atomic values, 2NF no partial dependency, 3NF no transitive dependency, BCNF every determinant is a key). **Denormalization** adds controlled redundancy (summary columns, copied fields) to make heavy reads faster, at the cost of harder writes.

**Q35. How does an index help and what does it cost?**
An index (usually a B-tree) lets the DB jump to matching rows instead of scanning the table — faster `WHERE`, `JOIN`, `ORDER BY`. Costs: disk space and slower `INSERT/UPDATE/DELETE` because every index must be updated. Index selective columns used in filters/joins; avoid indexing everything.

**Q36. Clustered vs non-clustered index?**
A **clustered** index stores the table rows in index order (one per table; SQL Server/MySQL InnoDB primary key). A **non-clustered** index is a separate structure pointing to rows (many allowed). Postgres tables are heaps; all indexes are non-clustered (`CLUSTER` reorders once).

**Q37. How do you find and fix a slow query?**
1) Find it (`pg_stat_statements`, slow-query log). 2) Run `EXPLAIN (ANALYZE, BUFFERS)`. 3) Look for sequential scans on big tables, bad row estimates, huge sorts. 4) Fix: add/adjust an index, rewrite (filter early, avoid functions on indexed columns, `EXISTS` instead of `IN` with big lists), select fewer columns, `ANALYZE` to refresh statistics.

**Q38. Partitioning vs sharding?**
**Partitioning** splits one big table into pieces (by range, list or hash) **inside one database** — faster pruning and easier archiving. **Sharding** spreads data across **several database servers** — scales writes but makes joins and transactions across shards hard.

### Transactions and concurrency

**Q39. Explain ACID and the isolation levels.**
**A**tomicity (all or nothing), **C**onsistency (constraints always hold), **I**solation (concurrent transactions don't interfere), **D**urability (committed = survives crashes). Isolation levels: **Read Uncommitted** (dirty reads possible; Postgres treats it as Read Committed), **Read Committed** (Postgres default; no dirty reads), **Repeatable Read** (same row reads stay the same; in Postgres also no phantoms), **Serializable** (as if transactions ran one by one).

**Q40. What is a deadlock and how do you avoid it? Also: OLTP vs OLAP, SQL vs NoSQL?**
A **deadlock** is two transactions each waiting for a lock the other holds; the DB detects it and aborts one. Avoid by locking rows in the **same order**, keeping transactions short, and indexing so fewer rows get locked. **OLTP** = many small, fast read/write transactions (orders, payments); **OLAP** = big read-only analytical queries over history (reports). **SQL** databases have fixed schemas, joins and strong ACID; **NoSQL** (document, key-value, column, graph) trades some of that for flexible schemas and easy horizontal scaling.

## ===== Cheat Sheet (PostgreSQL) =====

### Create and change structure

```sql
-- no-run
CREATE TABLE t (
    id         int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name       text NOT NULL,
    email      text UNIQUE,
    dept_id    int REFERENCES departments(dept_id) ON DELETE SET NULL,
    salary     numeric(10,2) CHECK (salary >= 0),
    created_at timestamptz DEFAULT now()
);
ALTER TABLE t ADD COLUMN phone text;
ALTER TABLE t ALTER COLUMN phone TYPE varchar(20);
ALTER TABLE t RENAME COLUMN phone TO mobile;
ALTER TABLE t DROP COLUMN mobile;
ALTER TABLE t RENAME TO staff;
CREATE INDEX idx_staff_dept ON staff (dept_id);
CREATE VIEW v AS SELECT ...;
CREATE MATERIALIZED VIEW mv AS SELECT ...;   REFRESH MATERIALIZED VIEW mv;
TRUNCATE staff;   DROP TABLE IF EXISTS staff CASCADE;
```

### Read data

```sql
-- no-run
SELECT DISTINCT col, expr AS alias
FROM a
JOIN b ON b.a_id = a.id            -- LEFT / RIGHT / FULL / CROSS JOIN
WHERE cond                          -- =, <>, >, BETWEEN, IN (...), LIKE/ILIKE, IS NULL, EXISTS (...)
GROUP BY col
HAVING agg_cond
ORDER BY col DESC NULLS LAST
LIMIT 10 OFFSET 20;                 -- or FETCH FIRST 10 ROWS ONLY / WITH TIES

SELECT ... UNION [ALL] SELECT ...;  -- INTERSECT, EXCEPT
WITH c AS (SELECT ...) SELECT ... FROM c;
WITH RECURSIVE r AS (anchor UNION ALL step) SELECT ... FROM r;
SELECT DISTINCT ON (grp) * FROM t ORDER BY grp, score DESC;   -- first row per group
```

### Change data

```sql
-- no-run
INSERT INTO t (a, b) VALUES (1, 'x'), (2, 'y') RETURNING id;
INSERT INTO t (a, b) SELECT ... FROM other;
INSERT INTO t (id, b) VALUES (1, 'x')
    ON CONFLICT (id) DO UPDATE SET b = EXCLUDED.b;        -- upsert
UPDATE t SET b = 'z' WHERE a = 1;
UPDATE t SET total = s.sum FROM (SELECT ...) s WHERE s.id = t.id;   -- update from another table
DELETE FROM t WHERE a = 1 RETURNING *;
DELETE FROM t USING other o WHERE o.id = t.other_id;               -- delete with join
```

### Functions you use daily

| Kind | Functions |
|---|---|
| Aggregate | `COUNT(*)`, `COUNT(DISTINCT x)`, `SUM`, `AVG`, `MIN`, `MAX`, `string_agg(x, ',')`, `array_agg`, `bool_or` |
| Filtered aggregate | `SUM(x) FILTER (WHERE cond)` |
| Window | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE(n)`, `LAG/LEAD(x, n)`, `FIRST_VALUE`, `SUM(x) OVER (...)` |
| String | `UPPER`, `LOWER`, `LENGTH`, `TRIM`, `SUBSTRING(s FROM 1 FOR 3)`, `REPLACE`, `CONCAT`, `\|\|`, `SPLIT_PART`, `LEFT/RIGHT` |
| Number | `ROUND(x, 2)`, `CEIL`, `FLOOR`, `ABS`, `MOD` / `%`, `x::numeric` |
| Date | `now()`, `current_date`, `date_trunc('month', d)`, `EXTRACT(YEAR FROM d)`, `age()`, `d + INTERVAL '1 day'`, `to_char(d, 'YYYY-MM-DD')` |
| NULL / logic | `COALESCE(a, b)`, `NULLIF(a, b)`, `CASE WHEN ... THEN ... ELSE ... END`, `GREATEST`, `LEAST` |

### Transactions, users, tuning

```sql
-- no-run
BEGIN;  SAVEPOINT s1;  ROLLBACK TO s1;  COMMIT;  ROLLBACK;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
CREATE ROLE app_user LOGIN PASSWORD '...';
GRANT SELECT, INSERT ON staff TO app_user;   REVOKE INSERT ON staff FROM app_user;
EXPLAIN ANALYZE SELECT ...;    ANALYZE staff;    VACUUM staff;
```

### psql shortcuts

| Command | Meaning |
|---|---|
| `\l` | list databases |
| `\c dbname` | connect to a database |
| `\dt` / `\d table` | list tables / describe a table |
| `\di`, `\dv`, `\df` | list indexes, views, functions |
| `\x` | expanded (vertical) output on/off |
| `\timing` | show query time |
| `\i file.sql` | run a file |
| `\q` | quit |

### Same thing in PostgreSQL / MySQL / SQL Server

| Task | PostgreSQL | MySQL | SQL Server |
|---|---|---|---|
| Auto-number column | `GENERATED ALWAYS AS IDENTITY` / `SERIAL` | `AUTO_INCREMENT` | `IDENTITY(1,1)` |
| First N rows | `LIMIT n` / `FETCH FIRST n ROWS ONLY` | `LIMIT n` | `TOP (n)` / `OFFSET ... FETCH` |
| Skip rows | `OFFSET m` | `LIMIT m, n` or `OFFSET` | `OFFSET m ROWS FETCH NEXT n ROWS ONLY` |
| Current date-time | `now()` | `NOW()` | `GETDATE()` / `SYSDATETIME()` |
| Concatenate | `a \|\| b`, `concat()` | `CONCAT(a, b)` | `a + b`, `CONCAT()` |
| NULL replace | `COALESCE` | `IFNULL`, `COALESCE` | `ISNULL`, `COALESCE` |
| String length | `length()` | `CHAR_LENGTH()` (`LENGTH` = bytes) | `LEN()` |
| Case-insensitive LIKE | `ILIKE` | `LIKE` (default collation is case-insensitive) | `LIKE` (depends on collation) |
| Upsert | `ON CONFLICT ... DO UPDATE` | `ON DUPLICATE KEY UPDATE` | `MERGE` |
| Rename table | `ALTER TABLE a RENAME TO b` | `RENAME TABLE a TO b` | `EXEC sp_rename 'a', 'b'` |
| Pick a database | `\c db` (new connection) | `USE db` | `USE db` |
| Show tables | `\dt` | `SHOW TABLES` | `SELECT * FROM sys.tables` |
| Show indexes | `\di` / `pg_indexes` | `SHOW INDEXES FROM t` | `sp_helpindex 't'` |
| Boolean type | `boolean` | `TINYINT(1)` / `BOOLEAN` alias | `BIT` |
| Pivot | `FILTER` / `crosstab()` | `CASE` + `SUM` | `PIVOT` |
| Full outer join | `FULL JOIN` | not supported (use `UNION` of LEFT and RIGHT) | `FULL JOIN` |
| Run procedure | `CALL p()` | `CALL p()` | `EXEC p` |
| String aggregate | `string_agg(x, ',')` | `GROUP_CONCAT(x)` | `STRING_AGG(x, ',')` |

## ===== Projects to Build =====

1. **Library management DB** — books, members, loans, fines; trigger that adds a fine when a book is returned late.
2. **E-commerce analytics** — customers, orders, products; monthly revenue pivot, repeat-customer rate, top products per category with window functions.
3. **College results system** — students, courses, marks; procedure that publishes results and a view for toppers per course.
4. **Expense tracker with budgets** — users, categories, expenses; running monthly totals and alerts when a category passes its budget.
5. **Org chart and leave system** — employees with managers, leave requests; recursive CTE for approval chains and leave balance per person.
6. **Event ticket booking** — events, seats, bookings; transaction + row locking (`SELECT ... FOR UPDATE`) so two users can't book the same seat.

### One line to remember
Practice on one small schema until joins, `GROUP BY`, window functions and CTEs feel natural — most interview queries are combinations of exactly those four.

## Practice questions

**Q1.** Why does `SELECT name FROM customers WHERE customer_id NOT IN (SELECT customer_id FROM orders)` return no rows if one order has `customer_id` NULL?

<details><summary>Answer</summary>

`x NOT IN (1, 2, NULL)` means `x <> 1 AND x <> 2 AND x <> NULL`. The last part is **unknown**, so the whole condition is never TRUE. Use `NOT EXISTS` instead.
</details>

**Q2.** Write a query for the highest order of each customer, showing the order id too.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, order_date date, amount int, status text);
INSERT INTO orders VALUES
  (1,1,'2026-01-05',1200,'delivered'), (2,1,'2026-01-20',800,'delivered'),
  (3,2,'2026-01-22',450,'cancelled'),  (5,2,'2026-02-03',1500,'shipped'),
  (6,3,'2026-02-14',2500,'delivered'), (7,1,'2026-02-28',600,'shipped'),
  (8,3,'2026-03-02',900,'pending'),    (9,3,'2026-03-02',900,'pending'),
  (11,2,'2026-03-15',700,'delivered');

SELECT DISTINCT ON (customer_id) customer_id, order_id, amount
FROM orders
ORDER BY customer_id, amount DESC, order_id;
--  customer_id | order_id | amount
-- -------------+----------+--------
--            1 |        1 |   1200
--            2 |        5 |   1500
--            3 |        6 |   2500
```
</details>

**Q3.** `COUNT(*)`, `COUNT(dept_id)` and `COUNT(DISTINCT dept_id)` on the employees table give what?

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int, manager_id int, salary int, hire_date date);
INSERT INTO employees VALUES
  (1,'Meera',1,NULL,150000,'2018-03-01'), (2,'Asha',1,1,90000,'2019-07-15'),
  (3,'Ravi',1,2,75000,'2020-01-10'),     (4,'Karan',1,2,75000,'2021-06-01'),
  (5,'Neha',2,1,60000,'2019-11-20'),     (6,'Imran',2,5,52000,'2022-02-14'),
  (7,'Priya',3,1,68000,'2020-09-09'),    (8,'Dev',3,7,70000,'2023-04-03'),
  (9,'Sara',NULL,1,40000,'2024-01-08');

SELECT COUNT(*) AS all_rows, COUNT(dept_id) AS with_dept, COUNT(DISTINCT dept_id) AS distinct_depts
FROM employees;
--  all_rows | with_dept | distinct_depts
-- ----------+-----------+----------------
--         9 |         8 |              3
```

9 rows; Sara's NULL is skipped by `COUNT(dept_id)`; only 3 different departments are used.
</details>
