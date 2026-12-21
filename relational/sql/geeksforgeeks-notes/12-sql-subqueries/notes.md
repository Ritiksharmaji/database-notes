# SQL Subqueries — quick view
> Source topics: GeeksforGeeks SQL tutorial, section 12. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [What is a subquery](01-what-is-a-subquery.md) | A SELECT in parentheses inside another statement; its result feeds the outer query. |
| 02 | [Where a subquery can go](02-where-a-subquery-can-go.md) | SELECT (extra column), WHERE (filter), FROM (derived table), HAVING (filter groups). |
| 03 | [Types of subqueries](03-types-of-subqueries.md) | Single-row, multi-row and correlated — each needs the right operator. |
| 04 | [Examples: WHERE, FROM, JOIN](04-subquery-examples-where-from-and-join.md) | The same student data queried with `IN`, a derived table, and a join to a subquery. |
| 05 | [Correlated subqueries](05-correlated-subqueries-in-detail.md) | The inner query uses the outer row, so it is (logically) run once per row; works in UPDATE and DELETE too. |
| 06 | [Nested query operators](06-nested-queries-and-their-operators.md) | `IN`, `NOT IN` (NULL trap), `ANY`, `ALL`, `EXISTS`, `NOT EXISTS`. |
| 07 | [Subquery or JOIN?](07-subquery-or-join.md) | Subquery to filter or compare with an aggregate; JOIN when you need columns from both tables. |
| 08 | [Mini project: employee performance](08-mini-project-employee-performance-analysis.md) | Ten HR questions on one database, each practising a subquery technique. |

## Types at a glance

| Type | Returns | Operators | Runs |
|---|---|---|---|
| **Single-row** (scalar) | at most one row, one column | `=` `<` `>` `<=` `>=` `<>` | once |
| **Multi-row** | many rows | `IN`, `NOT IN`, `ANY`, `ALL`, `EXISTS` | once |
| **Correlated** | depends on the outer row | any of the above | once per outer row (logically) |

How to spot a correlated one: the inner query **mentions the outer table's alias**.

```
 outer row Asha (dept 10) --> inner AVG WHERE dept_id = 10 --> 75000 --> 90000 > 75000  keep
 outer row Ravi (dept 10) --> inner AVG WHERE dept_id = 10 --> 75000 --> 60000 > 75000  drop
```

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
SELECT * FROM t WHERE col > (SELECT AVG(col) FROM t);            -- scalar in WHERE
SELECT name, (SELECT AVG(salary) FROM t) AS avg_all FROM t;       -- scalar in SELECT
SELECT AVG(total) FROM (SELECT dept, SUM(x) AS total
                        FROM t GROUP BY dept) AS d;               -- derived table (alias!)
SELECT dept FROM t GROUP BY dept
HAVING AVG(x) > (SELECT AVG(x) FROM t);                           -- in HAVING

SELECT * FROM a WHERE id IN (SELECT a_id FROM b WHERE ...);       -- multi-row
SELECT * FROM a WHERE x > ALL (SELECT x FROM b);                  -- bigger than the max
SELECT * FROM a WHERE x > ANY (SELECT x FROM b);                  -- bigger than the min

SELECT * FROM e WHERE salary > (SELECT AVG(x.salary) FROM e x
                                WHERE x.dept_id = e.dept_id);     -- correlated
SELECT * FROM a WHERE EXISTS     (SELECT 1 FROM b WHERE b.a_id = a.id);  -- has a match
SELECT * FROM a WHERE NOT EXISTS (SELECT 1 FROM b WHERE b.a_id = a.id);  -- has no match

UPDATE e SET salary = (SELECT ROUND(AVG(x.salary), 2) FROM e x
                       WHERE x.dept_id = e.dept_id) WHERE ...;    -- correlated UPDATE
DELETE FROM e WHERE NOT EXISTS (SELECT 1 FROM e s
                                WHERE s.manager_id = e.emp_id);   -- correlated DELETE
```

## ANY / ALL decoded

| Written as | Same as |
|---|---|
| `x > ANY (list)` | `x > MIN(list)` |
| `x > ALL (list)` | `x > MAX(list)` |
| `x < ANY (list)` | `x < MAX(list)` |
| `x < ALL (list)` | `x < MIN(list)` |
| `x = ANY (list)` | `x IN (list)` |
| `x <> ALL (list)` | `x NOT IN (list)` |

Empty list: `ALL` is **TRUE**, `ANY` is **FALSE**.

## Subquery or JOIN?

| Use a subquery when | Use a JOIN when |
|---|---|
| you only **filter** by another table (`IN`, `EXISTS`) | you need **columns from both** tables |
| you compare with an **aggregate** (avg, max) | it is a simple key match |
| the question is "has **no** match" (`NOT EXISTS`) | you want to avoid repeated work on big tables |

## Traps to remember

- **`=` with many rows** fails: *more than one row returned by a subquery*. Use `IN`.
- **`NOT IN` + one NULL = zero rows.** Filter `IS NOT NULL` in the subquery, or use `NOT EXISTS` (NULL-safe).
- **A derived table needs an alias** (`AS t`) — always give one.
- **`ORDER BY` inside a subquery** does not order the final result; sort in the outer query.
- **A JOIN to a "many" side duplicates** the outer row; `IN` / `EXISTS` never do.
- **Correlated subqueries can be slow** on big tables (though the planner often rewrites them as joins); window functions are another option.
- In a correlated `UPDATE`, the subquery sees the table **as it was before** the update.

## Practice questions
1. What is wrong with `SELECT name FROM employees WHERE dept_id = (SELECT dept_id FROM departments WHERE city = 'Pune');` when two departments are in Pune? How do you fix it?
<details><summary>Answer</summary>

The subquery returns **two rows**, but `=` needs a single value, so PostgreSQL raises *"more than one row returned by a subquery used as an expression"*. Fix: use `IN` instead of `=`.
</details>

2. Is this subquery correlated? `SELECT name FROM student s WHERE EXISTS (SELECT 1 FROM student_course sc WHERE sc.s_id = s.s_id);`
<details><summary>Answer</summary>

Yes. The inner query uses `s.s_id`, a column of the **outer** row, so it is evaluated per student. It returns students who have at least one enrolment.
</details>

3. `SELECT name FROM student WHERE s_id NOT IN (SELECT s_id FROM student_course);` returns 0 rows, but you know some students have no course. Why?
<details><summary>Answer</summary>

`student_course.s_id` contains a **NULL**. `x NOT IN (..., NULL)` can never be TRUE (comparison with NULL is UNKNOWN), so every row is filtered out. Fix: add `WHERE s_id IS NOT NULL` in the subquery, or use `NOT EXISTS`.
</details>

4. Ages of Pune students are 19 and 22. Which ages pass `age > ANY (...)` and which pass `age > ALL (...)`?
<details><summary>Answer</summary>

`> ANY` means "greater than at least one", i.e. `> 19` (the minimum): ages 20, 21, 22, 23 pass.
`> ALL` means "greater than every one", i.e. `> 22` (the maximum): only 23 passes.
</details>

### One line to remember
A subquery is a SELECT inside another statement: single-row ones go with `=`/`>`, multi-row ones with `IN`/`ANY`/`ALL`/`EXISTS`, and a correlated one uses the outer row's columns so it is evaluated once per outer row; prefer `NOT EXISTS` over `NOT IN` when NULLs are possible.
