# SQL Clauses — quick view
> Source topics: GeeksforGeeks SQL tutorial, section 6. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Logical order of execution](01-logical-order-of-execution.md) | You write SELECT first, but the database runs FROM first (my addition). |
| 02 | [WHERE](02-where-clause.md) | Keeps only the **rows** where the condition is true (SELECT, UPDATE, DELETE). |
| 03 | [WITH (CTE)](03-with-clause.md) | A named temporary result that the main query reads like a table. |
| 04 | [HAVING](04-having-clause.md) | Filters **groups** after GROUP BY, usually on an aggregate. |
| 05 | [ORDER BY](05-order-by-clause.md) | Sorts the result; ASC is the default; no ORDER BY = no fixed order. |
| 06 | [GROUP BY](06-group-by-clause.md) | One output row per group of equal values, used with aggregates. |
| 07 | [LIMIT](07-limit-clause.md) | Returns only N rows; with OFFSET it gives paging and the Nth value. |
| 08 | [DISTINCT](08-distinct-clause.md) | Removes duplicate output rows; all NULLs count as one. |
| 09 | [TOP, LIMIT, FETCH FIRST](09-top-limit-and-fetch-first.md) | Same "first N rows" idea, three spellings; FETCH FIRST is standard. |
| 10 | [Aliases](10-sql-aliases.md) | Temporary names for columns or tables; needed for a self join. |
| 11 | [Mini project: social media](11-mini-project-social-media-data-analysis.md) | A small photo/video app schema analysed with every clause of the section. |

## Written order vs run order

```
 Written:  SELECT  DISTINCT  FROM  WHERE  GROUP BY  HAVING  ORDER BY  LIMIT
 Runs:     FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> LIMIT
           rows    fewer     groups     fewer     columns   unique     sorted     first N
                   rows                 groups
```

What this explains:
- A `SELECT` **alias cannot be used in WHERE** (WHERE runs first), but **can be used in ORDER BY**.
- `WHERE` cannot use `SUM()` etc.; groups do not exist yet. Use `HAVING`.
- `LIMIT` runs last, so it cuts the **sorted** result.

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
WITH cte_name AS (                          -- named temporary result
    SELECT ... FROM ... WHERE ...
),
second_cte AS (SELECT ... FROM cte_name)     -- a later CTE can read an earlier one
SELECT DISTINCT e.dept AS department,        -- column alias
       COUNT(*)        AS cnt
FROM employees AS e                          -- table alias
WHERE e.salary > 40000                       -- row filter
GROUP BY e.dept                              -- one row per dept
HAVING COUNT(*) > 1                          -- group filter
ORDER BY cnt DESC, department ASC            -- alias is OK here
LIMIT 10 OFFSET 20;                          -- skip 20, return 10

SELECT ... ORDER BY marks DESC NULLS LAST;                   -- move NULLs
SELECT DISTINCT ON (dept) dept, name, salary
FROM employees ORDER BY dept, salary DESC;                   -- top row per group
SELECT DISTINCT salary FROM employees
ORDER BY salary DESC LIMIT 1 OFFSET 2;                       -- 3rd highest value
SELECT ... ORDER BY score DESC FETCH FIRST 2 ROWS WITH TIES; -- keep ties
```

## Which clause when

| Need | Clause |
|---|---|
| Drop single rows | `WHERE` |
| Drop whole groups (by an aggregate) | `HAVING` |
| One row per category | `GROUP BY` + aggregate |
| Break a long query into named steps | `WITH` (CTE) |
| Remove repeated output rows | `DISTINCT` |
| First row of each group (Postgres) | `DISTINCT ON` + `ORDER BY` |
| Top N / paging | `ORDER BY` + `LIMIT` / `OFFSET` |

| | WHERE | HAVING |
|---|---|---|
| Filters | rows | groups |
| Runs | before GROUP BY | after GROUP BY |
| Aggregates allowed? | no | yes |

First N rows in other databases:

| Task | SQL Server | MySQL | PostgreSQL | Oracle 12c+ |
|---|---|---|---|---|
| first 3 rows | `SELECT TOP 3 ...` | `LIMIT 3` | `LIMIT 3` or `FETCH FIRST 3 ROWS ONLY` | `FETCH FIRST 3 ROWS ONLY` |
| skip 2, take 3 | `OFFSET 2 ROWS FETCH NEXT 3 ROWS ONLY` | `LIMIT 2, 3` | `LIMIT 3 OFFSET 2` | `OFFSET 2 ROWS FETCH NEXT 3 ROWS ONLY` |
| top 50 % | `TOP 50 PERCENT` | not built in | not built in | `FETCH FIRST 50 PERCENT ROWS ONLY` |

## Traps to remember

- **GROUP BY rule:** every column in `SELECT` must be inside an aggregate or listed in `GROUP BY`.
- **HAVING without GROUP BY** treats the whole table as one group, so only aggregates can appear.
- **No ORDER BY = no guaranteed order**, so `LIMIT` without `ORDER BY` returns "some" rows.
- **Nth highest with OFFSET** needs `DISTINCT` if values can repeat, or a tie returns the same value twice.
- **MySQL `LIMIT 2, 3`** means skip 2, take 3: offset comes first.
- **NULLs sort last in ASC and first in DESC** in PostgreSQL; change it with `NULLS FIRST / LAST`.
- **`DISTINCT a, b`** removes only repeated pairs, not repeated `a` values.
- **Self join needs two table aliases** and a condition like `c1.id <> c2.id` so a row does not match itself.

### One line to remember
Clauses run in the order **FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT**; `WHERE` filters rows, `HAVING` filters groups, and only `ORDER BY` makes the row order (and so `LIMIT`) predictable.

## Practice questions

**1.** Why does `SELECT name, salary*12 AS yearly FROM employees WHERE yearly > 600000;` fail, while the same alias works in `ORDER BY`?
<details><summary>Answer</summary>

`WHERE` runs (step 2) before `SELECT` (step 5), so the alias `yearly` does not exist yet. `ORDER BY` runs after `SELECT` (step 7), so the alias is known. Fix: `WHERE salary * 12 > 600000`, or compute it in a CTE first.
</details>

**2.** Write a query to show departments that have **more than 1 employee earning over 40000**.
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT dept, COUNT(*) AS cnt
FROM employees
WHERE salary > 40000          -- row filter first
GROUP BY dept
HAVING COUNT(*) > 1           -- group filter after
ORDER BY dept;
--  HR | 2
--  IT | 2
```
Sales is gone because Karan (35000) was removed by `WHERE`, leaving only 1 row in that group.
</details>

**3.** Get the **2nd highest salary** using `LIMIT/OFFSET`, and say what can go wrong.
<details><summary>Answer</summary>

`SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;` → 60000. Without `DISTINCT`, if two people share the top salary, `OFFSET 1` returns the top salary again. Without `ORDER BY`, the result is random.
</details>

**4.** What is the difference between `SELECT DISTINCT a, b` and `SELECT DISTINCT a`?
<details><summary>Answer</summary>

`DISTINCT a, b` removes rows only when the **pair** (a, b) repeats, so the same `a` can appear several times with different `b` values. `DISTINCT a` returns each `a` once.
</details>
