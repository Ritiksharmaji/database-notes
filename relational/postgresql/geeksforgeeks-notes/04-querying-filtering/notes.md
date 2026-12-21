# Querying and Filtering Data — quick view
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 4. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [How Postgres runs a SELECT (my addition)](01-how-postgres-runs-a-select.md) | Clauses are written in one order but run as FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT. |
| 02 | [SELECT](02-select.md) | Picks columns (or expressions with an alias); `DISTINCT ON` keeps one row per group. |
| 03 | [WHERE Clause](03-where-clause.md) | Keeps only rows where the condition is **TRUE**; FALSE and NULL rows are dropped. |
| 04 | [ORDER BY Clause](04-order-by-clause.md) | The only way to get a guaranteed order; add a tie-breaker and decide where NULLs go. |
| 05 | [GROUP BY Clause](05-group-by-clause.md) | Turns many rows into one row per group; aggregates summarise each group. |
| 06 | [HAVING Clause](06-having-clause.md) | Filters **groups** after grouping, usually with an aggregate. |
| 07 | [LIMIT Clause](07-limit-clause.md) | Returns at most n rows; with OFFSET gives pages; `FETCH FIRST ... WITH TIES` keeps ties. |
| 08 | [IN Operator](08-in-operator.md) | A short OR-list (or subquery); `NOT IN` breaks when the list holds a NULL. |
| 09 | [IS NULL Operator](09-is-null-operator.md) | Test missing values with `IS NULL` / `IS NOT NULL`, never with `=`. |
| 10 | [LIKE Operator](10-like-operator.md) | Pattern match with `%` (any number of chars) and `_` (exactly one); `ILIKE` ignores case. |
| 11 | [NOT LIKE Operator](11-not-like-operator.md) | Removes pattern matches, but also silently drops NULLs. |
| 12 | [BETWEEN Operator](12-between-operator.md) | Inclusive range `>= a AND <= b`; low value must come first. |
| 13 | [Mini project: Cafe orders analysis](13-mini-project-cafe-orders-analysis.md) | Ten business questions on one cafe orders table, using every tool above. |

## Order of evaluation

```
 Written order        Run order
 SELECT ...      (5)  1. FROM      read tables, do joins
 DISTINCT [ON]   (6)  2. WHERE     keep matching ROWS
 FROM ...        (1)  3. GROUP BY  make groups
 WHERE ...       (2)  4. HAVING    keep matching GROUPS
 GROUP BY ...    (3)  5. SELECT    compute columns and aliases
 HAVING ...      (4)  6. DISTINCT
 ORDER BY ...    (7)  7. ORDER BY  (can use aliases)
 LIMIT / OFFSET  (8)  8. LIMIT / OFFSET
```

So: **WHERE** and **HAVING** cannot use a SELECT alias in Postgres; **ORDER BY** can.

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
SELECT col_1, col_2 * 2 AS doubled FROM t;              -- columns, expressions, alias
SELECT DISTINCT col FROM t;                              -- remove duplicate rows
SELECT DISTINCT ON (grp) grp, col FROM t
ORDER BY grp, col;                                       -- first row per grp (ORDER BY starts with grp)

SELECT ... FROM t WHERE a > 5 AND (b = 'x' OR b = 'y');  -- brackets when mixing AND / OR
SELECT ... FROM t ORDER BY a DESC NULLS LAST, id;        -- tie-breaker + NULL placement

SELECT grp, COUNT(*), SUM(x), AVG(x), MIN(x), MAX(x)
FROM t
WHERE x > 0                                              -- filter rows first
GROUP BY grp
HAVING SUM(x) > 1000;                                    -- filter groups (repeat the expression)

SELECT grp, COUNT(*) FILTER (WHERE x > 100) FROM t GROUP BY grp;  -- conditional aggregate

SELECT ... ORDER BY id LIMIT 10 OFFSET 20;               -- page 3 of size 10
SELECT ... ORDER BY price DESC FETCH FIRST 3 ROWS WITH TIES;

WHERE col IN ('a', 'b')        WHERE col = ANY(ARRAY[1, 3])
WHERE col IS NULL              WHERE a IS DISTINCT FROM b   -- NULL-safe <>
WHERE name LIKE 'Ra%'          WHERE name ILIKE 'ra%'       -- % any chars, _ one char
WHERE code LIKE '%\_%'                                      -- a real underscore
WHERE age BETWEEN 18 AND 25                                 -- both ends included
WHERE at >= '2022-12-30' AND at < '2023-01-01'              -- half-open range for timestamps
```

## WHERE vs HAVING, and LIMIT in other databases

| | WHERE | HAVING |
|---|---|---|
| Filters | single **rows** | whole **groups** |
| Runs | **before** GROUP BY | **after** GROUP BY |
| Aggregates allowed? | No | Yes |

| Want | MySQL / Postgres | SQL Server | Standard / Postgres |
|---|---|---|---|
| First 5 rows | `LIMIT 5` | `TOP 5` | `FETCH FIRST 5 ROWS ONLY` |
| Skip 10, take 5 | `LIMIT 5 OFFSET 10` | `OFFSET 10 ROWS FETCH NEXT 5 ROWS ONLY` | same as SQL Server |
| Keep ties | - | `TOP 5 WITH TIES` | `FETCH FIRST 5 ROWS WITH TIES` |

Pagination: page `p` of size `s` is `LIMIT s OFFSET (p - 1) * s`. Deep pages are slow (skipped rows are still read) — use **keyset pagination** (`WHERE id > last_id ORDER BY id LIMIT s`).

## Traps to remember

- **No ORDER BY = no promised order.** Equal sort values can come back in any order; add a tie-breaker (often the primary key).
- **NULL sorts as the biggest value:** last with `ASC`, first with `DESC`. Use `NULLS FIRST` / `NULLS LAST`.
- **`= NULL` matches nothing.** Any comparison with NULL is unknown; use `IS NULL`.
- **`NOT IN` with a NULL in the list returns no rows.** Filter NULLs out of the subquery or use `NOT EXISTS`.
- **LIKE and NOT LIKE both drop NULL rows.** Add `OR col IS NULL` if you need them.
- **The GROUP BY rule:** every SELECT column must be in GROUP BY or inside an aggregate (unless you group by the primary key).
- **No alias in HAVING** in Postgres (MySQL allows it). Repeat the expression.
- **AND binds before OR.** Use brackets.
- **BETWEEN on timestamps:** `'2022-12-31'` is midnight at the start of that day, so later times that day are missed. Use `>= start AND < next_day`.
- **BETWEEN on text:** `'Om'` is greater than `'O'`, so `BETWEEN 'E' AND 'O'` misses it.
- **LIKE is case-sensitive** in Postgres; a leading `%` cannot use a normal B-tree index.
- **Forgot the WHERE on UPDATE/DELETE?** Every row changes. Run risky changes inside `BEGIN` ... `ROLLBACK`/`COMMIT`.

### One line to remember
SELECT reads, WHERE filters rows, GROUP BY + HAVING summarise and filter groups, ORDER BY sorts, LIMIT/FETCH cuts — and NULL quietly breaks `=`, `NOT IN` and `LIKE`.

## Practice questions
**1.** Write a query that lists the 3 most expensive products, including every product that ties with the 3rd price.
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS products CASCADE;
CREATE TABLE products (product_id int PRIMARY KEY, name text, price int);
INSERT INTO products VALUES (1,'Lamp',900),(2,'Desk',4500),(3,'Chair',3000),(4,'Shelf',2500),(5,'Stool',2500),(6,'Mat',300);

SELECT name, price FROM products ORDER BY price DESC FETCH FIRST 3 ROWS WITH TIES;
--  name  | price
-- -------+-------
--  Desk  |  4500
--  Chair |  3000
--  Shelf |  2500
--  Stool |  2500
```
We asked for 3 rows but got 4: Stool ties with the 3rd row (Shelf, 2500), so `WITH TIES` keeps it. `LIMIT 3` would have dropped one of them, and which one is not promised.
</details>

**2.** Why does this query fail in Postgres, and how do you fix it?
`SELECT dept, COUNT(*) AS n FROM staff WHERE n > 2 GROUP BY dept;`
<details><summary>Answer</summary>

Two problems: `WHERE` runs **before** `SELECT`, so the alias `n` does not exist yet, and `WHERE` cannot use an aggregate anyway. A condition on a group count belongs in `HAVING`, written with the full expression:

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, dept text);
INSERT INTO staff VALUES (1,'IT'),(2,'IT'),(3,'IT'),(4,'HR'),(5,'HR');

SELECT dept, COUNT(*) AS n FROM staff GROUP BY dept HAVING COUNT(*) > 2;
--  dept | n
-- ------+---
--  IT   | 3
```
</details>

**3.** A table has `phone` values `'98...'`, `NULL` and `''`. Which rows does each condition return: `phone IS NULL`, `phone = ''`, `phone NOT LIKE '9%'`?
<details><summary>Answer</summary>

- `phone IS NULL` - only the NULL row.
- `phone = ''` - only the empty-string row.
- `phone NOT LIKE '9%'` - only the empty-string row. The NULL row is dropped because `NULL NOT LIKE ...` is NULL, not TRUE.
</details>

**4.** Get the most recent order per customer in Postgres in one simple query. Name the Postgres-only feature you used and its rule.
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, customer text, ordered_on date);
INSERT INTO orders VALUES (1,'Asha','2026-01-05'),(2,'Ravi','2026-01-07'),(3,'Asha','2026-02-01');

SELECT DISTINCT ON (customer) customer, order_id, ordered_on
FROM orders
ORDER BY customer, ordered_on DESC;
--  customer | order_id | ordered_on
-- ----------+----------+------------
--  Asha     |        3 | 2026-02-01
--  Ravi     |        2 | 2026-01-07
```
`DISTINCT ON (customer)` keeps the first row of each customer. Rule: the `ORDER BY` must start with the `DISTINCT ON` columns; the columns after them decide which row is "first".
</details>

