# CASE
> Part of **Conditionals and Control Flow** (GeeksforGeeks PostgreSQL tutorial, section 8). Notes are in my own words.

**`CASE`** is the **if / else of SQL**. It checks conditions one by one and **returns a value** for the first one that is true. Because it is an **expression**, you can use it almost anywhere a value is allowed.

Where you can use it:
- in the `SELECT` list (make a new computed column),
- in `WHERE`, `ORDER BY`, `GROUP BY` and `HAVING`,
- inside aggregates like `SUM(CASE ...)` and `COUNT(CASE ...)`,
- in `UPDATE ... SET col = CASE ... END`. (my addition)

## Syntax
There are two forms.

**1. General (searched) CASE** — every `WHEN` has its **own condition**:
```sql
-- no-run
CASE
    WHEN condition_1 THEN result_1
    WHEN condition_2 THEN result_2
    ...
    ELSE default_result
END
```

**2. Simple CASE** — **one expression** is compared with a list of values (only `=` checks):
```sql
-- no-run
CASE expression
    WHEN value_1 THEN result_1
    WHEN value_2 THEN result_2
    ...
    ELSE default_result
END
```

How it works:
1. The `WHEN`s are checked **from top to bottom**.
2. The **first** true one wins; the rest are not checked.
3. If none is true, the `ELSE` value is returned.
4. If there is **no `ELSE`**, the result is **`NULL`**. (my addition)
5. All `THEN` / `ELSE` results must be of **compatible types** (you cannot mix `INT` and `'text'` without a cast). (my addition)

## Working: sample table
```sql
DROP TABLE IF EXISTS team CASCADE;
CREATE TABLE team (
    emp_id   INT PRIMARY KEY,
    emp_name TEXT,
    dept     TEXT,
    salary   NUMERIC(10,2)
);
INSERT INTO team VALUES
 (1, 'Asha',  'IT',      82000),
 (2, 'Ravi',  'HR',      38000),
 (3, 'Neha',  'FIN',     56000),
 (4, 'Karan', 'IT',      47000),
 (5, 'Meera', 'OPS',     29000),
 (6, 'Arjun', 'FIN',     91000);

-- Example 1: general CASE -> put every employee in a salary band
SELECT emp_name, salary,
       CASE
           WHEN salary < 40000 THEN 'Low'
           WHEN salary < 70000 THEN 'Medium'
           ELSE 'High'
       END AS salary_band
FROM team
ORDER BY emp_id;
--  emp_name |  salary  | salary_band
-- ----------+----------+-------------
--  Asha     | 82000.00 | High
--  Ravi     | 38000.00 | Low
--  Neha     | 56000.00 | Medium
--  Karan    | 47000.00 | Medium
--  Meera    | 29000.00 | Low
--  Arjun    | 91000.00 | High
-- (6 rows)

-- Example 2: CASE inside SUM -> count employees in each band, in ONE row
SELECT SUM(CASE WHEN salary < 40000 THEN 1 ELSE 0 END)                       AS low_count,
       SUM(CASE WHEN salary >= 40000 AND salary < 70000 THEN 1 ELSE 0 END)   AS medium_count,
       SUM(CASE WHEN salary >= 70000 THEN 1 ELSE 0 END)                      AS high_count
FROM team;
--  low_count | medium_count | high_count
-- -----------+--------------+------------
--          2 |            2 |          2
-- (1 row)

-- Example 3: simple CASE -> turn department codes into full names
SELECT emp_name, dept,
       CASE dept
           WHEN 'HR'  THEN 'Human Resources'
           WHEN 'IT'  THEN 'Information Technology'
           WHEN 'FIN' THEN 'Finance'
           ELSE 'Other'
       END AS dept_name
FROM team
ORDER BY emp_id;
--  emp_name | dept |       dept_name
-- ----------+------+------------------------
--  Asha     | IT   | Information Technology
--  Ravi     | HR   | Human Resources
--  Neha     | FIN  | Finance
--  Karan    | IT   | Information Technology
--  Meera    | OPS  | Other
--  Arjun    | FIN  | Finance
-- (6 rows)

-- Example 4: simple CASE inside SUM -> head count per department
SELECT SUM(CASE dept WHEN 'IT'  THEN 1 ELSE 0 END) AS it,
       SUM(CASE dept WHEN 'HR'  THEN 1 ELSE 0 END) AS hr,
       SUM(CASE dept WHEN 'FIN' THEN 1 ELSE 0 END) AS fin
FROM team;
--  it | hr | fin
-- ----+----+-----
--   2 |  1 |   2
-- (1 row)
```

Why Example 1 works with only `< 70000` in the second `WHEN`: rows below 40000 were already caught by the first `WHEN`, so the second one only sees 40000 and above.

Examples 2 and 4 turn **rows into columns** (a small **pivot**). The `ELSE 0` matters: without it, non-matching rows give `NULL`, and `SUM` ignores `NULL`s, so you get the same totals — but if **no** row matches you would get `NULL` instead of `0`. (my addition)

## CASE in WHERE, ORDER BY, GROUP BY and HAVING (my addition)
```sql
DROP TABLE IF EXISTS team CASCADE;
CREATE TABLE team (emp_id INT PRIMARY KEY, emp_name TEXT, dept TEXT, salary NUMERIC(10,2));
INSERT INTO team VALUES
 (1, 'Asha', 'IT', 82000), (2, 'Ravi', 'HR', 38000), (3, 'Neha', 'FIN', 56000),
 (4, 'Karan', 'IT', 47000), (5, 'Meera', 'OPS', 29000), (6, 'Arjun', 'FIN', 91000);

-- GROUP BY a CASE (group by the band) + HAVING with a CASE-based count
SELECT CASE WHEN salary < 50000 THEN 'below 50k' ELSE '50k and above' END AS band,
       count(*) AS people,
       round(avg(salary)) AS avg_salary
FROM team
GROUP BY 1
HAVING count(CASE WHEN dept = 'FIN' THEN 1 END) >= 1   -- keep bands that contain someone from FIN
ORDER BY band;
--      band      | people | avg_salary
-- ---------------+--------+------------
--  50k and above |      3 |      76333
-- (1 row)

-- ORDER BY a CASE: custom sort order (IT first, then FIN, then the rest)
SELECT emp_name, dept FROM team
ORDER BY CASE dept WHEN 'IT' THEN 1 WHEN 'FIN' THEN 2 ELSE 3 END, emp_name;
--  emp_name | dept
-- ----------+------
--  Asha     | IT
--  Karan    | IT
--  Arjun    | FIN
--  Neha     | FIN
--  Meera    | OPS
--  Ravi     | HR
-- (6 rows)
```

Only the `50k and above` band has FIN people (Neha, Arjun), so `HAVING` drops the other band. `count(CASE WHEN ... THEN 1 END)` counts only rows where the CASE is not `NULL` (no `ELSE` => `NULL` for the others).

## Postgres shortcut: FILTER (my addition)
Postgres has a cleaner way to write "aggregate only some rows": `aggregate(...) FILTER (WHERE condition)`.

```sql
DROP TABLE IF EXISTS team CASCADE;
CREATE TABLE team (emp_id INT PRIMARY KEY, emp_name TEXT, dept TEXT, salary NUMERIC(10,2));
INSERT INTO team VALUES
 (1, 'Asha', 'IT', 82000), (2, 'Ravi', 'HR', 38000), (3, 'Neha', 'FIN', 56000),
 (4, 'Karan', 'IT', 47000), (5, 'Meera', 'OPS', 29000), (6, 'Arjun', 'FIN', 91000);

SELECT count(*) FILTER (WHERE salary < 40000)                      AS low_count,
       count(*) FILTER (WHERE salary >= 40000 AND salary < 70000)  AS medium_count,
       count(*) FILTER (WHERE salary >= 70000)                     AS high_count,
       sum(salary) FILTER (WHERE dept = 'IT')                      AS it_payroll
FROM team;
--  low_count | medium_count | high_count | it_payroll
-- -----------+--------------+------------+------------
--          2 |            2 |          2 |  129000.00
-- (1 row)
```

## A NULL trap with simple CASE (my addition)
Simple CASE uses `=`, and `NULL = NULL` is not true. So `WHEN NULL` **never** matches. Use the general form with `IS NULL`.

```sql
SELECT x,
       CASE x WHEN NULL THEN 'is null' ELSE 'not matched' END AS simple_case,
       CASE WHEN x IS NULL THEN 'is null' ELSE 'has value' END AS general_case
FROM (VALUES (1), (NULL)) AS t(x);
--  x | simple_case | general_case
-- ---+-------------+--------------
--  1 | not matched | has value
--    | not matched | is null
-- (2 rows)
```

## One line to remember
`CASE WHEN cond THEN a ... ELSE b END` returns the value of the first true branch (or `NULL` with no `ELSE`); combine it with `SUM`/`COUNT` (or Postgres `FILTER`) to count by category.

See also: [SQL notes — CASE Statement](../../../sql/geeksforgeeks-notes/07-sql-operators/notes.md)

---
[Section overview](README.md) · [Quick view](notes.md) | [COALESCE](02-coalesce.md) →
