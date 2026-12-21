# Practice Schema
> Part of **SQL Exercises, Interview Questions and Cheat Sheet** (GeeksforGeeks SQL tutorial, section 15). Notes are in my own words.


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

---
[Section overview](README.md) · [Quick view](notes.md) | [Exercises](02-exercises.md) →
