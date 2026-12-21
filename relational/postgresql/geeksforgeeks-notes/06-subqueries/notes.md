# Subqueries — quick view
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 6. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [What is a Subquery](01-what-is-a-subquery.md) | A query inside brackets whose result feeds the outer query. |
| 02 | [Where a Subquery Can Go](02-where-a-subquery-can-go.md) | SELECT, FROM, WHERE, HAVING, INSERT, UPDATE and DELETE — anywhere a value, list or table fits. |
| 03 | [Types of Subqueries](03-types-of-subqueries.md) | Single-row, multi-row and correlated (runs per outer row). |
| 04 | [Subquery Examples: WHERE, UPDATE, DELETE, FROM](04-subquery-examples-where-update-delete-from.md) | Filter rows, pick rows to change, or use a derived table; a CTE is a named subquery. |
| 05 | [EXISTS Operator](05-exists-operator.md) | TRUE if the subquery returns at least one row; `NOT EXISTS` is the safe anti-join. |
| 06 | [ANY Operator](06-any-operator.md) | TRUE if the comparison holds for **at least one** value; `= ANY` is `IN`. |
| 07 | [ALL Operator](07-all-operator.md) | TRUE only if the comparison holds for **every** value; empty set gives TRUE. |
| 08 | [ANY and ALL with arrays (my addition)](08-any-and-all-with-arrays.md) | `value = ANY(array)` is IN for arrays and lets an app pass a list as one parameter. |
| 09 | [LATERAL subqueries (my addition)](09-lateral-subqueries.md) | A FROM subquery that can see the current row of earlier tables, like a for-each loop. |
| 10 | [Mini project: Online course platform](10-mini-project-online-course-platform.md) | Eight questions on students, courses and enrollments using every subquery tool. |
| 11 | [Practice questions](11-practice-questions.md) | Self-test questions with runnable answers. |

## Types and rules

| Type | Returns | Used with | Runs |
|---|---|---|---|
| **Single-row** (scalar) | 1 row, 1 column | `=`, `<>`, `>`, `<`, `>=`, `<=` | once |
| **Multi-row** | 1 column, many rows | `IN`, `ANY`, `ALL` | once |
| **Correlated** | depends on the outer row | any operator, `EXISTS` | logically once **per outer row** |

Rules: always in **brackets**; a FROM subquery gets an **alias** (optional only from Postgres 16); with `=`/`>` it must return **at most one row**; with `IN`/`ANY`/`ALL` it must return **one column**.

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
SELECT name FROM emp WHERE salary > (SELECT AVG(salary) FROM emp);      -- single-row
SELECT name FROM emp WHERE dept IN (SELECT name FROM dept WHERE city = 'Pune');  -- multi-row
SELECT name FROM emp e
WHERE salary > (SELECT AVG(salary) FROM emp x WHERE x.dept = e.dept);   -- correlated

SELECT name, (SELECT MAX(salary) FROM emp) AS top FROM emp;             -- scalar in SELECT
SELECT AVG(salary) FROM (SELECT salary FROM emp WHERE salary > 50000) AS d;  -- derived table
UPDATE emp SET salary = salary + 5000 WHERE dept IN (SELECT ...);
DELETE FROM emp WHERE dept IN (SELECT ...);

SELECT * FROM students s
WHERE EXISTS     (SELECT 1 FROM enrollments e WHERE e.student_id = s.id);
SELECT * FROM students s
WHERE NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.id);  -- anti-join

WHERE price > ANY (SELECT price FROM p WHERE ...)     -- bigger than the smallest
WHERE price > ALL (SELECT price FROM p WHERE ...)     -- bigger than the biggest
WHERE 'sql' = ANY (tags)                              -- value left, array right
WHERE id = ANY ($1)                                   -- list as one parameter

SELECT d.name, t.*
FROM dept d
CROSS JOIN LATERAL (SELECT name, salary FROM emp e
                    WHERE e.dept = d.name
                    ORDER BY salary DESC LIMIT 2) t;  -- top-N per group
```

## Which tool when

| Condition | Same as | Plain words |
|---|---|---|
| `x = ANY (set)` | `x IN (set)` | equals some value |
| `x > ANY (set)` | `x > MIN(set)` | bigger than the smallest |
| `x > ALL (set)` | `x > MAX(set)` | bigger than the biggest |
| `x <> ALL (set)` | `x NOT IN (set)` | differs from every value |

| | `EXISTS` | `IN (subquery)` | `JOIN` |
|---|---|---|---|
| Question | any matching row? | value in this list? | columns from both tables |
| Duplicates outer rows | never | never | yes, one per match |
| Negated with NULLs | `NOT EXISTS` is safe | `NOT IN` returns nothing | `LEFT JOIN ... IS NULL` is safe |

| Need | Simplest tool |
|---|---|
| 1 top row per group | `DISTINCT ON` |
| N top rows per group | `LATERAL ... ORDER BY ... LIMIT N` (or `ROW_NUMBER()`) |
| Several columns per row from another table | `LATERAL` (a scalar subquery gives one column) |
| Long or reused subquery | a CTE (`WITH ...`) |

## Traps to remember

- **"more than one row returned by a subquery"**: a scalar subquery gave many rows. Use `IN` / `= ANY`, or `MAX`, `LIMIT 1`, a unique key.
- **`NOT IN` + NULL** returns no rows; use `NOT EXISTS`.
- **ANY over an empty set is FALSE; ALL over an empty set is TRUE** (vacuous truth).
- **`x <> ANY (set)`** is true for almost everything — usually you meant `<> ALL`.
- **Aliases matter** in correlated subqueries: they tell Postgres which copy of the table you mean.
- **"Once per row" is the logical meaning;** the planner often turns EXISTS/IN into joins. Check big queries with `EXPLAIN`.
- **DELETE with EXISTS:** never lose the WHERE, or every row goes; a foreign key may block the delete.
- **Without LATERAL**, a FROM subquery cannot see earlier tables (`invalid reference to FROM-clause entry`).

### One line to remember
Single-row subqueries pair with `=`/`>`, multi-row ones with `IN`/`ANY`/`ALL`, correlated ones run per outer row; use `NOT EXISTS` (not `NOT IN`) for "no match", remember ALL over an empty set is TRUE, and use LATERAL for top-N per group.
