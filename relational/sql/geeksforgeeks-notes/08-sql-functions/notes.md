# SQL Functions
> Source topics: GeeksforGeeks SQL tutorial, section 8. Notes are in my own words.

All runnable examples are **PostgreSQL 17**. When the source uses MySQL, SQL Server or Oracle syntax, I show that form in a `-- no-run` block and give the Postgres version next to it.

## ===== Date Functions in SQL =====
**Date functions** are built-in functions that work on `DATE`, `TIME` and `TIMESTAMP` values. We use them to:
- **pull out a part** of a date (year, month, day),
- **format** a date for display ("Sunday, 15 March 2026"),
- **do math** on dates (add 30 days, find days between two dates) — useful for deadlines, schedules and trends.

### The functions on the page (MySQL names)
The page teaches MySQL function names. Here they are with the Postgres way to do the same thing.

| MySQL function | What it does | PostgreSQL equivalent |
|---|---|---|
| `NOW()` | current date + time | `now()` or `current_timestamp` |
| `CURDATE()` | today's date only | `current_date` |
| `CURTIME()` | current time only | `current_time` / `localtime` |
| `DATE(expr)` | take only the date part of a datetime | `expr::date` |
| `EXTRACT(unit FROM d)` | one part (YEAR, MONTH, DAY…) | `EXTRACT(unit FROM d)` (same, standard SQL) |
| `DATE_ADD(d, INTERVAL n unit)` | add an interval | `d + INTERVAL 'n unit'` |
| `DATE_SUB(d, INTERVAL n unit)` | subtract an interval | `d - INTERVAL 'n unit'` |
| `DATEDIFF(d1, d2)` | days between two dates (d1 − d2) | `d1 - d2` (date minus date = integer days) |
| `DATE_FORMAT(d, '%W %M %Y')` | format with a pattern | `to_char(d, 'Day Month YYYY')` |
| `ADDDATE(d, n)` | add n days (short form of DATE_ADD) | `d + n` |
| `ADDTIME(t, '02:15:00')` | add a time amount to a time/datetime | `t + INTERVAL '2 hours 15 minutes'` |

```sql
-- no-run
-- MySQL forms from the page (do not run in Postgres)
SELECT NOW(), CURDATE(), CURTIME();
SELECT DATE('2026-03-15 14:45:30');
SELECT DATE_ADD('2026-03-15', INTERVAL 1 MONTH), DATE_SUB('2026-03-15', INTERVAL 2 YEAR);
SELECT DATEDIFF('2026-03-15', '2026-01-01');          -- 73
SELECT DATE_FORMAT('2026-03-15', '%W, %d %M %Y');      -- Sunday, 15 March 2026
SELECT ADDDATE('2026-03-15', 10), ADDTIME('10:30:00', '02:15:00');
```

#### 1. Current date and time
`now()` changes every time you run it, so the output below is just described.

```sql
SELECT now()          AS right_now,     -- current date + time + time zone (timestamptz)
       current_date   AS today,         -- current date only
       current_time   AS time_with_tz,  -- current time with time zone
       localtime      AS time_only;     -- current time without time zone
-- result: one row with the current values (they change on every run)
```

#### 2. DATE() → cast to date / time
```sql
SELECT (TIMESTAMP '2026-03-15 14:45:30')::date AS only_date,
       (TIMESTAMP '2026-03-15 14:45:30')::time AS only_time;
--  only_date  | only_time
-- ------------+----------
--  2026-03-15 | 14:45:30
```

#### 3. EXTRACT() — one part of a date
```sql
SELECT EXTRACT(YEAR  FROM DATE '2026-03-15') AS y,
       EXTRACT(MONTH FROM DATE '2026-03-15') AS m,
       EXTRACT(DAY   FROM DATE '2026-03-15') AS d,
       EXTRACT(DOW   FROM DATE '2026-03-15') AS weekday;   -- 0 = Sunday
--   y   | m | d  | weekday
-- ------+---+----+--------
--  2026 | 3 | 15 |       0
```

#### 4. DATE_ADD / DATE_SUB / ADDDATE → `+` and `-` with INTERVAL
```sql
SELECT DATE '2026-03-15' + 10                    AS plus_10_days,   -- date + integer = date
       DATE '2026-03-15' + INTERVAL '1 month'    AS plus_1_month,
       DATE '2026-01-31' + INTERVAL '1 month'    AS jan31_plus_month,
       DATE '2026-03-15' - INTERVAL '2 years'    AS minus_2_years;
--  plus_10_days |    plus_1_month     |  jan31_plus_month   |    minus_2_years
-- --------------+---------------------+---------------------+---------------------
--  2026-03-25   | 2026-04-15 00:00:00 | 2026-02-28 00:00:00 | 2024-03-15 00:00:00
```
- `date + integer` stays a **date**.
- `date + interval` becomes a **timestamp** (so you see `00:00:00`).
- Adding a month to 31 January gives **28 February** — Postgres clips to the last valid day. (my addition)

#### 5. DATEDIFF → date minus date
```sql
SELECT DATE '2026-03-15' - DATE '2026-01-01'        AS days_between,
       age(DATE '2026-03-15', DATE '2024-01-10')    AS human_age;
--  days_between |       human_age
-- --------------+-----------------------
--            73 | 2 years 2 mons 5 days
```
`age()` gives years/months/days, which is nice for "how old" questions. (my addition)

#### 6. DATE_FORMAT → to_char
```sql
SELECT to_char(DATE '2026-03-15', 'FMDay, DD FMMonth YYYY') AS long_form,
       to_char(DATE '2026-03-15', 'DD/MM/YY')               AS short_form,
       to_char(DATE '2026-03-15', 'Mon YYYY')               AS month_year;
--        long_form       | short_form | month_year
-- -----------------------+------------+-----------
--  Sunday, 15 March 2026 | 15/03/26   | Mar 2026
```
`FM` ("fill mode") removes the padding spaces. Without it, `Day` is padded to 9 characters (`Sunday   `).

| MySQL `DATE_FORMAT` code | PostgreSQL `to_char` code | Example |
|---|---|---|
| `%Y` | `YYYY` | 2026 |
| `%y` | `YY` | 26 |
| `%m` | `MM` | 03 |
| `%d` | `DD` | 15 |
| `%M` | `FMMonth` | March |
| `%b` | `Mon` | Mar |
| `%W` | `FMDay` | Sunday |
| `%H:%i:%s` | `HH24:MI:SS` | 14:45:30 |

#### 7. ADDTIME → time + interval
```sql
SELECT TIME '10:30:00' + INTERVAL '2 hours 15 minutes'          AS new_time,
       TIMESTAMP '2026-03-15 23:00' + INTERVAL '90 minutes'     AS crosses_midnight;
--  new_time |  crosses_midnight
-- ----------+---------------------
--  12:45:00 | 2026-03-16 00:30:00
```

#### 8. Using date functions on a table
```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (sale_id int PRIMARY KEY, item text, sale_date date);
INSERT INTO sales VALUES
  (1, 'Pen',      '2026-01-28'),
  (2, 'Notebook', '2026-02-03'),
  (3, 'Bag',      '2026-02-17'),
  (4, 'Bottle',   '2026-03-15');

SELECT item,
       sale_date,
       to_char(sale_date, 'FMDay')            AS weekday,
       EXTRACT(MONTH FROM sale_date)          AS month_no,
       sale_date + 30                         AS return_deadline,
       DATE '2026-03-31' - sale_date          AS days_until_quarter_end
FROM sales
ORDER BY sale_date;
--    item   | sale_date  |  weekday  | month_no | return_deadline | days_until_quarter_end
-- ----------+------------+-----------+----------+-----------------+------------------------
--  Pen      | 2026-01-28 | Wednesday |        1 | 2026-02-27      |                     62
--  Notebook | 2026-02-03 | Tuesday   |        2 | 2026-03-05      |                     56
--  Bag      | 2026-02-17 | Tuesday   |        2 | 2026-03-19      |                     42
--  Bottle   | 2026-03-15 | Sunday    |        3 | 2026-04-14      |                     16
```

#### date_trunc — group by month (my addition)
```sql
SELECT date_trunc('month', TIMESTAMP '2026-03-15 14:45') AS month_start,
       EXTRACT(QUARTER FROM DATE '2026-03-15')          AS quarter;
--      month_start     | quarter
-- ---------------------+--------
--  2026-03-01 00:00:00 |       1
```

### Same thing in MySQL / SQL Server / PostgreSQL
| Task | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| now | `NOW()` | `GETDATE()` | `now()` |
| today | `CURDATE()` | `CAST(GETDATE() AS date)` | `current_date` |
| add 7 days | `DATE_ADD(d, INTERVAL 7 DAY)` | `DATEADD(day, 7, d)` | `d + 7` |
| days between | `DATEDIFF(d2, d1)` | `DATEDIFF(day, d1, d2)` | `d2 - d1` |
| format | `DATE_FORMAT(d, '%d/%m/%Y')` | `FORMAT(d, 'dd/MM/yyyy')` | `to_char(d, 'DD/MM/YYYY')` |

**In short:** in Postgres, date math is just `+` and `-`; use `EXTRACT` for parts and `to_char` for display.

## ===== String Functions in SQL =====
**String functions** clean, format, compare and cut text inside a query. The page splits them into **basic** and **advanced** ones.

### Basic string functions

#### CONCAT — join strings
```sql
SELECT concat('Asha', ' ', 'Rao')        AS with_concat,
       'Asha' || ' ' || 'Rao'           AS with_pipes,
       concat('x', NULL, 'y')           AS concat_skips_null,
       ('x' || NULL || 'y') IS NULL     AS pipes_give_null;
--  with_concat | with_pipes | concat_skips_null | pipes_give_null
-- -------------+------------+-------------------+----------------
--  Asha Rao    | Asha Rao   | xy                | t
```
Trap (my addition): `concat()` **ignores NULL**, but `||` with a NULL gives **NULL**.

#### CHAR_LENGTH / CHARACTER_LENGTH / LENGTH — number of characters
```sql
SELECT char_length('Neha')       AS a,
       length('Neha')            AS b,
       character_length('naïve') AS chars,
       octet_length('naïve')     AS bytes;
--  a | b | chars | bytes
-- ---+---+-------+------
--  4 | 4 |     5 |     6
```
In Postgres all three count **characters**. `octet_length` counts **bytes** (ï takes 2 bytes in UTF-8). In MySQL, `LENGTH()` counts bytes — a common surprise. (my addition)

#### UPPER / LOWER
```sql
SELECT upper('ravi kumar')   AS up,
       lower('RAVI Kumar')   AS low,
       initcap('ravi kumar') AS title_case;   -- initcap is Postgres-only (my addition)
--      up     |    low     | title_case
-- ------------+------------+-----------
--  RAVI KUMAR | ravi kumar | Ravi Kumar
```

#### REPLACE — swap every match
```sql
SELECT replace('2026-03-15', '-', '/') AS slashed;
--   slashed
-- ------------
--  2026/03/15
```

#### SUBSTRING / SUBSTR — part of a string
Positions start at **1**, not 0.
```sql
SELECT substring('Database' FROM 1 FOR 4) AS a,
       substr('Database', 5)              AS b,   -- from position 5 to the end
       substring('Database', 5, 2)        AS c;
--   a   |  b   | c
-- ------+------+----
--  Data | base | ba
```

#### LEFT / RIGHT — n characters from one end
```sql
SELECT left('Karan Mehta', 5) AS first5, right('Karan Mehta', 5) AS last5;
--  first5 | last5
-- --------+------
--  Karan  | Mehta
```

#### INSTR → strpos / position
MySQL `INSTR(str, sub)` gives the 1-based position of the first match, 0 if none. Postgres uses `strpos` or `position`.
```sql
SELECT strpos('karan@mail.com', '@')        AS at_pos,
       position('@' IN 'karan@mail.com')    AS same_thing,
       strpos('karan', 'z')                 AS not_found;
--  at_pos | same_thing | not_found
-- --------+------------+----------
--       6 |          6 |         0
```

#### TRIM — remove spaces or chosen characters from both ends
```sql
SELECT '[' || trim('   hi   ') || ']'      AS both_spaces,
       trim(BOTH '*' FROM '**sale**')       AS stars,
       trim(LEADING '0' FROM '000450')      AS no_lead_zero,
       trim(TRAILING '.' FROM 'end...')     AS no_dots;
--  both_spaces | stars | no_lead_zero | no_dots
-- -------------+-------+--------------+--------
--  [hi]        | sale  | 450          | end
```

#### REVERSE
```sql
SELECT reverse('level') AS palindrome, reverse('Ravi') AS backwards;
--  palindrome | backwards
-- ------------+----------
--  level      | ivaR
```

#### RTRIM — right side only (full topic below)

#### SPACE(n) → repeat(' ', n)
Postgres has no `SPACE()`; use `repeat`.
```sql
SELECT '[' || repeat(' ', 3) || ']' AS three_spaces;
--  three_spaces
-- --------------
--  [   ]
```

### Advanced string functions

#### ASCII — code of a character
```sql
SELECT ascii('A') AS upper_a, ascii('a') AS lower_a, chr(66) AS back_to_char;
--  upper_a | lower_a | back_to_char
-- ---------+---------+-------------
--       65 |      97 | B
```

#### CONCAT_WS — join with a separator ("with separator")
It also **skips NULLs**, so you don't get double commas.
```sql
SELECT concat_ws(', ', 'Pune', NULL, 'Maharashtra', 'India') AS address;
--          address
-- --------------------------
--  Pune, Maharashtra, India
```

#### FORMAT (number formatting) → to_char
In SQL Server `FORMAT(1234567.891, 'N2')` gives `1,234,567.89`. In Postgres, `format()` is a **printf-style** function, so for numbers use `to_char`.
```sql
-- no-run
-- SQL Server
SELECT FORMAT(1234567.891, 'N2');   -- 1,234,567.89
```
```sql
SELECT to_char(1234567.891, 'FM9,999,999.00') AS money_style,
       to_char(5, 'FM000')                      AS zero_padded,
       format('%s scored %s', 'Asha', 91)       AS printf_style;   -- (my addition)
--  money_style  | zero_padded |   printf_style
-- --------------+-------------+-----------------
--  1,234,567.89 | 005         | Asha scored 91
```

#### LOCATE — find with a start position
MySQL `LOCATE(sub, str, start)` starts searching from `start`. Postgres has no start argument, so we search in a `substr` and add the offset back.
```sql
-- no-run
-- MySQL
SELECT LOCATE('-', 'a-b-c-d', 3);   -- 4  (second dash)
```
```sql
SELECT strpos(substr('a-b-c-d', 3), '-') + 2 AS second_dash;
--  second_dash
-- -------------
--            4
```

#### LPAD / RPAD — pad to a fixed length
```sql
SELECT lpad('42', 5, '0')   AS invoice_no,
       rpad('Asha', 8, '.') AS dotted,
       lpad('Ravi', 2)      AS cut_when_too_long;
--  invoice_no |  dotted  | cut_when_too_long
-- ------------+----------+------------------
--  00042      | Asha.... | Ra
```
If the string is already longer than the length, it is **cut**.

#### POSITION — standard SQL form
`position(sub IN str)` — shown above with INSTR.

#### REPEAT
```sql
SELECT repeat('ab', 3) AS repeated;
--  repeated
-- ----------
--  ababab
```

#### STRCMP — compare two strings
MySQL `STRCMP(a, b)` returns **0** if equal, **-1** if a sorts first, **1** if a sorts after. Postgres has no STRCMP; compare with `<`, `=`, `>` or write a CASE.
```sql
-- no-run
-- MySQL
SELECT STRCMP('apple', 'banana');   -- -1
```
```sql
SELECT CASE WHEN 'apple' < 'banana' THEN -1
            WHEN 'apple' > 'banana' THEN  1
            ELSE 0 END                  AS strcmp_style,
       'Apple' = 'apple'                AS case_sensitive_equal;
--  strcmp_style | case_sensitive_equal
-- --------------+---------------------
--            -1 | f
```
Note: Postgres compares text **case-sensitively** by default. MySQL (default collation) does not. (my addition)

### Same thing in MySQL / SQL Server / PostgreSQL
| Task | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| join | `CONCAT(a,b)` | `CONCAT(a,b)` / `a + b` | `concat(a,b)` / `a \|\| b` |
| length | `CHAR_LENGTH(s)` | `LEN(s)` | `length(s)` |
| find | `INSTR(s, x)` | `CHARINDEX(x, s)` | `strpos(s, x)` |
| spaces | `SPACE(n)` | `SPACE(n)` | `repeat(' ', n)` |
| compare | `STRCMP(a,b)` | — | `a < b` / CASE |

**In short:** Postgres has almost all of them; the missing ones (SPACE, STRCMP, INSTR, LOCATE) are one-liners with `repeat`, `strpos` and `substr`.

## ===== Numeric Functions in SQL =====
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

## ===== Statistical Functions in SQL =====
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

### Sample table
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

### Variance and standard deviation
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

### Percentiles and median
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

### Correlation and covariance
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

## ===== Working With JSON in SQL =====
**JSON** is a light text format for sending and storing data (very common in web and mobile apps). Databases now let you keep JSON in a column and query inside it.

### How SQL Server stores JSON (the page's dialect)
- SQL Server has **no special JSON type** (before 2025): JSON lives in an **NVARCHAR** column, usually `NVARCHAR(MAX)` (up to 2 GB).
- It is handled as **plain text** that built-in functions can parse.
- It works together with normal tables, **OLTP**, **temporal** tables and **columnstore** indexes.
- On the client side JSON is just a **JavaScript object**.
- JSON functions are available from **SQL Server 2016**.
- Useful when moving data from NoSQL stores (like MongoDB) into SQL Server.

**Postgres is different:** it has real types — `json` (keeps the text as typed) and **`jsonb`** (binary, parsed, can be indexed). Use `jsonb` almost always. (my addition)

```sql
SELECT '{"b":1, "a":2, "a":3}'::json  AS as_json,
       '{"b":1, "a":2, "a":3}'::jsonb AS as_jsonb;
--          as_json        |     as_jsonb
-- ------------------------+------------------
--  {"b":1, "a":2, "a":3}  | {"a": 3, "b": 1}
```
`jsonb` removes duplicate keys (last one wins) and reorders keys.

### JSON path basics
| Path | Meaning |
|---|---|
| `$` | the whole document |
| `$.name` | the `name` property |
| `$.skills[0]` | first array element (0-based) |
| `$.address.city` | nested property |

### SQL Server JSON functions (no-run)
```sql
-- no-run
-- SQL Server (T-SQL)
CREATE TABLE students (
  id   INT IDENTITY NOT NULL PRIMARY KEY,
  info NVARCHAR(MAX)
);

SELECT ISJSON('{"a":1}');                                  -- 1 = valid, 0 = not valid
SELECT JSON_VALUE(info, '$.address.city') FROM students;   -- one scalar value
SELECT JSON_QUERY(info, '$.skills')       FROM students;   -- an object or array
UPDATE students SET info = JSON_MODIFY(info, '$.address.city', 'Mumbai') WHERE id = 2;

SELECT id, name FROM students FOR JSON AUTO;               -- rows -> JSON (auto nesting)
SELECT id AS 'student.id', name AS 'student.name'
FROM students FOR JSON PATH, ROOT('students');             -- you control the shape

-- import a JSON file, check it, then split it into rows
DECLARE @j NVARCHAR(MAX);
SELECT @j = BulkColumn FROM OPENROWSET(BULK 'C:\data\students.json', SINGLE_CLOB) AS f;
IF ISJSON(@j) = 1
  SELECT * FROM OPENJSON(@j) WITH (name VARCHAR(100) '$.name', age INT '$.age');
```
- `FOR JSON AUTO` builds nesting from the tables in the query; `FOR JSON PATH` lets you choose the shape with dotted aliases.
- `OPENROWSET(BULK ..., SINGLE_CLOB)` reads a file as one text value (`SINGLE_NCLOB` = Unicode text, `SINGLE_BLOB` = binary). It is OPENROWSET that **reads the file**; OPENJSON then **parses** it.
- `OPENJSON` without `WITH` returns `key`, `value`, `type` columns. Type codes: **1** string, **2** number, **3** boolean, **4** array, **5** object (0 = null). By default it only looks at the **top level**.
- `JSON_MODIFY` can **update, insert or delete** (set to NULL) one value without rewriting the document yourself.

**Azure SQL Database** has the same native JSON support (`JSON_VALUE`, `JSON_QUERY`, `JSON_MODIFY`, `OPENJSON`). Benefits listed: simpler handling (no extra parsing layer), easy query/update with built-ins, faster than doing string work yourself, and mixing relational with semi-structured data.

### The same ideas in PostgreSQL
| SQL Server | PostgreSQL |
|---|---|
| `ISJSON(x)` | `x IS JSON` / `pg_input_is_valid(x, 'jsonb')` |
| `JSON_VALUE(j, '$.a')` | `j->>'a'` or `JSON_VALUE(j, '$.a')` (PG 17) |
| `JSON_QUERY(j, '$.a')` | `j->'a'` or `JSON_QUERY(j, '$.a')` (PG 17) |
| `JSON_MODIFY(j, '$.a', v)` | `jsonb_set(j, '{a}', v)` |
| `FOR JSON` | `jsonb_agg`, `jsonb_build_object`, `row_to_json` |
| `OPENJSON(j) WITH (...)` | `jsonb_to_recordset` / `JSON_TABLE` (PG 17) |

#### Operators: `->`, `->>`, `#>>`
```sql
DROP TABLE IF EXISTS student_profiles CASCADE;
CREATE TABLE student_profiles (id int PRIMARY KEY, info jsonb);
INSERT INTO student_profiles VALUES
 (1, '{"name":"Asha","age":21,"skills":["SQL","Java"],"address":{"city":"Pune","pin":"411001"}}'),
 (2, '{"name":"Ravi","age":23,"skills":["Python"],"address":{"city":"Delhi","pin":"110001"}}'),
 (3, '{"name":"Neha","age":22,"skills":["SQL","React","Go"],"address":{"city":"Pune","pin":"411045"}}');

SELECT id,
       info->'name'              AS as_json,     -- -> returns jsonb
       info->>'name'             AS as_text,     -- ->> returns text
       info->'address'->>'city'  AS city,
       info#>>'{address,pin}'    AS pin,         -- path in one go
       info->'skills'->>0        AS first_skill
FROM student_profiles ORDER BY id;
--  id | as_json | as_text | city  |  pin   | first_skill
-- ----+---------+---------+-------+--------+------------
--   1 | "Asha"  | Asha    | Pune  | 411001 | SQL
--   2 | "Ravi"  | Ravi    | Delhi | 110001 | Python
--   3 | "Neha"  | Neha    | Pune  | 411045 | SQL
```

#### Filtering: `@>` (contains) and `?` (key exists)
```sql
DROP TABLE IF EXISTS student_profiles CASCADE;
CREATE TABLE student_profiles (id int PRIMARY KEY, info jsonb);
INSERT INTO student_profiles VALUES
 (1, '{"name":"Asha","age":21,"skills":["SQL","Java"],"address":{"city":"Pune","pin":"411001"}}'),
 (2, '{"name":"Ravi","age":23,"skills":["Python"],"address":{"city":"Delhi","pin":"110001"}}'),
 (3, '{"name":"Neha","age":22,"skills":["SQL","React","Go"],"address":{"city":"Pune","pin":"411045"}}');

-- who knows SQL?
SELECT info->>'name' AS knows_sql
FROM student_profiles
WHERE info @> '{"skills":["SQL"]}'
ORDER BY 1;
--  knows_sql
-- -----------
--  Asha
--  Neha

-- older than 21 (cast text to int first)
SELECT info->>'name' AS older
FROM student_profiles
WHERE info ? 'age' AND (info->>'age')::int > 21
ORDER BY 1;
--  older
-- -------
--  Neha
--  Ravi
```

#### Arrays to rows: `jsonb_array_elements`
```sql
DROP TABLE IF EXISTS student_profiles CASCADE;
CREATE TABLE student_profiles (id int PRIMARY KEY, info jsonb);
INSERT INTO student_profiles VALUES
 (1, '{"name":"Asha","skills":["SQL","Java"]}'),
 (2, '{"name":"Ravi","skills":["Python"]}');

SELECT p.info->>'name' AS name, s.skill
FROM student_profiles p,
     jsonb_array_elements(p.info->'skills') AS s(skill)
ORDER BY 1, 2;
--  name |  skill
-- ------+----------
--  Asha | "Java"
--  Asha | "SQL"
--  Ravi | "Python"
```
Use `jsonb_array_elements_text` if you want plain text without quotes.

#### Building JSON (like FOR JSON)
```sql
DROP TABLE IF EXISTS student_profiles CASCADE;
CREATE TABLE student_profiles (id int PRIMARY KEY, info jsonb);
INSERT INTO student_profiles VALUES
 (1, '{"name":"Asha"}'), (2, '{"name":"Ravi"}'), (3, '{"name":"Neha"}');

SELECT jsonb_build_object('id', 7, 'name', 'Karan',
                          'tags', jsonb_build_array('new', 'sql')) AS one_object;
--                     one_object
-- ----------------------------------------------------
--  {"id": 7, "name": "Karan", "tags": ["new", "sql"]}

SELECT jsonb_agg(jsonb_build_object('id', id, 'name', info->>'name') ORDER BY id) AS all_rows
FROM student_profiles;
--                                      all_rows
-- -----------------------------------------------------------------------------------
--  [{"id": 1, "name": "Asha"}, {"id": 2, "name": "Ravi"}, {"id": 3, "name": "Neha"}]
```

#### Changing JSON (like JSON_MODIFY)
```sql
DROP TABLE IF EXISTS student_profiles CASCADE;
CREATE TABLE student_profiles (id int PRIMARY KEY, info jsonb);
INSERT INTO student_profiles VALUES
 (1, '{"name":"Asha","age":21}'),
 (2, '{"name":"Ravi","address":{"city":"Delhi"}}'),
 (3, '{"name":"Neha"}');

UPDATE student_profiles SET info = jsonb_set(info, '{address,city}', '"Mumbai"') WHERE id = 2; -- update
UPDATE student_profiles SET info = info || '{"verified": true}' WHERE id = 3;                  -- insert key
UPDATE student_profiles SET info = info - 'age' WHERE id = 1;                                  -- delete key

SELECT id, info FROM student_profiles ORDER BY id;
--  id |                     info
-- ----+----------------------------------------------
--   1 | {"name": "Asha"}
--   2 | {"name": "Ravi", "address": {"city": "Mumbai"}}
--   3 | {"name": "Neha", "verified": true}
```

#### Validating and parsing (like ISJSON / OPENJSON)
```sql
SELECT '{"a":1}' IS JSON         AS valid,
       '{a:1}'   IS JSON         AS invalid,
       '[1,2]'   IS JSON ARRAY   AS is_array;
--  valid | invalid | is_array
-- -------+---------+---------
--  t     | f       | t

SELECT * FROM jsonb_to_recordset('[{"name":"Asha","age":21},{"name":"Ravi","age":23}]')
         AS x(name text, age int);
--  name | age
-- ------+-----
--  Asha |  21
--  Ravi |  23

SELECT key, jsonb_typeof(value) AS kind
FROM jsonb_each('{"name":"Asha","age":21,"ok":true,"skills":["SQL"],"addr":{"c":"Pune"}}')
ORDER BY key;
--   key   |  kind
-- --------+---------
--  addr   | object
--  age    | number
--  name   | string
--  ok     | boolean
--  skills | array
```

#### SQL/JSON standard functions in PostgreSQL 17 (my addition)
PG 17 added the same names SQL Server uses, so the page's style works here too.
```sql
SELECT JSON_VALUE(j, '$.name')          AS name,
       JSON_VALUE(j, '$.skills[1]')     AS second_skill,
       JSON_QUERY(j, '$.address')       AS address,
       JSON_EXISTS(j, '$.age')          AS has_age
FROM (SELECT '{"name":"Asha","age":21,"skills":["SQL","Java"],"address":{"city":"Pune"}}'::jsonb AS j) t;
--  name | second_skill |     address      | has_age
-- ------+--------------+------------------+--------
--  Asha | Java         | {"city": "Pune"} | t

SELECT jt.*
FROM JSON_TABLE('[{"name":"Asha","age":21},{"name":"Ravi","age":23}]'::jsonb, '$[*]'
       COLUMNS (name text PATH '$.name', age int PATH '$.age')) AS jt;
--  name | age
-- ------+-----
--  Asha |  21
--  Ravi |  23
```

**In short:** `->` gives JSON, `->>` gives text, `@>` tests "contains", `jsonb_set` edits, `jsonb_array_elements` turns an array into rows.

## ===== Data Type Conversion in SQL =====
**Data type conversion** means changing a value from one type to another (number ↔ text ↔ date) so an operation can work, or so it is shown the way you want.

Two kinds:
| Kind | Who does it | Example |
|---|---|---|
| **Implicit** | the database, automatically, when the types are compatible | `10 + 5.5` → numeric |
| **Explicit** | you, with `CAST()` (or `::` in Postgres) | `CAST('15000' AS integer)` |

### Implicit conversion
```sql
SELECT 10 + 5.5          AS result,   pg_typeof(10 + 5.5) AS result_type,
       '5' + 3           AS text_lit, pg_typeof('5' + 3)  AS lit_type;
--  result | result_type | text_lit | lit_type
-- --------+-------------+----------+---------
--    15.5 | numeric     |        8 | integer
```
The integer 10 is promoted to numeric. The **untyped literal** `'5'` is read as an integer.

Rules differ between databases. Postgres is **strict**: a real `text` value is not silently turned into a number.
```sql
-- no-run
SELECT 1 + '2'::text;
-- ERROR:  operator does not exist: integer + text
-- (MySQL would quietly return 3)
```

### Explicit conversion with CAST
Syntax: `CAST(expression AS data_type)` — `expression` is the value/column, `data_type` is the target type.
```sql
SELECT CAST('15000' AS integer)       AS salary_int,     -- string -> integer
       CAST(15000 AS varchar(20))     AS salary_text,    -- integer -> string
       CAST('2026-09-29' AS date)     AS joining_date,   -- string -> date
       '42'::int + 1                  AS pg_shortcut,    -- :: is Postgres-only (my addition)
       CAST(9.99 AS integer)          AS rounds_not_cuts,
       CAST('t' AS boolean)           AS flag;
--  salary_int | salary_text | joining_date | pg_shortcut | rounds_not_cuts | flag
-- ------------+-------------+--------------+-------------+-----------------+------
--       15000 | 15000       | 2026-09-29   |          43 |              10 | t
```
Note: casting 9.99 to integer **rounds** to 10 in Postgres (it does not cut).

A bad value fails the whole query:
```sql
-- no-run
SELECT CAST('abc' AS integer);
-- ERROR:  invalid input syntax for type integer: "abc"
```

### Conversion functions with a format (my addition)
| Need | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| text → date with pattern | `STR_TO_DATE(s, '%d/%m/%Y')` | `CONVERT(date, s, 103)` | `to_date(s, 'DD/MM/YYYY')` |
| number → formatted text | `FORMAT(n, 2)` | `FORMAT(n, 'N2')` | `to_char(n, 'FM9,999.00')` |
| text → number | `CAST(s AS DECIMAL)` | `TRY_CAST(s AS int)` | `to_number(s, '9G999D99')` |

```sql
SELECT to_date('15/03/2026', 'DD/MM/YYYY')    AS d,
       to_number('1,250.50', '9G999D99')      AS n;
--      d      |    n
-- ------------+---------
--  2026-03-15 | 1250.50
```

**In short:** implicit = automatic and rule-based (strict in Postgres); explicit = `CAST(x AS type)` or `x::type`.

## ===== SQL LTRIM() Function =====
`LTRIM()` removes characters from the **left (start)** of a string.
- With **one** argument it removes leading **spaces**.
- With a **second** argument it removes any of the **listed characters** from the start.
- It is a common data-cleaning tool for admins (stray spaces from forms, leading zeros, dashes).

Syntax: `LTRIM(input_string [, trim_characters])`
- MySQL and SQL Server (before 2022) only allow the **one-argument** form. Oracle and PostgreSQL allow two.

```sql
SELECT '[' || ltrim('   Asha') || ']'   AS spaces_gone,
       ltrim('---Ravi', '-')           AS dashes_gone,
       ltrim('000123', '0')            AS zeros_gone,
       ltrim('xxyxNeha', 'xy')         AS set_of_chars,
       ltrim('SQLServer', 'SQL')       AS surprise;
--  spaces_gone | dashes_gone | zeros_gone | set_of_chars | surprise
-- -------------+-------------+------------+--------------+---------
--  [Asha]      | Ravi        | 123        | Neha         | erver
```
**Important:** the second argument is a **set of characters**, not a word. In `ltrim('SQLServer', 'SQL')` the letters S, Q, L are removed again and again — so the `S` of "Server" goes too, leaving `erver`. To remove an exact prefix, use `regexp_replace(s, '^SQL', '')`. (my addition)

### LTRIM on a table column
```sql
DROP TABLE IF EXISTS signups CASCADE;
CREATE TABLE signups (id int, name varchar(45));
INSERT INTO signups VALUES (1, '   Asha'), (2, ' Ravi'), (3, 'Neha'), (4, '     Karan'), (5, '  Meera');

SELECT id, '[' || name || ']' AS raw, '[' || ltrim(name) || ']' AS trimmed
FROM signups ORDER BY id;
--  id |     raw      | trimmed
-- ----+--------------+---------
--   1 | [   Asha]    | [Asha]
--   2 | [ Ravi]      | [Ravi]
--   3 | [Neha]       | [Neha]
--   4 | [     Karan] | [Karan]
--   5 | [  Meera]    | [Meera]
```
Brackets are only there to make the spaces visible.

## ===== SQL UPPER() Function =====
`UPPER()` turns lowercase letters into **uppercase**.
- Only **letters** change; digits and symbols stay as they are.
- `UCASE()` is the MySQL alias that does the same thing (not in Postgres).
- Works in almost every database. Useful for consistent display and **case-insensitive comparison**.

Syntax: `UPPER(text)` on a literal, or `UPPER(column)` on every row.

```sql
SELECT 'Microsoft' AS original, upper('Microsoft') AS upper_case,
       upper('12@tEsla') AS mixed, upper('ñandú') AS unicode;
--  original  | upper_case |  mixed   | unicode
-- -----------+------------+----------+--------
--  Microsoft | MICROSOFT  | 12@TESLA | ÑANDÚ
```

### UPPER on a column + case-insensitive search
```sql
DROP TABLE IF EXISTS company CASCADE;
CREATE TABLE company (code text, name text);
INSERT INTO company VALUES ('ab12', 'Infotech'), ('cd34', 'datasoft'), ('Ef56', 'CloudNine');

SELECT code, upper(code) AS code_upper FROM company ORDER BY code;
--  code | code_upper
-- ------+-----------
--  ab12 | AB12
--  cd34 | CD34
--  Ef56 | EF56

SELECT name FROM company WHERE upper(name) = upper('DATASOFT');
--    name
-- ----------
--  datasoft
```
In Postgres you can also write `name ILIKE 'datasoft'`. (my addition)

## ===== SQL RTRIM() Function =====
`RTRIM()` removes characters from the **right (end)** of a string. It does **not** touch leading spaces. Supported by MySQL, SQL Server, Oracle, Azure SQL and PostgreSQL.

Syntax: `RTRIM(input_text [, trim_characters])` — second argument (a set of characters) is optional; Postgres and Oracle support it.

```sql
SELECT '[' || rtrim('Karan   ') || ']'   AS trimmed,
       '[' || rtrim('  Karan  ') || ']'  AS left_kept,
       rtrim('total!!!', '!')            AS no_bangs,
       rtrim('report.txt.bak', '.bak')   AS careful;
--  trimmed |  left_kept | no_bangs |  careful
-- ---------+------------+----------+-----------
--  [Karan] | [  Karan]  | total    | report.txt
```
`careful` works here by luck: the set {., b, a, k} strips `.bak`, then stops at `t`. Remember it is a **set**, not a suffix.

### RTRIM on a column
```sql
DROP TABLE IF EXISTS staff2 CASCADE;
CREATE TABLE staff2 (id int, name varchar(20));
INSERT INTO staff2 VALUES (1, 'Asha   '), (2, 'Ravi '), (3, 'Neha');

SELECT id, '[' || name || ']' AS raw, '[' || rtrim(name) || ']' AS trimmed
FROM staff2 ORDER BY id;
--  id |    raw    | trimmed
-- ----+-----------+---------
--   1 | [Asha   ] | [Asha]
--   2 | [Ravi ]   | [Ravi]
--   3 | [Neha]    | [Neha]
```

### RTRIM inside a stored routine
The page shows this as a MySQL stored procedure:
```sql
-- no-run
-- MySQL
DELIMITER //
CREATE PROCEDURE greet()
BEGIN
  DECLARE msg VARCHAR(20);
  SET msg = 'Hello     ';
  SELECT CONCAT(RTRIM(msg), ' World') AS greeting;
END //
DELIMITER ;
CALL greet();   -- Hello World
```
Postgres version (a function returns the value):
```sql
DROP FUNCTION IF EXISTS greet();
CREATE FUNCTION greet() RETURNS text LANGUAGE plpgsql AS $$
DECLARE
  msg varchar(20) := 'Hello     ';
BEGIN
  RETURN rtrim(msg) || ' World';
END $$;

SELECT greet() AS greeting;
--   greeting
-- -------------
--  Hello World
```

**In short:** LTRIM = left, RTRIM = right, TRIM = both; the optional argument is a **set of characters**.

## ===== Regular Expressions in SQL =====
A **regular expression (regex)** is a pattern that describes text. With regex you can **search, match, pull out and replace** text in ways that `LIKE` and simple string functions cannot.

### The three regex functions on the page (Oracle / MySQL 8 style)
| Function | What it does | PostgreSQL |
|---|---|---|
| `REGEXP_LIKE(s, 'pat')` | TRUE/FALSE — does it match? (used in WHERE) | `s ~ 'pat'` or `regexp_like(s, 'pat')` (PG 15+) |
| `REGEXP_REPLACE(s, 'pat', 'new')` | replace matches | `regexp_replace(s, 'pat', 'new', 'g')` |
| `REGEXP_SUBSTR(s, 'pat', start, occurrence, flags)` | return the matching part | `regexp_substr(...)` (PG 15+) or `substring(s FROM 'pat')` |

```sql
-- no-run
-- Oracle style from the page
SELECT * FROM products WHERE REGEXP_LIKE(product_name, '^A');
SELECT REGEXP_REPLACE(phone, '[^0-9]', '') FROM contacts;
SELECT REGEXP_SUBSTR(email, '@[^.]+', 1, 1) FROM users;
```
Note: Oracle's `REGEXP_REPLACE` replaces **all** matches by default; Postgres replaces only the **first** unless you add the `'g'` flag.

### Postgres regex operators (my addition, but used everywhere)
| Operator | Meaning |
|---|---|
| `~` | matches (case-sensitive) |
| `~*` | matches (case-insensitive) |
| `!~` | does not match |
| `!~*` | does not match (case-insensitive) |
| `SIMILAR TO` | SQL-standard mix of LIKE and regex |

### Basic regex syntax
| Symbol | Meaning | Example pattern | Matches |
|---|---|---|---|
| `.` | any one character (not newline) | `r.m` | ram, rim |
| `^` | start of string | `^A` | Asha |
| `$` | end of string | `a$` | Neha |
| `\|` | OR | `cat\|dog` | cat, dog |
| `*` | 0 or more of previous | `ab*` | a, ab, abbb |
| `+` | 1 or more of previous | `ab+` | ab, abbb |
| `?` | 0 or 1 of previous | `colou?r` | color, colour |
| `{n}` | exactly n | `[0-9]{6}` | 411001 |
| `{n,}` | n or more | `[0-9]{3,}` | 999, 12345 |
| `{n,m}` | between n and m | `[a-z]{2,4}` | in, com |
| `[abc]` | one of these | `[aeiou]` | any vowel |
| `[^abc]` | none of these | `[^0-9]` | a non-digit |
| `[a-z]` | range | `[A-Z]` | a capital letter |
| `\` | escape a special char | `\.` | a real dot |
| `\b` | word boundary (Postgres: `\y`, or `\m` start / `\M` end) | `\ycat\y` | "cat" not "catalog" |
| `\B` | not a word boundary (Postgres: `\Y`) | | |
| `(abc)` | group | `(ab)+` | abab |
| `\1` | back-reference to group 1 | `(\w)\1` | "aa", "bb" |

### Common patterns
| Purpose | Pattern |
|---|---|
| Email | `^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$` |
| Digits only | `^[0-9]+$` |
| http/https URL | `https?://[^ ]+` |
| Letters and digits only | `^[A-Za-z0-9]+$` |

### Use cases
1. **Validation** — check data has the right format (email, PIN code).
2. **Cleaning** — remove unwanted characters or extra spaces.
3. **Extraction** — pull out a domain, a URL, a number.

### Examples (one table for all)
```sql
DROP TABLE IF EXISTS contacts CASCADE;
CREATE TABLE contacts (id int, name text, email text, phone text, note text);
INSERT INTO contacts VALUES
 (1, 'Asha',   'asha.rao@mail.com',     '+91 98765-43210', 'see https://shop.example.com/offer now'),
 (2, 'Ravi',   'ravi@@mail',            '(022) 2345 6789', 'no link'),
 (3, 'Neha',   'neha_k@college.edu.in', '98765 11111',     'docs at http://docs.example.org and https://x.io'),
 (4, 'karan',  'Karan99@mail.com',      '12345',           'call me'),
 (5, 'Arjun2', 'arjun@mail',            '999',             'ok');

-- 1. Validate emails
SELECT name, email FROM contacts
WHERE email ~ '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'
ORDER BY id;
--  name  |         email
-- -------+-----------------------
--  Asha  | asha.rao@mail.com
--  Neha  | neha_k@college.edu.in
--  karan | Karan99@mail.com

-- 2. Names starting with A (case-sensitive) and with k/K (case-insensitive)
SELECT name FROM contacts WHERE name ~ '^A' ORDER BY id;
--   name
-- --------
--  Asha
--  Arjun2
SELECT name FROM contacts WHERE name ~* '^k' ORDER BY id;
--  name
-- -------
--  karan

-- 3. Names that contain a digit / do not contain a digit
SELECT name FROM contacts WHERE name ~ '[0-9]' ORDER BY id;
--   name
-- --------
--  Arjun2
SELECT name FROM contacts WHERE name !~ '[0-9]' ORDER BY id;
--  name
-- -------
--  Asha
--  Ravi
--  Neha
--  karan
```

```sql
DROP TABLE IF EXISTS contacts CASCADE;
CREATE TABLE contacts (id int, name text, email text, phone text, note text);
INSERT INTO contacts VALUES
 (1, 'Asha',   'asha.rao@mail.com',     '+91 98765-43210', 'see https://shop.example.com/offer now'),
 (2, 'Ravi',   'ravi@@mail',            '(022) 2345 6789', 'no link'),
 (3, 'Neha',   'neha_k@college.edu.in', '98765 11111',     'docs at http://docs.example.org and https://x.io'),
 (4, 'karan',  'Karan99@mail.com',      '12345',           'call me'),
 (5, 'Arjun2', 'arjun@mail',            '999',             'ok');

-- 4. Clean phone numbers: [^0-9] = any non-digit, replace with '' everywhere ('g')
SELECT name, regexp_replace(phone, '[^0-9]', '', 'g') AS digits_only
FROM contacts ORDER BY id;
--   name  | digits_only
-- --------+--------------
--  Asha   | 919876543210
--  Ravi   | 02223456789
--  Neha   | 9876511111
--  karan  | 12345
--  Arjun2 | 999

-- 5. Domain part after @ (up to the first dot)
SELECT name, substring(email FROM '@[^.]+')       AS with_at,
             (regexp_match(email, '@([^.]+)'))[1] AS group_only
FROM contacts ORDER BY id;
--   name  | with_at  | group_only
-- --------+----------+-----------
--  Asha   | @mail    | mail
--  Ravi   | @@mail   | @mail
--  Neha   | @college | college
--  karan  | @mail    | mail
--  Arjun2 | @mail    | mail

-- 6. First URL in a note (NULL when none)
SELECT name, regexp_substr(note, 'https?://[^ ]+') AS first_url
FROM contacts ORDER BY id;
--   name  |           first_url
-- --------+--------------------------------
--  Asha   | https://shop.example.com/offer
--  Ravi   |
--  Neha   | http://docs.example.org
--  karan  |
--  Arjun2 |

-- 7. ALL URLs, one per row
SELECT name, m[1] AS url
FROM contacts, regexp_matches(note, '(https?://[^ ]+)', 'g') AS m
ORDER BY id, 2;
--  name |              url
-- ------+--------------------------------
--  Asha | https://shop.example.com/offer
--  Neha | http://docs.example.org
--  Neha | https://x.io

-- 8. Phone values that are digits only
SELECT name, phone FROM contacts WHERE regexp_like(phone, '^[0-9]+$') ORDER BY id;
--   name  | phone
-- --------+-------
--  karan  | 12345
--  Arjun2 | 999

-- 9. Text before the first dot (like a subdomain)
SELECT substring('shop.example.com' FROM '^[^.]+') AS subdomain;
--  subdomain
-- -----------
--  shop
```

### More Postgres regex tools (my addition)
```sql
SELECT regexp_replace('Asha  Rao   Kumar', '\s+', ' ', 'g')                     AS one_space,
       regexp_replace('2026-03-15', '(\d+)-(\d+)-(\d+)', '\3/\2/\1')              AS swapped,
       regexp_count('banana', 'a')                                               AS a_count,
       regexp_replace('cat catalog', '\ycat\y', 'dog', 'g')                      AS whole_word,
       'aa bb' ~ '(\w)\1'                                                        AS has_double;
--     one_space   |  swapped   | a_count | whole_word  | has_double
-- ----------------+------------+---------+-------------+-----------
--  Asha Rao Kumar | 15/03/2026 |       3 | dog catalog | t
```

### SIMILAR TO
`SIMILAR TO` uses `%` and `_` like LIKE, plus regex pieces like `|`, `()`, `[]`, `{n}`. It must match the **whole** string.
```sql
SELECT 'abc'  SIMILAR TO 'a%'        AS starts_a,
       'abc'  SIMILAR TO '(a|x)bc'   AS alt,
       'abc'  SIMILAR TO 'b%'        AS starts_b,
       '2026' SIMILAR TO '[0-9]{4}'  AS four_digits;
--  starts_a | alt | starts_b | four_digits
-- ----------+-----+----------+------------
--  t        | t   | f        | t
```

| Need | LIKE | SIMILAR TO | `~` regex |
|---|---|---|---|
| whole string must match? | yes | yes | no (anywhere, use `^ $`) |
| `%` / `_` wildcards | yes | yes | no (`.*` / `.`) |
| alternatives `a\|b` | no | yes | yes |

**In short:** `~` to test, `regexp_replace(..., 'g')` to clean, `substring(s FROM pat)` / `regexp_substr` to extract.

## ===== Mini project: Bookstore Analysis =====
My own small bookstore database. It uses the functions from this section: string cleaning, date math, numeric rounding, statistics, JSON and regex.

```
bs_customers (customer_id PK, full_name, email, city)
      │ 1
      │
      │ N
bs_orders (order_id PK, customer_id FK, order_date)
      │ 1
      │
      │ N
bs_order_items (order_id FK, book_id FK, qty)   PK = (order_id, book_id)
      │ N
      │
      │ 1
bs_books (book_id PK, title, author, genre, price, published, details jsonb)
```

Every query block below sets up the same data, so each one can run alone.

```sql
DROP TABLE IF EXISTS bs_order_items, bs_orders, bs_books, bs_customers CASCADE;
CREATE TABLE bs_books (book_id int PRIMARY KEY, title text, author text, genre text,
                       price numeric(8,2), published date, details jsonb);
CREATE TABLE bs_customers (customer_id int PRIMARY KEY, full_name text, email text, city text);
CREATE TABLE bs_orders (order_id int PRIMARY KEY, customer_id int REFERENCES bs_customers, order_date date);
CREATE TABLE bs_order_items (order_id int REFERENCES bs_orders, book_id int REFERENCES bs_books,
                             qty int, PRIMARY KEY (order_id, book_id));
INSERT INTO bs_books VALUES
 (1, '  learning sql basics ', 'Asha Rao',   'Tech',    450.00, '2021-06-10', '{"pages":320,"format":"paperback","tags":["sql","beginner"]}'),
 (2, 'The Silent River',       'Ravi Menon', 'Fiction', 299.50, '2019-02-20', '{"pages":210,"format":"ebook","tags":["drama"]}'),
 (3, 'Data at Scale',          'Neha Shah',  'Tech',    899.00, '2024-11-05', '{"pages":540,"format":"hardcover","tags":["sql","big data"]}'),
 (4, 'Monsoon Tales',          'Ravi Menon', 'Fiction', 350.00, '2023-07-15', '{"pages":180,"format":"paperback","tags":["short stories"]}'),
 (5, 'Mind Over Money',        'Karan Gill', 'Finance', 525.75, '2022-01-30', '{"pages":260,"format":"ebook","tags":["investing","beginner"]}');
INSERT INTO bs_customers VALUES
 (1, 'asha patil', 'asha.p@mail.com', 'Pune'), (2, 'RAVI KUMAR', 'ravi.k@mail', 'Delhi'),
 (3, 'Neha Joshi', 'neha.j@mail.com', 'Pune'), (4, 'karan singh', 'karan99@mail.com', 'Mumbai');
INSERT INTO bs_orders VALUES
 (101, 1, '2026-01-05'), (102, 2, '2026-01-18'), (103, 1, '2026-02-02'),
 (104, 3, '2026-02-14'), (105, 4, '2026-03-01'), (106, 3, '2026-03-09');
INSERT INTO bs_order_items VALUES
 (101, 1, 2), (101, 2, 1), (102, 3, 1), (103, 5, 1), (103, 4, 2),
 (104, 1, 1), (104, 3, 1), (105, 2, 3), (106, 5, 2), (106, 1, 1);

-- Q1. Clean book titles and make a short author name (string functions)
SELECT book_id,
       initcap(trim(title))                                      AS clean_title,
       upper(left(author, 1)) || '. ' || split_part(author, ' ', 2) AS short_author
FROM bs_books ORDER BY book_id;
--  book_id |     clean_title     | short_author
-- ---------+---------------------+-------------
--        1 | Learning Sql Basics | A. Rao
--        2 | The Silent River    | R. Menon
--        3 | Data At Scale       | N. Shah
--        4 | Monsoon Tales       | R. Menon
--        5 | Mind Over Money     | K. Gill

-- Q2. Revenue per month (to_char on dates)
SELECT to_char(o.order_date, 'YYYY-MM') AS month,
       sum(i.qty * b.price)             AS revenue
FROM bs_orders o
JOIN bs_order_items i USING (order_id)
JOIN bs_books b       USING (book_id)
GROUP BY 1 ORDER BY 1;
--   month  | revenue
-- ---------+---------
--  2026-01 | 2098.50
--  2026-02 | 2574.75
--  2026-03 | 2400.00

-- Q3. How old is each book on 15 March 2026? (age + EXTRACT)
SELECT trim(title) AS title, published,
       EXTRACT(YEAR FROM age(DATE '2026-03-15', published))::int AS years_old
FROM bs_books ORDER BY published;
--         title        | published  | years_old
-- ---------------------+------------+----------
--  The Silent River    | 2019-02-20 |         7
--  learning sql basics | 2021-06-10 |         4
--  Mind Over Money     | 2022-01-30 |         4
--  Monsoon Tales       | 2023-07-15 |         2
--  Data at Scale       | 2024-11-05 |         1
```

```sql
DROP TABLE IF EXISTS bs_order_items, bs_orders, bs_books, bs_customers CASCADE;
CREATE TABLE bs_books (book_id int PRIMARY KEY, title text, author text, genre text,
                       price numeric(8,2), published date, details jsonb);
CREATE TABLE bs_customers (customer_id int PRIMARY KEY, full_name text, email text, city text);
CREATE TABLE bs_orders (order_id int PRIMARY KEY, customer_id int REFERENCES bs_customers, order_date date);
CREATE TABLE bs_order_items (order_id int REFERENCES bs_orders, book_id int REFERENCES bs_books,
                             qty int, PRIMARY KEY (order_id, book_id));
INSERT INTO bs_books VALUES
 (1, '  learning sql basics ', 'Asha Rao',   'Tech',    450.00, '2021-06-10', '{"pages":320,"format":"paperback","tags":["sql","beginner"]}'),
 (2, 'The Silent River',       'Ravi Menon', 'Fiction', 299.50, '2019-02-20', '{"pages":210,"format":"ebook","tags":["drama"]}'),
 (3, 'Data at Scale',          'Neha Shah',  'Tech',    899.00, '2024-11-05', '{"pages":540,"format":"hardcover","tags":["sql","big data"]}'),
 (4, 'Monsoon Tales',          'Ravi Menon', 'Fiction', 350.00, '2023-07-15', '{"pages":180,"format":"paperback","tags":["short stories"]}'),
 (5, 'Mind Over Money',        'Karan Gill', 'Finance', 525.75, '2022-01-30', '{"pages":260,"format":"ebook","tags":["investing","beginner"]}');
INSERT INTO bs_customers VALUES
 (1, 'asha patil', 'asha.p@mail.com', 'Pune'), (2, 'RAVI KUMAR', 'ravi.k@mail', 'Delhi'),
 (3, 'Neha Joshi', 'neha.j@mail.com', 'Pune'), (4, 'karan singh', 'karan99@mail.com', 'Mumbai');
INSERT INTO bs_orders VALUES
 (101, 1, '2026-01-05'), (102, 2, '2026-01-18'), (103, 1, '2026-02-02'),
 (104, 3, '2026-02-14'), (105, 4, '2026-03-01'), (106, 3, '2026-03-09');
INSERT INTO bs_order_items VALUES
 (101, 1, 2), (101, 2, 1), (102, 3, 1), (103, 5, 1), (103, 4, 2),
 (104, 1, 1), (104, 3, 1), (105, 2, 3), (106, 5, 2), (106, 1, 1);

-- Q4. Price statistics (statistical functions)
SELECT count(*)                      AS books,
       round(avg(price), 2)          AS avg_price,
       min(price)                    AS cheapest,
       max(price)                    AS dearest,
       round(stddev_pop(price), 2)   AS sd,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY price) AS median
FROM bs_books;
--  books | avg_price | cheapest | dearest |   sd   | median
-- -------+-----------+----------+---------+--------+-------
--      5 |    504.85 |   299.50 |  899.00 | 212.11 |    450

-- Q5. Revenue share by genre (round + window SUM)
SELECT b.genre,
       sum(i.qty)                          AS copies,
       round(sum(i.qty * b.price), 2)      AS revenue,
       round(100.0 * sum(i.qty * b.price) / sum(sum(i.qty * b.price)) OVER (), 1) AS pct
FROM bs_order_items i JOIN bs_books b USING (book_id)
GROUP BY b.genre ORDER BY revenue DESC;
--   genre  | copies | revenue | pct
-- ---------+--------+---------+------
--  Tech    |      6 | 3598.00 | 50.9
--  Fiction |      6 | 1898.00 | 26.8
--  Finance |      3 | 1577.25 | 22.3

-- Q6. Beginner books, from the JSON column
SELECT trim(title) AS title, (details->>'pages')::int AS pages, details->>'format' AS format
FROM bs_books
WHERE details @> '{"tags":["beginner"]}'
ORDER BY title;
--         title        | pages |  format
-- ---------------------+-------+-----------
--  learning sql basics |   320 | paperback
--  Mind Over Money     |   260 | ebook
-- (sort order of text follows the database collation; here lowercase 'l' sorts before 'M')

-- Q7. How many books carry each tag (JSON array -> rows)
SELECT tag, count(*) AS books
FROM bs_books, jsonb_array_elements_text(details->'tags') AS tag
GROUP BY tag ORDER BY books DESC, tag;
--       tag      | books
-- ---------------+-------
--  beginner      |     2
--  sql           |     2
--  big data      |     1
--  drama         |     1
--  investing     |     1
--  short stories |     1
```

```sql
DROP TABLE IF EXISTS bs_order_items, bs_orders, bs_books, bs_customers CASCADE;
CREATE TABLE bs_books (book_id int PRIMARY KEY, title text, author text, genre text,
                       price numeric(8,2), published date, details jsonb);
CREATE TABLE bs_customers (customer_id int PRIMARY KEY, full_name text, email text, city text);
CREATE TABLE bs_orders (order_id int PRIMARY KEY, customer_id int REFERENCES bs_customers, order_date date);
CREATE TABLE bs_order_items (order_id int REFERENCES bs_orders, book_id int REFERENCES bs_books,
                             qty int, PRIMARY KEY (order_id, book_id));
INSERT INTO bs_books VALUES
 (1, '  learning sql basics ', 'Asha Rao',   'Tech',    450.00, '2021-06-10', '{"pages":320}'),
 (2, 'The Silent River',       'Ravi Menon', 'Fiction', 299.50, '2019-02-20', '{"pages":210}'),
 (3, 'Data at Scale',          'Neha Shah',  'Tech',    899.00, '2024-11-05', '{"pages":540}'),
 (4, 'Monsoon Tales',          'Ravi Menon', 'Fiction', 350.00, '2023-07-15', '{"pages":180}'),
 (5, 'Mind Over Money',        'Karan Gill', 'Finance', 525.75, '2022-01-30', '{"pages":260}');
INSERT INTO bs_customers VALUES
 (1, 'asha patil', 'asha.p@mail.com', 'Pune'), (2, 'RAVI KUMAR', 'ravi.k@mail', 'Delhi'),
 (3, 'Neha Joshi', 'neha.j@mail.com', 'Pune'), (4, 'karan singh', 'karan99@mail.com', 'Mumbai');
INSERT INTO bs_orders VALUES
 (101, 1, '2026-01-05'), (102, 2, '2026-01-18'), (103, 1, '2026-02-02'),
 (104, 3, '2026-02-14'), (105, 4, '2026-03-01'), (106, 3, '2026-03-09');

-- Q8. Fix name case and flag bad emails (initcap + regex)
SELECT customer_id, initcap(full_name) AS name, email,
       email ~ '^[^@\s]+@[^@\s]+\.[a-z]{2,}$' AS valid_email
FROM bs_customers ORDER BY customer_id;
--  customer_id |    name     |      email       | valid_email
-- -------------+-------------+------------------+------------
--            1 | Asha Patil  | asha.p@mail.com  | t
--            2 | Ravi Kumar  | ravi.k@mail      | f
--            3 | Neha Joshi  | neha.j@mail.com  | t
--            4 | Karan Singh | karan99@mail.com | t

-- Q9. Days between each customer's first and last order (date minus date)
SELECT c.customer_id, initcap(c.full_name) AS name, count(*) AS orders,
       max(o.order_date) - min(o.order_date) AS days_first_to_last,
       max(o.order_date)                     AS last_order
FROM bs_customers c JOIN bs_orders o USING (customer_id)
GROUP BY c.customer_id, c.full_name ORDER BY c.customer_id;
--  customer_id |    name     | orders | days_first_to_last | last_order
-- -------------+-------------+--------+--------------------+-----------
--            1 | Asha Patil  |      2 |                 28 | 2026-02-02
--            2 | Ravi Kumar  |      1 |                  0 | 2026-01-18
--            3 | Neha Joshi  |      2 |                 23 | 2026-03-09
--            4 | Karan Singh |      1 |                  0 | 2026-03-01

-- Q10. Price bands and price rounded up to the next 100 (CASE + ceil)
SELECT trim(title) AS title, price,
       CASE WHEN price < 400 THEN 'budget' WHEN price < 600 THEN 'mid' ELSE 'premium' END AS band,
       ceil(price / 100) * 100 AS rounded_up_100
FROM bs_books ORDER BY price;
--         title        | price  |  band   | rounded_up_100
-- ---------------------+--------+---------+---------------
--  The Silent River    | 299.50 | budget  |            300
--  Monsoon Tales       | 350.00 | budget  |            400
--  learning sql basics | 450.00 | mid     |            500
--  Mind Over Money     | 525.75 | mid     |            600
--  Data at Scale       | 899.00 | premium |            900
```

### One line to remember
Functions turn raw columns into answers: **dates** with `+ - EXTRACT to_char`, **text** with `trim upper substring replace`, **numbers** with `round ceil floor`, **stats** with `avg stddev percentile_cont`, **JSON** with `-> ->> @>`, and **patterns** with `~ regexp_replace`.

## Practice questions

1. What does `ltrim('SQLServer', 'SQL')` return in PostgreSQL, and why?
<details><summary>Answer</summary>

It returns `erver`. The second argument is a **set of characters** {S, Q, L}, not a prefix. LTRIM keeps removing any of those letters from the left, so after removing `SQL` it also removes the `S` of `Server`. Use `regexp_replace(s, '^SQL', '')` to remove an exact prefix.
</details>

2. Table `t(x int)` has values 10, 20, NULL, 30. What do `count(*)`, `count(x)` and `avg(x)` return?
<details><summary>Answer</summary>

`count(*)` = 4, `count(x)` = 3, `avg(x)` = 60 / 3 = **20**. Aggregates skip NULL; only `count(*)` counts every row.
</details>

3. Convert this MySQL query to PostgreSQL: `SELECT DATEDIFF('2026-04-10', '2026-03-31'), DATE_ADD('2026-03-31', INTERVAL 7 DAY), DATE_FORMAT('2026-03-31', '%d/%m/%Y');`
<details><summary>Answer</summary>

```sql
SELECT DATE '2026-04-10' - DATE '2026-03-31'  AS days,     -- 10
       DATE '2026-03-31' + 7                  AS plus_7,   -- 2026-04-07
       to_char(DATE '2026-03-31', 'DD/MM/YYYY') AS shown;  -- 31/03/2026
--  days |   plus_7   |   shown
-- ------+------------+------------
--    10 | 2026-04-07 | 31/03/2026
```
</details>

4. In a `jsonb` column `info`, what is the difference between `info->'age'` and `info->>'age'`? How do you find rows where age > 21?
<details><summary>Answer</summary>

`->` returns a **jsonb** value (e.g. `21` as JSON); `->>` returns **text** (`'21'`). To compare as a number, cast the text: `WHERE (info->>'age')::int > 21`.
</details>
