# Date Functions in SQL
> Part of **SQL Functions** (GeeksforGeeks SQL tutorial, section 8). Notes are in my own words.

**Date functions** are built-in functions that work on `DATE`, `TIME` and `TIMESTAMP` values. We use them to:
- **pull out a part** of a date (year, month, day),
- **format** a date for display ("Sunday, 15 March 2026"),
- **do math** on dates (add 30 days, find days between two dates) — useful for deadlines, schedules and trends.

## The functions on the page (MySQL names)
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

### 1. Current date and time
`now()` changes every time you run it, so the output below is just described.

```sql
SELECT now()          AS right_now,     -- current date + time + time zone (timestamptz)
       current_date   AS today,         -- current date only
       current_time   AS time_with_tz,  -- current time with time zone
       localtime      AS time_only;     -- current time without time zone
-- result: one row with the current values (they change on every run)
```

### 2. DATE() → cast to date / time
```sql
SELECT (TIMESTAMP '2026-03-15 14:45:30')::date AS only_date,
       (TIMESTAMP '2026-03-15 14:45:30')::time AS only_time;
--  only_date  | only_time
-- ------------+----------
--  2026-03-15 | 14:45:30
```

### 3. EXTRACT() — one part of a date
```sql
SELECT EXTRACT(YEAR  FROM DATE '2026-03-15') AS y,
       EXTRACT(MONTH FROM DATE '2026-03-15') AS m,
       EXTRACT(DAY   FROM DATE '2026-03-15') AS d,
       EXTRACT(DOW   FROM DATE '2026-03-15') AS weekday;   -- 0 = Sunday
--   y   | m | d  | weekday
-- ------+---+----+--------
--  2026 | 3 | 15 |       0
```

### 4. DATE_ADD / DATE_SUB / ADDDATE → `+` and `-` with INTERVAL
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

### 5. DATEDIFF → date minus date
```sql
SELECT DATE '2026-03-15' - DATE '2026-01-01'        AS days_between,
       age(DATE '2026-03-15', DATE '2024-01-10')    AS human_age;
--  days_between |       human_age
-- --------------+-----------------------
--            73 | 2 years 2 mons 5 days
```
`age()` gives years/months/days, which is nice for "how old" questions. (my addition)

### 6. DATE_FORMAT → to_char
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

### 7. ADDTIME → time + interval
```sql
SELECT TIME '10:30:00' + INTERVAL '2 hours 15 minutes'          AS new_time,
       TIMESTAMP '2026-03-15 23:00' + INTERVAL '90 minutes'     AS crosses_midnight;
--  new_time |  crosses_midnight
-- ----------+---------------------
--  12:45:00 | 2026-03-16 00:30:00
```

### 8. Using date functions on a table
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

### date_trunc — group by month (my addition)
```sql
SELECT date_trunc('month', TIMESTAMP '2026-03-15 14:45') AS month_start,
       EXTRACT(QUARTER FROM DATE '2026-03-15')          AS quarter;
--      month_start     | quarter
-- ---------------------+--------
--  2026-03-01 00:00:00 |       1
```

## Same thing in MySQL / SQL Server / PostgreSQL
| Task | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| now | `NOW()` | `GETDATE()` | `now()` |
| today | `CURDATE()` | `CAST(GETDATE() AS date)` | `current_date` |
| add 7 days | `DATE_ADD(d, INTERVAL 7 DAY)` | `DATEADD(day, 7, d)` | `d + 7` |
| days between | `DATEDIFF(d2, d1)` | `DATEDIFF(day, d1, d2)` | `d2 - d1` |
| format | `DATE_FORMAT(d, '%d/%m/%Y')` | `FORMAT(d, 'dd/MM/yyyy')` | `to_char(d, 'DD/MM/YYYY')` |

**In short:** in Postgres, date math is just `+` and `-`; use `EXTRACT` for parts and `to_char` for display.

---
[Section overview](README.md) · [Quick view](notes.md) | [String Functions in SQL](02-string-functions-in-sql.md) →
