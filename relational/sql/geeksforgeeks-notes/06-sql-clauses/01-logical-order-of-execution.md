# Logical order of execution (my addition)
> Part of **SQL Clauses** (GeeksforGeeks SQL tutorial, section 6). Notes are in my own words.

You **write** a query in one order, but the database **runs** the clauses in a different order. Knowing this order explains many "why does this not work?" errors.

```
 Written order                      Logical (run) order
 -------------                      -------------------
 SELECT ...           (5)           1. FROM      pick the table(s), do joins
 DISTINCT             (6)           2. WHERE     keep only matching ROWS
 FROM ...             (1)           3. GROUP BY  make groups of rows
 WHERE ...            (2)           4. HAVING    keep only matching GROUPS
 GROUP BY ...         (3)           5. SELECT    compute output columns + aliases
 HAVING ...           (4)           6. DISTINCT  remove duplicate output rows
 ORDER BY ...         (7)           7. ORDER BY  sort the rows
 LIMIT / OFFSET       (8)           8. LIMIT     cut the result to N rows

   FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> LIMIT

   all rows        fewer rows     groups      fewer groups   columns    unique     sorted    first N
  [##########] -> [#######]  -> [## ## ##] -> [## ##]   ->  [a b c] -> [a b] ->  [b a] -> [b]
```

What this order explains:
1. A column **alias** made in `SELECT` (step 5) **cannot be used in `WHERE`** (step 2), because `WHERE` runs first. The alias does not exist yet.
2. The same alias **can be used in `ORDER BY`** (step 7), because `SELECT` has already run.
3. `WHERE` cannot use aggregates like `SUM()` because groups are made later (step 3). Use `HAVING` for that.
4. `LIMIT` is applied last, so it cuts the **sorted** result.

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

-- The alias yearly works in ORDER BY (runs after SELECT)
SELECT name, salary * 12 AS yearly
FROM employees
ORDER BY yearly DESC
LIMIT 2;
--  name  | yearly
-- -------+--------
--  Neha  | 816000
--  Arjun | 720000
```

```sql
-- no-run
-- The same alias in WHERE fails, because WHERE runs before SELECT:
SELECT name, salary * 12 AS yearly
FROM employees
WHERE yearly > 600000;
-- ERROR:  column "yearly" does not exist
-- Fix: repeat the expression (WHERE salary * 12 > 600000) or use a CTE / subquery.
```

**One line to remember:** FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT.

---
[Section overview](README.md) · [Quick view](notes.md) | [WHERE Clause](02-where-clause.md) →
