# Mini project: Employee Data Analysis
> Part of **SQL Queries** (GeeksforGeeks SQL tutorial, section 5). Notes are in my own words.

My own small HR database: departments and employees. It uses every statement from this section (multi-row INSERT, SELECT, UPDATE, DELETE, duplicate removal, dynamic SQL). Everything is one block so the data is shared.

```
department (1) ----< employee
dept_id PK            emp_id PK
dept_name UNIQUE      dept_id FK
                      full_name, salary, join_date, email
```

```sql
DROP TABLE IF EXISTS employee, department CASCADE;
CREATE TABLE department (
    dept_id   INT PRIMARY KEY,
    dept_name VARCHAR(30) UNIQUE NOT NULL
);
CREATE TABLE employee (
    emp_id    INT PRIMARY KEY,
    full_name VARCHAR(40) NOT NULL,
    email     VARCHAR(60),
    dept_id   INT REFERENCES department (dept_id),
    salary    NUMERIC(10,2) CHECK (salary > 0),
    join_date DATE
);

-- Q1. Insert departments and many employees in single statements
INSERT INTO department VALUES (10, 'Engineering'), (20, 'Sales'), (30, 'HR'), (40, 'Finance');
INSERT INTO employee VALUES
    (1, 'Asha Rao',     'asha@co.in',   10, 95000, '2021-03-01'),
    (2, 'Ravi Kumar',   'ravi@co.in',   10, 72000, '2023-07-15'),
    (3, 'Neha Gupta',   'neha@co.in',   20, 58000, '2022-01-10'),
    (4, 'Karan Mehta',  'karan@co.in',  20, 61000, '2020-11-20'),
    (5, 'Meera Iyer',   'meera@co.in',  30, 45000, '2024-02-05'),
    (6, 'Vikram Singh', 'vikram@co.in', 10, 88000, '2019-06-30'),
    (7, 'Pooja Shah',   'pooja@co.in',  20, 52000, '2025-04-01'),
    (8, 'Neha Gupta',   'neha@co.in',   20, 58000, '2022-01-10');   -- duplicate person (import mistake)

-- Q2. All employees in Engineering, selected columns only
SELECT emp_id, full_name, salary
FROM employee WHERE dept_id = 10 ORDER BY emp_id;
--  emp_id |  full_name   |  salary
-- --------+--------------+----------
--       1 | Asha Rao     | 95000.00
--       2 | Ravi Kumar   | 72000.00
--       6 | Vikram Singh | 88000.00

-- Q3. Employees earning more than 60000, highest first
SELECT full_name, salary FROM employee
WHERE salary > 60000 ORDER BY salary DESC;
--   full_name   |  salary
-- --------------+----------
--  Asha Rao     | 95000.00
--  Vikram Singh | 88000.00
--  Ravi Kumar   | 72000.00
--  Karan Mehta  | 61000.00

-- Q4. Find, then delete duplicate employees (same name + email), keep the lowest id
SELECT full_name, email, COUNT(*) FROM employee
GROUP BY full_name, email HAVING COUNT(*) > 1;
--  full_name  |   email    | count
-- ------------+------------+-------
--  Neha Gupta | neha@co.in |     2

DELETE FROM employee
WHERE emp_id NOT IN (SELECT MIN(emp_id) FROM employee GROUP BY full_name, email);
SELECT count(*) FROM employee;
-- result: 7

-- Q5. Give everyone in Sales a 10% raise
UPDATE employee SET salary = salary * 1.10 WHERE dept_id = 20;
SELECT full_name, salary FROM employee WHERE dept_id = 20 ORDER BY emp_id;
--   full_name  |  salary
-- -------------+----------
--  Neha Gupta  | 63800.00
--  Karan Mehta | 67100.00
--  Pooja Shah  | 57200.00

-- Q6. Remove an employee who left
DELETE FROM employee WHERE emp_id = 5;

-- Q7. Head count, total and average salary per department (empty departments too)
SELECT d.dept_name,
       COUNT(e.emp_id)              AS head_count,
       COALESCE(SUM(e.salary), 0)   AS total_salary,
       ROUND(AVG(e.salary), 2)      AS avg_salary
FROM department d LEFT JOIN employee e ON e.dept_id = d.dept_id
GROUP BY d.dept_name
ORDER BY total_salary DESC, d.dept_name;
--   dept_name  | head_count | total_salary | avg_salary
-- -------------+------------+--------------+------------
--  Engineering |          3 |    255000.00 |   85000.00
--  Sales       |          3 |    188100.00 |   62700.00
--  Finance     |          0 |            0 |
--  HR          |          0 |            0 |

-- Q8. Highest-paid person in each department
SELECT DISTINCT ON (d.dept_name) d.dept_name, e.full_name, e.salary
FROM employee e JOIN department d USING (dept_id)
ORDER BY d.dept_name, e.salary DESC;
--   dept_name  |  full_name  |  salary
-- -------------+-------------+----------
--  Engineering | Asha Rao    | 95000.00
--  Sales       | Karan Mehta | 67100.00

-- Q9. Employees who joined before 2022, with years of service at the end of 2026
SELECT full_name, join_date,
       EXTRACT(YEAR FROM age(DATE '2026-12-31', join_date))::INT AS years
FROM employee WHERE join_date < DATE '2022-01-01'
ORDER BY join_date;
--   full_name   | join_date  | years
-- --------------+------------+-------
--  Vikram Singh | 2019-06-30 |     7
--  Karan Mehta  | 2020-11-20 |     6
--  Asha Rao     | 2021-03-01 |     5

-- Q10. Dynamic SQL: a report on any column the user picks
DO $$
DECLARE
    pick_col TEXT := 'dept_id';
    min_sal  NUMERIC := 60000;
    r        RECORD;
BEGIN
    FOR r IN EXECUTE format(
        'SELECT %I AS grp, COUNT(*) AS n FROM employee WHERE salary >= $1 GROUP BY %I ORDER BY 1',
        pick_col, pick_col) USING min_sal
    LOOP
        RAISE NOTICE '% = %: % employees', pick_col, r.grp, r.n;
    END LOOP;
END $$;
-- NOTICE:  dept_id = 10: 3 employees
-- NOTICE:  dept_id = 20: 2 employees
```

---
← [Dynamic SQL](07-dynamic-sql.md) | [Section overview](README.md) · [Quick view](notes.md)
