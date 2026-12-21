# Exercises
> Part of **SQL Exercises, Interview Questions and Cheat Sheet** (GeeksforGeeks SQL tutorial, section 15). Notes are in my own words.


## Level 1 — Filtering and sorting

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

## Level 2 — Aggregates and grouping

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

## Level 3 — Joins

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

## Level 4 — Subqueries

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

## Level 5 — Window functions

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

## Level 6 — CTEs and recursion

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

## Level 7 — Cleaning, gaps and reshaping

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

---
← [Practice Schema](01-practice-schema.md) | [Section overview](README.md) · [Quick view](notes.md) | [Interview Questions](03-interview-questions.md) →
