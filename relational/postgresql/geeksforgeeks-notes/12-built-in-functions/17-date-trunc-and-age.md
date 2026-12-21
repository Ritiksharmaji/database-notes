# date_trunc and age() (my addition)
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

## date_trunc(unit, value)
**Rounds a timestamp DOWN** to the start of a unit (`'year'`, `'quarter'`, `'month'`, `'week'`, `'day'`, `'hour'`, `'minute'`...). Perfect for "per month" or "per day" reports, because the result is still a real timestamp (sorts correctly, keeps the year).
```sql
SELECT date_trunc('year',  ts) AS to_year,
       date_trunc('month', ts) AS to_month,
       date_trunc('week',  ts) AS to_week,     -- weeks start on Monday
       date_trunc('hour',  ts) AS to_hour
FROM (SELECT timestamp '2026-03-07 09:15:30' AS ts) t;
--        to_year       |      to_month       |       to_week       |       to_hour
-- ---------------------+---------------------+---------------------+---------------------
--  2026-01-01 00:00:00 | 2026-03-01 00:00:00 | 2026-03-02 00:00:00 | 2026-03-07 09:00:00

DROP TABLE IF EXISTS payments CASCADE;
CREATE TABLE payments (pay_id int, paid_at timestamp, amount numeric(8,2));
INSERT INTO payments VALUES
  (1, '2026-01-05 10:00', 1000), (2, '2026-01-28 16:30', 500),
  (3, '2026-02-02 09:00', 750),  (4, '2025-02-10 12:00', 300);

SELECT date_trunc('month', paid_at)::date AS month, SUM(amount) AS total
FROM payments
GROUP BY 1 ORDER BY 1;
--    month    |  total
-- ------------+---------
--  2025-02-01 |  300.00
--  2026-01-01 | 1500.00
--  2026-02-01 |  750.00
```
Compare: `EXTRACT(MONTH ...)` would put Feb 2025 and Feb 2026 in the **same** group (month = 2). `date_trunc` keeps them apart.

## age(a, b) and age(a)
`age(later, earlier)` returns the difference as a **"symbolic" interval** in years, months and days. `age(x)` alone means `age(CURRENT_DATE, x)` (so its output changes every day).
```sql
SELECT age(date '2026-12-21', date '2000-05-15')                     AS full_age,
       EXTRACT(YEAR FROM age(date '2026-12-21', date '2000-05-15'))  AS years_only,
       date '2026-12-21' - date '2000-05-15'                         AS days_between;
--         full_age        | years_only | days_between
-- ------------------------+------------+--------------
--  26 years 7 mons 6 days |         26 |         9716

DROP TABLE IF EXISTS members CASCADE;
CREATE TABLE members (name text, born date);
INSERT INTO members VALUES ('Asha', '2001-12-22'), ('Ravi', '1998-03-10'), ('Neha', '2008-12-21');

-- age on a fixed "as of" date, and who is 18+
SELECT name,
       EXTRACT(YEAR FROM age(date '2026-12-21', born)) AS age_years,
       age(date '2026-12-21', born) >= interval '18 years'  AS adult
FROM members ORDER BY born;
--  name | age_years | adult
-- ------+-----------+-------
--  Ravi |        28 | t
--  Asha |        24 | t
--  Neha |        18 | t
```
Asha turns 25 on 22 Dec, so on 21 Dec 2026 she is still 24 — `age()` handles birthdays correctly, unlike `days / 365`. For a live report write `age(born)` (relative to today).

| Want | Use |
|---|---|
| Group by month (keeping the year) | `date_trunc('month', ts)` |
| Just the month number | `EXTRACT(MONTH FROM ts)` |
| Someone's age / tenure | `age(later, earlier)` |
| Exact number of days | `date2 - date1` |

---
← [string_agg and array_agg (my addition)](16-string-agg-and-array-agg.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: coaching-centre fee report](18-mini-project-coaching-centre-fee-report.md) →
