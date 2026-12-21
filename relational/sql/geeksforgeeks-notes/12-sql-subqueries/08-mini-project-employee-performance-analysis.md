# Mini project: Employee Performance Analysis
> Part of **SQL Subqueries** (GeeksforGeeks SQL tutorial, section 12). Notes are in my own words.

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

---
← [Subquery or JOIN? (my addition)](07-subquery-or-join.md) | [Section overview](README.md) · [Quick view](notes.md)
