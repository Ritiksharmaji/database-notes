# SQL Exercises, Interview Questions and Cheat Sheet — quick view
> Source topics: GeeksforGeeks SQL tutorial, section 15. Notes are in my own words.

A one-page summary of this section for revision. The full exercises, answers and cheat sheet, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Practice schema](01-practice-schema.md) | One small company + shop database (departments, employees, projects, assignments, customers, orders) with tricky data on purpose. |
| 02 | [Exercises](02-exercises.md) | 40 graded exercises in 7 levels, each answer self-contained with its output. |
| 03 | [Interview questions](03-interview-questions.md) | 40 short spoken answers, from command groups to isolation levels. |
| 04 | [Cheat sheet (PostgreSQL)](04-cheat-sheet.md) | Structure, read, change, daily functions, transactions, psql shortcuts, and Postgres/MySQL/SQL Server forms. |
| 05 | [Projects to build](05-projects-to-build.md) | Six project ideas (library, e-commerce, results, expenses, org chart, ticket booking). |

## What the section contains

- **The traps hidden in the schema:** an employee with no department (Sara), a department with no employees (Research), a salary tie (Ravi and Karan), an employee who earns more than his manager (Dev), a customer who never ordered (Omar), duplicate orders (8 and 9), and missing order ids (4 and 10).
- **Every answer block re-creates only the tables it needs**, so any single answer runs in an empty database.

## Topic map of the exercises

| Level | Exercises | Skills practised |
|---|---|---|
| 1 — Filtering and sorting | Ex 1–8 | `WHERE`, `IS NULL`, `ORDER BY`, `LIMIT`/`OFFSET`, `ILIKE`, `DISTINCT`, `BETWEEN` |
| 2 — Aggregates and grouping | Ex 9–13 | `GROUP BY`, `HAVING`, `COUNT`/`SUM`/`AVG`, grouping by month/year |
| 3 — Joins | Ex 14–21 | inner/left joins, anti-join, self join (manager), `COALESCE` to show 0, `string_agg` |
| 4 — Subqueries | Ex 22–25 | scalar, correlated (own-department average), `NOT EXISTS`, `> ALL` |
| 5 — Window functions | Ex 26–32 | `DENSE_RANK`, top per group, Nth-highest salary, running total, `LAG`, share of a total |
| 6 — CTEs and recursion | Ex 33–35 | chained CTEs, `WITH RECURSIVE` up and down an org chart |
| 7 — Cleaning, gaps, reshaping | Ex 36–40 | find/delete duplicates, missing ids, gaps and islands, pivot with `FILTER` |

| Interview group | Questions |
|---|---|
| Basics and commands | Q1–Q5 |
| Keys and constraints | Q6–Q9 |
| Filtering, joins, set operations | Q10–Q15 |
| Aggregates and functions | Q16–Q18 |
| Subqueries, CTEs, windows | Q19–Q26 |
| Database objects | Q27–Q33 |
| Design and performance | Q34–Q38 |
| Transactions and concurrency | Q39–Q40 |

## The 10 points to revise first

1. **Logical order of a SELECT:** `FROM/JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → `LIMIT`. That is why a `SELECT` alias works in `ORDER BY` but not in `WHERE`.
2. **NULL is unknown:** compare with `IS NULL`; `COUNT(*)` counts rows, `COUNT(col)` skips NULLs; `COALESCE` gives a default.
3. **`NOT IN` with a NULL returns nothing** — use `NOT EXISTS` (or `LEFT JOIN ... WHERE b.key IS NULL`) for anti-joins.
4. **`WHERE` filters rows before grouping; `HAVING` filters groups** and can use aggregates.
5. **Join types:** INNER = matches, LEFT = all left, FULL = both, CROSS = every pair, self join = employee ↔ manager.
6. **`ROW_NUMBER` / `RANK` / `DENSE_RANK`** on 100, 90, 90, 80 → 1,2,3,4 / 1,2,2,4 / 1,2,2,3. Nth-highest *distinct* value uses `DENSE_RANK`.
7. **Window functions keep every row**; `GROUP BY` collapses them. Running total = `SUM(x) OVER (ORDER BY d)`; previous row = `LAG`.
8. **Duplicates:** find with `GROUP BY ... HAVING COUNT(*) > 1`; delete with `ROW_NUMBER() OVER (PARTITION BY ...)` where `rn > 1`; then add `UNIQUE`.
9. **`DELETE` vs `TRUNCATE` vs `DROP`:** chosen rows / empty the table fast (rollback-able in Postgres) / remove the table.
10. **ACID and isolation:** Read Committed is the Postgres default; Serializable acts as if transactions ran one by one; avoid deadlocks by locking in the same order and keeping transactions short.

## Mini cheat sheet

```sql
-- no-run  (templates)
SELECT DISTINCT ON (customer_id) customer_id, order_id, amount
FROM orders ORDER BY customer_id, amount DESC;              -- top row per group (Postgres)

SELECT * FROM (
  SELECT e.*, DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk
  FROM employees e) t
WHERE rnk = 1;                                               -- top earner(s) per department

DELETE FROM orders WHERE order_id IN (
  SELECT order_id FROM (
    SELECT order_id, ROW_NUMBER() OVER (PARTITION BY customer_id, order_date, amount
                                        ORDER BY order_id) AS rn
    FROM orders) d
  WHERE rn > 1);                                             -- keep the lowest id

SELECT g FROM generate_series((SELECT MIN(order_id) FROM orders),
                              (SELECT MAX(order_id) FROM orders)) g
EXCEPT SELECT order_id FROM orders;                          -- missing ids
```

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
