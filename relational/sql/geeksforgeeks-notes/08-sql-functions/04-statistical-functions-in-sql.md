# Statistical Functions in SQL
> Part of **SQL Functions** (GeeksforGeeks SQL tutorial, section 8). Notes are in my own words.

**Statistical functions** summarise a column of numbers: totals, averages, how spread out the values are, and how two columns move together.

| Function | What it gives |
|---|---|
| `AVG(col)` | mean (average) |
| `SUM(col)` | total |
| `COUNT(*)` / `COUNT(col)` | number of rows / number of non-NULL values |
| `MIN(col)` / `MAX(col)` | smallest / largest (also works on dates and text) |
| `VARIANCE(col)` / `VAR_POP` / `VAR_SAMP` | how far values spread from the mean (squared units) |
| `STDDEV(col)` / `STDDEV_POP` / `STDDEV_SAMP` | spread in the **same unit** as the data |
| `PERCENTILE_CONT(p) WITHIN GROUP (ORDER BY col)` | value at percentile p, **interpolated** (0.5 = median) |
| `CORR(a, b)` | correlation, −1 to +1 (strength + direction of a straight-line link) |
| `COVAR_POP(a, b)` | population covariance (do a and b grow together?) |

## Sample table
```sql
DROP TABLE IF EXISTS marks CASCADE;
CREATE TABLE marks (student text, maths int, science int);
INSERT INTO marks VALUES
  ('Asha', 78, 82), ('Ravi', 65, 70), ('Neha', 92, 88),
  ('Karan', 55, 61), ('Meera', NULL, 75), ('Arjun', 80, 79);

SELECT count(*)            AS all_rows,
       count(maths)        AS maths_rows,
       sum(maths)          AS total,
       round(avg(maths),2) AS average,
       min(maths)          AS lowest,
       max(maths)          AS highest
FROM marks;
--  all_rows | maths_rows | total | average | lowest | highest
-- ----------+------------+-------+---------+--------+--------
--         6 |          5 |   370 |   74.00 |     55 |      92
```
`count(*)` counts Meera's row; `count(maths)` skips her NULL. `avg` also ignores the NULL (370 / 5 = 74, not 370 / 6).

## Variance and standard deviation
- **Population** version (`_pop`): divide by **n** — use when you have **all** the data.
- **Sample** version (`_samp`): divide by **n − 1** — use when the rows are a **sample** of a bigger group.
- In Postgres, plain `variance()` and `stddev()` are the **sample** versions. (In MySQL, `VARIANCE()`/`STDDEV()` are the population versions.)

```sql
DROP TABLE IF EXISTS marks CASCADE;
CREATE TABLE marks (student text, maths int, science int);
INSERT INTO marks VALUES
  ('Asha', 78, 82), ('Ravi', 65, 70), ('Neha', 92, 88),
  ('Karan', 55, 61), ('Meera', NULL, 75), ('Arjun', 80, 79);

SELECT round(var_pop(maths), 2)     AS var_pop,
       round(var_samp(maths), 2)    AS var_samp,
       round(variance(maths), 2)    AS variance,
       round(stddev_pop(maths), 2)  AS sd_pop,
       round(stddev(maths), 2)      AS sd_samp
FROM marks;
--  var_pop | var_samp | variance | sd_pop | sd_samp
-- ---------+----------+----------+--------+--------
--   163.60 |   204.50 |   204.50 |  12.79 |   14.30
```
Step by step for `var_pop` (values 78, 65, 92, 55, 80; mean 74):
1. Differences from mean: 4, −9, 18, −19, 6
2. Squares: 16, 81, 324, 361, 36 → sum = 818
3. var_pop = 818 / 5 = **163.6**; var_samp = 818 / 4 = **204.5**
4. sd_pop = √163.6 ≈ **12.79**

## Percentiles and median
```sql
DROP TABLE IF EXISTS marks CASCADE;
CREATE TABLE marks (student text, maths int, science int);
INSERT INTO marks VALUES
  ('Asha', 78, 82), ('Ravi', 65, 70), ('Neha', 92, 88),
  ('Karan', 55, 61), ('Meera', NULL, 75), ('Arjun', 80, 79);

SELECT percentile_cont(0.5)  WITHIN GROUP (ORDER BY maths) AS median,
       percentile_cont(0.25) WITHIN GROUP (ORDER BY maths) AS q1,
       percentile_disc(0.5)  WITHIN GROUP (ORDER BY maths) AS median_disc
FROM marks;
--  median | q1 | median_disc
-- --------+----+------------
--      78 | 65 |          78
```
- `percentile_cont` can return a value **between** two rows (interpolated).
- `percentile_disc` always returns a value that **exists** in the data. (my addition)
- MySQL does not have `PERCENTILE_CONT`; SQL Server needs it as a window function with `OVER()`.

## Correlation and covariance
```sql
DROP TABLE IF EXISTS marks CASCADE;
CREATE TABLE marks (student text, maths int, science int);
INSERT INTO marks VALUES
  ('Asha', 78, 82), ('Ravi', 65, 70), ('Neha', 92, 88),
  ('Karan', 55, 61), ('Meera', NULL, 75), ('Arjun', 80, 79);

SELECT round(corr(maths, science)::numeric, 4)        AS correlation,
       round(covar_pop(maths, science)::numeric, 2)   AS covar_pop,
       round(covar_samp(maths, science)::numeric, 2)  AS covar_samp
FROM marks;
--  correlation | covar_pop | covar_samp
-- -------------+-----------+-----------
--       0.9840 |    119.40 |     149.25
```
- 0.98 is close to +1, so students good at maths are also good at science.
- Rows where **either** value is NULL (Meera) are left out of these two-column functions.

**In short:** `_pop` divides by n, `_samp` by n−1; NULLs are ignored by every aggregate except `count(*)`.

---
← [Numeric Functions in SQL](03-numeric-functions-in-sql.md) | [Section overview](README.md) · [Quick view](notes.md) | [Working With JSON in SQL](05-working-with-json-in-sql.md) →
