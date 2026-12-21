# HAVING Clause
> Part of **Querying and Filtering Data** (GeeksforGeeks PostgreSQL tutorial, section 4). Notes are in my own words.

**HAVING** filters **groups** after `GROUP BY` has made them. Its condition usually uses an **aggregate** (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`).

Key points:
- Filters grouped records using aggregate conditions.
- Works with `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`.

## Syntax
```sql
-- no-run
SELECT column_1, aggregate_function(column_2)
FROM   table_name
GROUP BY column_1
HAVING condition_on_aggregate;
```
- `column_1` - the column used to group.
- `aggregate_function()` - COUNT, SUM, AVG, MIN or MAX.
- `table_name` - the table.
- `GROUP BY` - joins rows with equal values into groups.
- `HAVING` - keeps only the groups that pass the condition.

## WHERE vs HAVING
| | WHERE | HAVING |
|---|---|---|
| Filters | single **rows** | whole **groups** |
| Runs | **before** GROUP BY | **after** GROUP BY |
| Can use aggregates? | No | Yes |
| Works without GROUP BY? | Yes | Yes, but then the whole table is one group |

```
rows --WHERE--> fewer rows --GROUP BY--> groups --HAVING--> fewer groups
```

## Examples
```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (sale_id int PRIMARY KEY, region text, sales_person text, amount int);
INSERT INTO sales VALUES
  (1, 'North', 'Asha', 1200), (2, 'South', 'Ravi', 300), (3, 'North', 'Karan', 1100),
  (4, 'East',  'Neha',  700), (5, 'South', 'Ravi', 500), (6, 'North', 'Asha',   250),
  (7, 'East',  'Neha',  600), (8, 'South', 'Diya', 800);

-- Example 1: HAVING with COUNT - people with more than one sale
SELECT sales_person, COUNT(*) AS sale_count
FROM sales
GROUP BY sales_person
HAVING COUNT(*) > 1
ORDER BY sales_person;
--  sales_person | sale_count
-- --------------+------------
--  Asha         |          2
--  Neha         |          2
--  Ravi         |          2

-- Example 2: HAVING with SUM - total above 1000
SELECT sales_person, SUM(amount) AS total
FROM sales
GROUP BY sales_person
HAVING SUM(amount) > 1000
ORDER BY sales_person;
--  sales_person | total
-- --------------+-------
--  Asha         |  1450
--  Karan        |  1100
--  Neha         |  1300

-- Example 3: HAVING with AVG - average sale above 500
SELECT sales_person, ROUND(AVG(amount), 2) AS avg_sale
FROM sales
GROUP BY sales_person
HAVING AVG(amount) > 500
ORDER BY sales_person;
--  sales_person | avg_sale
-- --------------+----------
--  Asha         |   725.00
--  Diya         |   800.00
--  Karan        |  1100.00
--  Neha         |   650.00

-- Example 4: WHERE + HAVING - ignore small sales (<= 300) first, then keep totals above 800
SELECT sales_person, SUM(amount) AS total
FROM sales
WHERE amount > 300               -- row filter: drops Ravi's 300 and Asha's 250
GROUP BY sales_person
HAVING SUM(amount) > 800         -- group filter
ORDER BY sales_person;
--  sales_person | total
-- --------------+-------
--  Asha         |  1200
--  Karan        |  1100
--  Neha         |  1300

-- Example 5: two conditions in HAVING - at least 2 sales AND total above 1000
SELECT sales_person, COUNT(*) AS sale_count, SUM(amount) AS total
FROM sales
GROUP BY sales_person
HAVING COUNT(*) >= 2 AND SUM(amount) > 1000
ORDER BY sales_person;
--  sales_person | sale_count | total
-- --------------+------------+-------
--  Asha         |          2 |  1450
--  Neha         |          2 |  1300
```
Example 3 vs Example 2: Diya (one sale of 800) passes "average > 500" but not "total > 1000". The aggregate you choose changes the answer.

## Postgres note: no alias in HAVING (my addition)
MySQL lets you write `HAVING total > 1000` using the SELECT alias. Postgres does not, because HAVING runs before SELECT. Repeat the expression instead.
```sql
-- no-run
SELECT sales_person, SUM(amount) AS total FROM sales GROUP BY sales_person HAVING total > 1000;
-- ERROR:  column "total" does not exist
```

One line to remember: WHERE filters rows before grouping, HAVING filters groups after grouping.

---
← [GROUP BY Clause](05-group-by-clause.md) | [Section overview](README.md) · [Quick view](notes.md) | [LIMIT Clause](07-limit-clause.md) →
