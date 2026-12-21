# Numeric Functions in SQL
> Part of **SQL Functions** (GeeksforGeeks SQL tutorial, section 8). Notes are in my own words.

**Numeric functions** do maths on numbers. They are used in reports, finance and data analysis.

| Function | Meaning | Example → result |
|---|---|---|
| `ABS(x)` | remove the sign | `abs(-42)` → 42 |
| `CEIL(x)` / `CEILING(x)` | round **up** to an integer | `ceil(4.01)` → 5 |
| `FLOOR(x)` | round **down** to an integer | `floor(4.99)` → 4 |
| `ROUND(x, d)` | round to d decimals | `round(7.4567, 2)` → 7.46 |
| `TRUNCATE(x, d)` (MySQL) / `trunc(x, d)` (PG) | **cut** decimals, no rounding | `trunc(7.4567, 2)` → 7.45 |
| `MOD(a, b)` | remainder | `mod(17, 5)` → 2 |
| `POWER(b, e)` | b to the power e | `power(3, 4)` → 81 |
| `SQRT(x)` | square root | `sqrt(81)` → 9 |
| `EXP(x)` | e to the power x | `exp(1)` → 2.718… |
| `LOG(x)` | logarithm | see note below |
| `RAND()` (MySQL) / `random()` (PG) | random number 0 ≤ r < 1 | changes each run |

```sql
SELECT abs(-42)      AS a,  abs(7.5)     AS b,
       ceil(4.01)    AS c,  ceiling(-4.7) AS d,
       floor(4.99)   AS e,  floor(-4.2)   AS f;
--  a  |  b  | c | d  | e | f
-- ----+-----+---+----+---+----
--  42 | 7.5 | 5 | -4 | 4 | -5
```
Careful with negatives: `ceil(-4.7)` is **-4** (up means towards +∞) and `floor(-4.2)` is **-5**.

```sql
SELECT round(7.4567, 2) AS r2,   round(7.5)  AS r_half,  round(-7.5) AS r_neg,
       round(1234.5, -2) AS to_hundreds,
       trunc(7.4567, 2)  AS cut2,  trunc(-7.9) AS cut_neg;
--   r2  | r_half | r_neg | to_hundreds | cut2 | cut_neg
-- ------+--------+-------+-------------+------+--------
--  7.46 |      8 |    -8 |        1200 | 7.45 |      -7
```
- Negative decimals in `round` round to tens/hundreds. (my addition)
- `trunc` always moves **towards zero**.

```sql
-- no-run
-- MySQL forms
SELECT TRUNCATE(12.98765, 2);   -- 12.98
SELECT RAND();                  -- e.g. 0.53... (changes)
SELECT LOG(100);                -- natural log = 4.605...
SELECT LOG(2, 32);              -- MySQL: LOG(base, x) = 5
```

```sql
SELECT mod(17, 5)  AS m,  17 % 5 AS m_op,  mod(-17, 5) AS m_neg,
       power(3, 4) AS p,  3 ^ 4  AS p_op,
       sqrt(81)    AS sq, cbrt(27) AS cube_root;
--  m | m_op | m_neg | p  | p_op | sq | cube_root
-- ---+------+-------+----+------+----+----------
--  2 |    2 |    -2 | 81 |   81 |  9 |         3
```
`MOD` is often used to check **even/odd**: `mod(n, 2) = 0` means even.

```sql
SELECT exp(1)       AS e,
       ln(exp(2))   AS ln_back,
       ln(10)       AS ln10,
       log(1000)    AS log10,
       log(2, 32)   AS log_base2;
--          e         | ln_back |       ln10        | log10 |     log_base2
-- -------------------+---------+-------------------+-------+--------------------
--  2.718281828459045 |       2 | 2.302585092994046 |     3 | 5.0000000000000000
```
**LOG trap:** in MySQL and SQL Server `LOG(x)` is the **natural** log. In PostgreSQL `log(x)` is **base 10** and `ln(x)` is natural. `log(base, x)` takes the base first in PG and MySQL; SQL Server writes `LOG(x, base)`.

```sql
SELECT setseed(0.42);                                    -- makes random() repeatable in this session
SELECT floor(random() * 6 + 1)::int BETWEEN 1 AND 6 AS dice_roll_ok;
--  dice_roll_ok
-- --------------
--  t
-- random() itself returns a different number every run (0 <= r < 1)
```

**In short:** ceil up, floor down, round nearest, trunc cut; in Postgres `log` = base 10 and `ln` = natural.

---
← [String Functions in SQL](02-string-functions-in-sql.md) | [Section overview](README.md) · [Quick view](notes.md) | [Statistical Functions in SQL](04-statistical-functions-in-sql.md) →
