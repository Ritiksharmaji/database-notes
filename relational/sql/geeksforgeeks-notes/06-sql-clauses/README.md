# SQL Clauses

GeeksforGeeks SQL tutorial — section 06. Notes are in my own words.

A **clause** is one part of a SQL statement that starts with a keyword: `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT` and so on. Each clause does one job. Most examples below use this small `employees` table:

```
employees
+----+-------+-------+--------+-----+--------+
| id | name  | dept  | city   | age | salary |
+----+-------+-------+--------+-----+--------+
|  1 | Asha  | IT    | Pune   |  24 |  52000 |
|  2 | Ravi  | HR    | Delhi  |  29 |  41000 |
|  3 | Neha  | IT    | Mumbai |  31 |  68000 |
|  4 | Karan | Sales | Pune   |  22 |  35000 |
|  5 | Meera | HR    | Pune   |  27 |  45000 |
|  6 | Arjun | Sales | Delhi  |  35 |  60000 |
+----+-------+-------+--------+-----+--------+
```

All runnable examples are written for **PostgreSQL 17**. Every block creates its own table, so you can paste any block alone into `psql`.

## Topics

- [x] Logical order of execution (my addition) → [`01-logical-order-of-execution.md`](01-logical-order-of-execution.md)
- [x] WHERE Clause → [`02-where-clause.md`](02-where-clause.md)
- [x] WITH Clause (CTE) → [`03-with-clause.md`](03-with-clause.md)
- [x] HAVING Clause → [`04-having-clause.md`](04-having-clause.md)
- [x] ORDER BY Clause → [`05-order-by-clause.md`](05-order-by-clause.md)
- [x] GROUP BY Clause → [`06-group-by-clause.md`](06-group-by-clause.md)
- [x] LIMIT Clause → [`07-limit-clause.md`](07-limit-clause.md)
- [x] DISTINCT Clause → [`08-distinct-clause.md`](08-distinct-clause.md)
- [x] TOP, LIMIT and FETCH FIRST → [`09-top-limit-and-fetch-first.md`](09-top-limit-and-fetch-first.md)
- [x] SQL Aliases → [`10-sql-aliases.md`](10-sql-aliases.md)
- [x] Mini project: Social Media Data Analysis → [`11-mini-project-social-media-data-analysis.md`](11-mini-project-social-media-data-analysis.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
