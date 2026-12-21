# Built-in Functions — quick view
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 12. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Kinds of built-in functions](01-kinds-of-built-in-functions.md) | Four groups: **aggregate**, **window**, **date/time** and **string** functions. |
| 02 | [AVG()](02-avg.md) | Average of non-NULL values; integer input gives a `numeric` result. |
| 03 | [COUNT()](03-count.md) | `COUNT(*)` counts rows, `COUNT(col)` counts non-NULL values, `COUNT(DISTINCT col)` counts different values. |
| 04 | [MAX()](04-max.md) | Largest value; to get the **whole row** use a subquery, `ORDER BY ... LIMIT 1` or `DISTINCT ON`. |
| 05 | [MIN()](05-min.md) | Smallest value, often per group with `GROUP BY`. |
| 06 | [SUM()](06-sum.md) | Total of non-NULL values; NULL (not 0) when there is nothing to add. |
| 07 | [ROW_NUMBER()](07-row-number.md) | A window function that numbers rows 1, 2, 3 ... without collapsing them. |
| 08 | [CURRENT_DATE](08-current-date.md) | Today's date; add or subtract days for date ranges. |
| 09 | [EXTRACT()](09-extract.md) | Pulls one part (year, month, dow, epoch ...) out of a date or timestamp. |
| 10 | [CONCAT()](10-concat.md) | Joins strings and **ignores NULLs** (unlike `\|\|`). |
| 11 | [FORMAT()](11-format.md) | printf-style text: `%s` string, `%I` identifier, `%L` literal — safe dynamic SQL. |
| 12 | [UPPER()](12-upper.md) | To uppercase; useful for consistent text and case-insensitive compares. |
| 13 | [LOWER()](13-lower.md) | To lowercase; clean data (e.g. emails) at insert time. |
| 14 | [REPLACE()](14-replace.md) | Swaps every exact, case-sensitive match of a substring. |
| 15 | [Aggregate FILTER clause](15-aggregate-filter-clause.md) | `agg(...) FILTER (WHERE ...)` — many conditional counts/sums in one pass. |
| 16 | [string_agg and array_agg](16-string-agg-and-array-agg.md) | Collapse a group into one text list or one Postgres array. |
| 17 | [date_trunc and age()](17-date-trunc-and-age.md) | `date_trunc` rounds a timestamp down to a unit; `age` gives the gap as years/months/days. |
| 18 | [Mini project: coaching-centre fee report](18-mini-project-coaching-centre-fee-report.md) | Every function of the section used on one small fee database. |

## The four groups

| Group | Input | Output | Functions |
|---|---|---|---|
| **Aggregate** | many rows | one value per group | `AVG`, `COUNT`, `MAX`, `MIN`, `SUM`, `string_agg`, `array_agg` |
| **Window** | many rows | one value **per row** (rows kept) | `ROW_NUMBER`, `RANK`, `DENSE_RANK` |
| **Date/time** | dates, timestamps | date, number or interval | `CURRENT_DATE`, `EXTRACT`, `date_trunc`, `age` |
| **String** | text | text | `CONCAT`, `FORMAT`, `UPPER`, `LOWER`, `REPLACE` |

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
SELECT COUNT(*), COUNT(col), COUNT(DISTINCT col),
       SUM(x), COALESCE(SUM(x), 0), AVG(x), MIN(x), MAX(x)
FROM t GROUP BY grp;

SELECT COUNT(*) FILTER (WHERE status = 'cancelled'),
       SUM(amount) FILTER (WHERE status = 'delivered')
FROM orders GROUP BY city;                                  -- conditional aggregates

SELECT string_agg(name, ', ' ORDER BY name), array_agg(name)
FROM t GROUP BY grp;                                        -- list per group

SELECT name, ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC) AS rn
FROM employees;                                             -- number rows per group

SELECT DISTINCT ON (dept) dept, name, salary
FROM employees ORDER BY dept, salary DESC;                  -- top row per group

SELECT CURRENT_DATE, CURRENT_DATE + 7, now(),
       EXTRACT(YEAR FROM ts), EXTRACT(DOW FROM ts),
       date_trunc('month', ts), age(later, earlier);

SELECT CONCAT(a, ' ', b), CONCAT_WS(', ', a, b, c), a || b,
       FORMAT('%s has %s', name, n), FORMAT('SELECT * FROM %I WHERE c = %L', tbl, val),
       UPPER(s), LOWER(s), REPLACE(s, 'from', 'to'),
       regexp_replace(s, 'pat', 'new', 'gi'), translate(s, '-', '.');
```

## Which function when

| Want | Use |
|---|---|
| Number of rows / non-NULL values / different values | `COUNT(*)` / `COUNT(col)` / `COUNT(DISTINCT col)` |
| Several conditional totals in one query | `FILTER (WHERE ...)` (or `SUM(CASE WHEN ...)`) |
| The row that has the max, not just the value | subquery, `ORDER BY ... DESC LIMIT 1`, `DISTINCT ON` |
| Top N per group, removing duplicates, paging | `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)` |
| Ties share a rank | `RANK` (gaps: 1,2,2,4) or `DENSE_RANK` (no gaps: 1,2,2,3) |
| Group by month, keeping the year | `date_trunc('month', ts)` |
| Just the month number | `EXTRACT(MONTH FROM ts)` |
| Someone's age or tenure | `age(later, earlier)` |
| Exact number of days | `date2 - date1` |
| Join text, skip NULLs, add separators | `CONCAT_WS(sep, ...)` |
| Build dynamic SQL safely | `FORMAT` with `%I` and `%L` |
| Pattern or case-insensitive replace | `regexp_replace(..., 'gi')` |

## Traps to remember

- **Aggregates skip NULLs.** `SUM`, `AVG`, `MIN`, `MAX` of no rows (or only NULLs) return **NULL, not 0** — wrap with `COALESCE`.
- **`COUNT(*)` vs `COUNT(col)`:** the first counts all rows, the second skips NULLs.
- **`AVG` of integers is `numeric`** with many decimals — round it yourself.
- **`||` with a NULL gives NULL**; `CONCAT` ignores the NULL.
- **`ROW_NUMBER` on ties is arbitrary** unless you add a tie-breaker column to `ORDER BY`.
- **`EXTRACT(MONTH ...)` mixes years** (Feb 2025 and Feb 2026 both = 2); use `date_trunc` for monthly reports.
- **`REPLACE` is case-sensitive**; `regexp_replace` changes only the first match unless you pass `g`.
- **`CURRENT_DATE` stays the same** for the whole transaction; `clock_timestamp()` is the real clock and changes even during a statement.
- **`FILTER` is Postgres/standard SQL**, not MySQL — there use `CASE` inside the aggregate.

### One line to remember
Aggregates (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, plus `FILTER`, `string_agg`, `array_agg`) squeeze many rows into one value per group, `ROW_NUMBER` numbers rows without squeezing them, date functions (`CURRENT_DATE`, `EXTRACT`, `date_trunc`, `age`) slice time, and string functions (`CONCAT`, `FORMAT`, `UPPER`, `LOWER`, `REPLACE`) shape text.

## Practice questions

**1.** A `marks` column has values 90, 70, NULL, 80. What do `COUNT(*)`, `COUNT(marks)`, `SUM(marks)` and `AVG(marks)` return?

<details><summary>Answer</summary>

`COUNT(*)` = **4** (all rows), `COUNT(marks)` = **3** (NULL skipped), `SUM(marks)` = **240**, `AVG(marks)` = 240 / 3 = **80** (shown as `80.0000000000000000`). The NULL is ignored, not treated as 0.
</details>

**2.** Write a query that returns the **2 highest-paid** employees in **each** department.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (name text, department text, salary int);
INSERT INTO employees VALUES
  ('Asha', 'IT', 70000), ('Ravi', 'IT', 82000), ('Neha', 'IT', 64000),
  ('Karan', 'HR', 50000), ('Divya', 'HR', 55000);

SELECT department, name, salary
FROM (SELECT *, ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS rn
      FROM employees) t
WHERE rn <= 2
ORDER BY department, salary DESC;
--  department | name  | salary
-- ------------+-------+--------
--  HR         | Divya |  55000
--  HR         | Karan |  50000
--  IT         | Ravi  |  82000
--  IT         | Asha  |  70000
```
`WHERE rn <= 2` must be in the outer query, because window functions are computed after `WHERE`.
</details>

**3.** What is the result of each: `CONCAT('A', NULL, 'B')`, `'A' || NULL || 'B'`, `CONCAT_WS('-', 'A', NULL, 'B')`?

<details><summary>Answer</summary>

`'AB'`, `NULL`, `'A-B'`. `CONCAT` and `CONCAT_WS` skip NULLs; `||` returns NULL if any part is NULL.
</details>

**4.** You need total sales per month across two years. Why is `GROUP BY EXTRACT(MONTH FROM sold_at)` wrong, and what should you use?

<details><summary>Answer</summary>

`EXTRACT(MONTH ...)` returns only 1–12, so January 2025 and January 2026 fall into the **same** group. Use `GROUP BY date_trunc('month', sold_at)` (keeps the year), or group by both `EXTRACT(YEAR ...)` and `EXTRACT(MONTH ...)`.
</details>
