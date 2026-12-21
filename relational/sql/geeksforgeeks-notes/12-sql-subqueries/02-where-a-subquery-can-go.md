# Where a Subquery Can Go
> Part of **SQL Subqueries** (GeeksforGeeks SQL tutorial, section 12). Notes are in my own words.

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

---
← [What is a Subquery](01-what-is-a-subquery.md) | [Section overview](README.md) · [Quick view](notes.md) | [Types of Subqueries](03-types-of-subqueries.md) →
