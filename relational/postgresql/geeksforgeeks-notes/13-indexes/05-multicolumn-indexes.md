# Multicolumn Indexes
> Part of **Indexes** (GeeksforGeeks PostgreSQL tutorial, section 13). Notes are in my own words.

A **multicolumn (composite) index** is one index on **two or more columns**. It helps queries that filter, join or sort on those columns **together**.

Benefits:
- Faster filtering and sorting when the columns are used together.
- Better plans for `WHERE`, `JOIN` and `ORDER BY` that use the columns.
- Less execution time for column combinations you query often.

## Syntax
```sql
-- no-run
CREATE INDEX index_name ON table_name (column_1, column_2, ...);
```
A B-tree index can have **up to 32 key columns** (my addition).

## Working: how a composite index is sorted
The index is sorted by `column_1` first; **inside** each value of `column_1`, by `column_2`, and so on. Like a phone book sorted by surname, then first name.
```
Index (department, salary)
  Finance | 30001  -> row
  Finance | 30009  -> row
  ...
  HR      | 30005  -> row
  HR      | 30013  -> row
  ...
  IT      | 99986  -> row
  IT      | 99994  -> row
```

## Examples
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
  employee_id int PRIMARY KEY,
  full_name   text NOT NULL,
  department  text NOT NULL,
  city        text NOT NULL,
  salary      int  NOT NULL
);
INSERT INTO employees
SELECT g, 'emp_' || g,
       (ARRAY['HR','Sales','IT','Finance','Support','Legal','Ops','Admin'])[1 + g % 8],
       (ARRAY['Pune','Delhi','Mumbai','Jaipur'])[1 + g % 4],
       30000 + (g * 37) % 70000
FROM generate_series(1, 100000) AS g;

-- Example 1: create a two-column index
CREATE INDEX idx_department_salary ON employees (department, salary);
VACUUM ANALYZE employees;

-- Example 2: query that filters on both columns
EXPLAIN (COSTS OFF)
SELECT employee_id, full_name FROM employees
WHERE department = 'HR' AND salary > 99000;
--  Bitmap Heap Scan on employees
--    Recheck Cond: ((department = 'HR'::text) AND (salary > 99000))
--    ->  Bitmap Index Scan on idx_department_salary
--          Index Cond: ((department = 'HR'::text) AND (salary > 99000))

SELECT count(*) FROM employees WHERE department = 'HR' AND salary > 99000;
--  count
-- -------
--    172
```
Plan shape: both conditions are in the **Index Cond**, so the index narrows straight to `HR` rows with salary above 99000 (172 rows). That is a medium-sized set, so Postgres uses a **bitmap** scan.

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
  employee_id int PRIMARY KEY,
  full_name   text NOT NULL,
  department  text NOT NULL,
  city        text NOT NULL,
  salary      int  NOT NULL
);
INSERT INTO employees
SELECT g, 'emp_' || g,
       (ARRAY['HR','Sales','IT','Finance','Support','Legal','Ops','Admin'])[1 + g % 8],
       (ARRAY['Pune','Delhi','Mumbai','Jaipur'])[1 + g % 4],
       30000 + (g * 37) % 70000
FROM generate_series(1, 100000) AS g;

-- Example 3: a three-column index
CREATE INDEX idx_department_salary_city ON employees (department, salary, city);
VACUUM ANALYZE employees;

EXPLAIN (COSTS OFF)
SELECT employee_id FROM employees
WHERE department = 'HR' AND salary = 99001 AND city = 'Delhi';
--  Index Scan using idx_department_salary_city on employees
--    Index Cond: ((department = 'HR'::text) AND (salary = 99001) AND (city = 'Delhi'::text))
```

## The leftmost-prefix rule (my addition)
A composite B-tree index is most useful when the query uses the **leading (leftmost) columns**. For an index on `(department, salary)`:

| Query uses | Can the index help? | Why |
|---|---|---|
| `department` and `salary` | **Yes, best** | Both columns narrow the search |
| `department` only | **Yes** | It is the leading column |
| `salary` only | **Usually no** (in Postgres 17) | Salaries are scattered across all departments in the index |
| `ORDER BY department, salary` | **Yes** | The index is already in that order |
| `WHERE department = 'IT' ORDER BY salary DESC` | **Yes** | Read the `IT` part backward |

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
  employee_id int PRIMARY KEY,
  department  text NOT NULL,
  salary      int  NOT NULL
);
INSERT INTO employees
SELECT g,
       (ARRAY['HR','Sales','IT','Finance','Support','Legal','Ops','Admin'])[1 + g % 8],
       30000 + (g * 37) % 70000
FROM generate_series(1, 100000) AS g;
CREATE INDEX idx_department_salary ON employees (department, salary);
VACUUM ANALYZE employees;

-- leading column only -> index used
EXPLAIN (COSTS OFF) SELECT employee_id FROM employees WHERE department = 'HR';
--  Bitmap Heap Scan on employees
--    Recheck Cond: (department = 'HR'::text)
--    ->  Bitmap Index Scan on idx_department_salary
--          Index Cond: (department = 'HR'::text)

-- second column only -> table scan
EXPLAIN (COSTS OFF) SELECT employee_id FROM employees WHERE salary = 99001;
--  Seq Scan on employees
--    Filter: (salary = 99001)

-- top 3 salaries in IT, read straight from the index
EXPLAIN (COSTS OFF)
SELECT department, salary FROM employees
WHERE department = 'IT' ORDER BY salary DESC LIMIT 3;
--  Limit
--    ->  Index Only Scan Backward using idx_department_salary on employees
--          Index Cond: (department = 'IT'::text)

SELECT department, salary FROM employees
WHERE department = 'IT' ORDER BY salary DESC LIMIT 3;
--  department | salary
-- ------------+--------
--  IT         |  99994
--  IT         |  99986
--  IT         |  99986
```
(PostgreSQL 18 adds "skip scan", which can sometimes use the index for the second column alone. On 17, plan for the leftmost rule.)

## Choosing column order (my addition)
1. Put columns used with **`=`** first, columns used with **ranges** (`>`, `BETWEEN`) or `ORDER BY` after them.
2. Among `=` columns, put the one used **in the most queries** first, so more queries can use the prefix.
3. Don't build `(a, b)` **and** `(a)`: the composite already covers queries on `a` alone.
4. Keep it short: every extra column makes the index bigger and slower to update.

**One line to remember:** a composite index is sorted by column 1, then column 2 — so it helps queries that use the leftmost columns.

---
← [UNIQUE Index](04-unique-index.md) | [Section overview](README.md) · [Quick view](notes.md) | [Index types: B-tree, Hash, GIN, GiST, BRIN (my addition)](06-index-types-b-tree-hash-gin-gist-brin.md) →
