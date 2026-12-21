# SQL Operators — quick view
> Source topics: GeeksforGeeks SQL tutorial, section 7. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Logical operators](01-logical-operators.md) | AND, OR, NOT and friends give TRUE, FALSE or UNKNOWN (when NULL is involved). |
| 02 | [LIKE](02-like-operator.md) | Pattern match: `%` = any characters, `_` = exactly one; Postgres `ILIKE` ignores case. |
| 03 | [IN](03-in-operator.md) | Value equals any item in a list or subquery: a short form of many ORs. |
| 04 | [NOT](04-not-operator.md) | Flips a condition to exclude rows. |
| 05 | [NOT EQUAL (`<>`, `!=`)](05-not-equal-operator.md) | TRUE when values differ; NULL on either side gives NULL, so the row is dropped. |
| 06 | [IS NULL](06-is-null-operator.md) | The only correct test for "no value"; NULL is not 0 and not `''`. |
| 07 | [UNION](07-union-operator.md) | Stacks two SELECTs and removes duplicate rows. |
| 08 | [UNION ALL](08-union-all.md) | Stacks two SELECTs and keeps every row; faster. |
| 09 | [EXCEPT](09-except-operator.md) | Rows of the first query that the second does not have (A − B). |
| 10 | [BETWEEN](10-between-operator.md) | Inside a range, **both ends included**; numbers, dates and text. |
| 11 | [ALL and ANY](11-all-and-any-operators.md) | Compare one value with every / at least one value from a subquery. |
| 12 | [INTERSECT](12-intersect-operator.md) | Rows in both results (A ∩ B), duplicates removed. |
| 13 | [EXISTS](13-exists-operator.md) | TRUE if the (usually correlated) subquery returns at least one row. |
| 14 | [CASE](14-case-statement.md) | If-then-else inside a query; the first true WHEN wins. |
| 15 | [NULL traps](15-null-traps.md) | Three-valued logic and the `= NULL` / `NOT IN` traps (my addition). |
| 16 | [Mini project: e-commerce](16-mini-project-e-commerce-customer-analysis.md) | Customer segments and comparisons using every operator of the section. |

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
WHERE a = 1 AND (b = 2 OR c = 3)
WHERE city IN ('Pune', 'Delhi')            -- = city = 'Pune' OR city = 'Delhi'
WHERE NOT city = 'Pune'
WHERE name LIKE 'a%'                       -- starts with a
WHERE name LIKE '_a%'                      -- a at position 2
WHERE name ILIKE 'c%'                      -- Postgres: ignore case
WHERE name ~ '^[A-C]'                      -- Postgres regex instead of [A-C]%
WHERE price BETWEEN 10 AND 20              -- = price >= 10 AND price <= 20
WHERE phone IS NULL                        -- never "= NULL"
WHERE a IS DISTINCT FROM b                 -- NULL-safe "not equal"
WHERE x > ALL (SELECT ...)                 -- bigger than the largest
WHERE x > ANY (SELECT ...)                 -- bigger than the smallest
WHERE EXISTS (SELECT 1 FROM o WHERE o.cid = c.id)

SELECT ... UNION     SELECT ...            -- stack, remove duplicates
SELECT ... UNION ALL SELECT ...            -- stack, keep duplicates
SELECT ... INTERSECT SELECT ...            -- in both
SELECT ... EXCEPT    SELECT ...            -- in first, not in second
ORDER BY 1;                                -- one ORDER BY, at the very end

CASE status WHEN 'A' THEN 'Active' ELSE 'Other' END          -- simple CASE
CASE WHEN amount >= 5000 THEN 'Gold'
     WHEN amount >= 1000 THEN 'Silver' ELSE 'Bronze' END     -- searched CASE
```

## Which operator when

| Need | Use |
|---|---|
| Value in a short fixed list | `IN` |
| "Has at least one related row" | `EXISTS` |
| "Has no related row" (anti-join) | `NOT EXISTS` (NULL-safe) |
| Range of numbers or dates | `BETWEEN` |
| Partial text match | `LIKE` / `ILIKE` |
| Combine results, duplicates OK | `UNION ALL` |
| Combine results, unique rows | `UNION` |
| Overlap of two results | `INTERSECT` |
| Rows missing from the other result | `EXCEPT` (Oracle: `MINUS`) |
| Label or transform values | `CASE` |

`ALL` / `ANY` at a glance:

| Expression | Means |
|---|---|
| `x > ALL (...)` | bigger than the largest value |
| `x < ALL (...)` | smaller than the smallest value |
| `x > ANY (...)` | bigger than the smallest value |
| `x = ANY (...)` | same as `x IN (...)` |
| `x <> ALL (...)` | same as `x NOT IN (...)` |

Set operator rules: **same number of columns**, compatible types, column names come from the **first** SELECT.

## Three-valued logic

```
 AND     | TRUE    FALSE   UNKNOWN        OR      | TRUE   FALSE    UNKNOWN
 TRUE    | TRUE    FALSE   UNKNOWN        TRUE    | TRUE   TRUE     TRUE
 FALSE   | FALSE   FALSE   FALSE          FALSE   | TRUE   FALSE    UNKNOWN
 UNKNOWN | UNKNOWN FALSE   UNKNOWN        UNKNOWN | TRUE   UNKNOWN  UNKNOWN
```
**FALSE wins in AND, TRUE wins in OR**; otherwise UNKNOWN spreads. `WHERE` keeps a row only when the result is TRUE.

## Traps to remember

- **`= NULL` is never true.** Use `IS NULL` / `IS NOT NULL`.
- **`<>` drops NULL rows** too; use `IS DISTINCT FROM` if NULL should count as "different".
- **`NOT IN` with a NULL in the list returns nothing.** Use `NOT EXISTS`, or filter NULLs out of the subquery.
- **`COUNT(col)` skips NULLs**, `COUNT(*)` counts every row.
- **LIKE case rules differ:** case-sensitive in PostgreSQL, usually not in MySQL, collation-based in SQL Server.
- **`[abc]` brackets in LIKE** work only in SQL Server / MS Access.
- **CASE with no ELSE** returns NULL when nothing matches; only the first true WHEN is used.
- **UNION is slower than UNION ALL** because it removes duplicates; prefer UNION ALL when duplicates do not matter.
- **EXCEPT / INTERSECT treat two NULLs as equal**, but an empty string `''` is not NULL.

### One line to remember
Operators decide **which rows pass** (`AND/OR/NOT`, `IN`, `LIKE`, `BETWEEN`, `IS NULL`, `EXISTS`, `ANY/ALL`), **how results combine** (`UNION`, `INTERSECT`, `EXCEPT`) and **what a value becomes** (`CASE`) — and every one of them treats NULL as UNKNOWN unless you use `IS NULL`.

## Practice questions

**1.** A table `t(x)` has values 1, 2, 3. What does `SELECT x FROM t WHERE x NOT IN (2, NULL);` return, and how do you fix it?
<details><summary>Answer</summary>

It returns **0 rows**. For x = 1: `1 <> 2 AND 1 <> NULL` = `TRUE AND UNKNOWN` = UNKNOWN, so the row is dropped (same for 3; for 2 it is FALSE). Fix: remove the NULL from the list, or use `NOT EXISTS` with a subquery, or `x IS DISTINCT FROM` checks.
</details>

**2.** What is the difference between `UNION` and `UNION ALL`? Which one is faster and why?
<details><summary>Answer</summary>

`UNION` removes duplicate rows; `UNION ALL` keeps them. `UNION ALL` is faster because it does not sort/hash the combined result to find duplicates.
</details>

**3.** Rewrite `salary > ANY (SELECT salary FROM interns)` and `salary > ALL (SELECT salary FROM interns)` using `MIN`/`MAX`.
<details><summary>Answer</summary>

`> ANY` = bigger than the **smallest** value → `salary > (SELECT MIN(salary) FROM interns)`.
`> ALL` = bigger than the **largest** value → `salary > (SELECT MAX(salary) FROM interns)`.
(Small difference: with an empty subquery, `> ALL` is TRUE and `> ANY` is FALSE, while the MIN/MAX versions give NULL → row dropped.)
</details>

**4.** Write a `CASE` that labels orders as `'small'` (< 1000), `'medium'` (1000–4999) and `'large'` (5000+). Does the order of `WHEN`s matter?
<details><summary>Answer</summary>

```sql
SELECT amount,
       CASE WHEN amount >= 5000 THEN 'large'
            WHEN amount >= 1000 THEN 'medium'
            ELSE 'small'
       END AS size
FROM (VALUES (600), (2500), (5400)) AS o(amount);
--  600  | small
--  2500 | medium
--  5400 | large
```
Yes, order matters: the first TRUE `WHEN` wins. If `amount >= 1000` came first, 5400 would be labelled `'medium'`.
</details>
