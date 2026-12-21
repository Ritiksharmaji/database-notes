# SQL LEFT JOIN
> Part of **SQL Joins** (GeeksforGeeks SQL tutorial, section 9). Notes are in my own words.

`LEFT JOIN` (= `LEFT OUTER JOIN`) returns **every row of the left table**, plus the matching rows of the right table. If there is no match, the right-side columns are NULL.

Syntax parts:
| Part | Job |
|---|---|
| `SELECT` | the columns you want |
| `FROM table_a` | the **left** table — all its rows are kept |
| `LEFT JOIN table_b` | the **right** table |
| `ON a.col = b.col` | how rows match |

## Example 1: basic LEFT JOIN (same data as above)
See "LEFT OUTER JOIN — all employees" above: Karan has no department, so he appears with NULLs.

## Example 2: LEFT JOIN with WHERE
"Employees who work in London":
```sql
DROP TABLE IF EXISTS employees, departments CASCADE;
CREATE TABLE departments (dept_id int PRIMARY KEY, dept_name text, city text);
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int REFERENCES departments);
INSERT INTO departments VALUES (10,'Sales','Pune'), (20,'IT','London'), (30,'HR','Delhi'), (40,'Legal','London');
INSERT INTO employees VALUES (101,'Asha',10), (102,'Ravi',20), (103,'Neha',20), (104,'Karan',NULL), (105,'Meera',10);

SELECT e.emp_id, e.name, d.dept_name, d.city
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.dept_id
WHERE d.city = 'London'
ORDER BY e.emp_id;
--  emp_id | name | dept_name |  city
-- --------+------+-----------+--------
--     102 | Ravi | IT        | London
--     103 | Neha | IT        | London
```
- Karan (NULL city) is removed by the WHERE — exactly the ON-vs-WHERE effect described earlier.
- Legal is in London but has no employees. It never appears, because the **left** table is `employees`.

## Example 3: table aliases
`employees e` and `departments d` — the letters are **aliases**. They make the query shorter and are **required** when the same table appears twice (self join). The result is the same as without aliases.

**In short:** LEFT JOIN = "all of the left, whatever matches from the right".

---
← [SQL Outer Join](02-sql-outer-join.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL RIGHT JOIN](04-sql-right-join.md) →
