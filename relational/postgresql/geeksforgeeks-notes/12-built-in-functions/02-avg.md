# AVG()
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

**`AVG(expression)`** is an **aggregate** function that returns the **arithmetic mean** (sum ÷ count) of a numeric column.

- It **skips NULLs**: they are left out of both the sum and the count.
- Use it for simple statistics, alone or with `GROUP BY` and `HAVING`.

## Syntax
```sql
-- no-run
AVG(expression)              -- expression = numeric column or calculation
AVG(DISTINCT expression)     -- average of the distinct values only (my addition)
```

## Examples
Sample table used for AVG (my own data):
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
  emp_id     int PRIMARY KEY,
  name       text NOT NULL,
  department text NOT NULL,
  salary     int
);
INSERT INTO employees VALUES
  (1, 'Asha',  'Sales', 52000),
  (2, 'Ravi',  'Sales', 61000),
  (3, 'Neha',  'IT',    75000),
  (4, 'Karan', 'IT',    68000),
  (5, 'Divya', 'HR',    45000),
  (6, 'Arjun', 'HR',    NULL);      -- salary not decided yet

-- Example 1: average salary of everybody
SELECT AVG(salary) AS average_salary FROM employees;
--    average_salary
-- --------------------
--  60200.000000000000
-- (5 salaries: 301000 / 5. Arjun's NULL is ignored, not counted as 0.)

-- Make it readable with round() and a cast (my addition)
SELECT round(AVG(salary), 2) AS avg_2dp,
       AVG(salary)::int      AS avg_int
FROM employees;
--  avg_2dp  | avg_int
-- ----------+---------
--  60200.00 |   60200

-- Example 2: AVG with GROUP BY -> one average per department
SELECT department, round(AVG(salary), 2) AS average_salary
FROM employees
GROUP BY department
ORDER BY department;
--  department | average_salary
-- ------------+----------------
--  HR         |       45000.00
--  IT         |       71500.00
--  Sales      |       56500.00

-- Example 3: AVG with WHERE -> only Sales rows are averaged
SELECT AVG(salary) AS average_salary
FROM employees
WHERE department = 'Sales';
--    average_salary
-- --------------------
--  56500.000000000000

-- Example 4: AVG with HAVING -> keep departments whose average > 55000
SELECT department, round(AVG(salary), 2) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 55000
ORDER BY department;
--  department | average_salary
-- ------------+----------------
--  IT         |       71500.00
--  Sales      |       56500.00
```
How Example 4 works:
1. `GROUP BY` makes 3 groups: HR, IT, Sales.
2. `AVG` is computed for each group: 45000, 71500, 56500.
3. `HAVING` drops HR (45000 is not > 55000).

## Things to know (my addition)
| Situation | Result |
|---|---|
| Input type `int`/`bigint`/`numeric` | Result is **`numeric`** (exact, many decimals) |
| Input type `real`/`double precision` | Result is `double precision` |
| All values NULL, or no rows | Result is **NULL** (not 0) |
| Want NULL treated as 0 | `AVG(COALESCE(salary, 0))` |

```sql
DROP TABLE IF EXISTS scores CASCADE;
CREATE TABLE scores (student text, marks int);
INSERT INTO scores VALUES ('Asha', 80), ('Ravi', 80), ('Neha', 50), ('Karan', NULL);

SELECT AVG(marks)                       AS avg_normal,     -- (80+80+50)/3
       AVG(DISTINCT marks)              AS avg_distinct,   -- (80+50)/2
       AVG(COALESCE(marks, 0))          AS avg_null_as_0,  -- (80+80+50+0)/4
       pg_typeof(AVG(marks))            AS result_type
FROM scores;
--      avg_normal      |    avg_distinct     |    avg_null_as_0    | result_type
-- ---------------------+---------------------+---------------------+-------------
--  70.0000000000000000 | 65.0000000000000000 | 52.5000000000000000 | numeric

SELECT AVG(marks) AS avg_of_nobody FROM scores WHERE student = 'Nobody';
--  avg_of_nobody
-- ---------------
--
-- (one row, value NULL)
```

**One line to remember:** `AVG` = sum of non-NULL values ÷ count of non-NULL values; wrap it in `round(..., 2)` for display.

See also: [SQL functions notes](../../../sql/geeksforgeeks-notes/08-sql-functions/notes.md)

---
← [Kinds of built-in functions (quick start)](01-kinds-of-built-in-functions.md) | [Section overview](README.md) · [Quick view](notes.md) | [COUNT()](03-count.md) →
