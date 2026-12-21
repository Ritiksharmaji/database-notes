# SQL RIGHT JOIN
> Part of **SQL Joins** (GeeksforGeeks SQL tutorial, section 9). Notes are in my own words.

`RIGHT JOIN` (= `RIGHT OUTER JOIN`) returns **every row of the right table** and the matching rows of the left table; missing left values are NULL.
- The table written **after** `RIGHT JOIN` is the one that is always fully kept.

```sql
DROP TABLE IF EXISTS employees, departments CASCADE;
CREATE TABLE departments (dept_id int PRIMARY KEY, dept_name text, city text);
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int REFERENCES departments);
INSERT INTO departments VALUES (10,'Sales','Pune'), (20,'IT','London'), (30,'HR','Delhi'), (40,'Legal','London');
INSERT INTO employees VALUES (101,'Asha',10), (102,'Ravi',20), (103,'Neha',20), (104,'Karan',NULL), (105,'Meera',10);

SELECT e.emp_id, e.name, d.dept_name, d.city
FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.dept_id
ORDER BY d.dept_id, e.emp_id;
--  emp_id | name  | dept_name |  city
-- --------+-------+-----------+--------
--     101 | Asha  | Sales     | Pune
--     105 | Meera | Sales     | Pune
--     102 | Ravi  | IT        | London
--     103 | Neha  | IT        | London
--         |       | HR        | Delhi
--         |       | Legal     | London
```
HR and Legal have no employees, so their employee columns are NULL. Karan (no department) is not shown.

## Applications
1. **Merging data** from related tables.
2. **Completeness** — make sure every record of the right table is in the report.
3. **Finding missing values** — right-side rows with no partner on the left.
4. **Analysing relationships** — spotting gaps (e.g. empty departments).

Tip (my addition): most teams rewrite RIGHT JOIN as LEFT JOIN by swapping the table order — it reads more naturally.

---
← [SQL LEFT JOIN](03-sql-left-join.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL FULL JOIN](05-sql-full-join.md) →
