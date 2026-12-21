# EXTRACT()
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

**`EXTRACT(field FROM source)`** pulls **one part** out of a date, time, timestamp or interval — the year, month, day, hour, and so on. Great for filtering, grouping and analysing by period.

## Syntax
```sql
-- no-run
SELECT EXTRACT(field FROM source);
```
- `field` – which part: `YEAR`, `MONTH`, `DAY`, `HOUR`, `MINUTE`, `SECOND` (and more, see table).
- `source` – a `date`, `time`, `timestamp`, `timestamptz` or `interval` value.

Since PostgreSQL 14, `EXTRACT` returns type **`numeric`** (my addition).

## Examples
```sql
DROP TABLE IF EXISTS events CASCADE;
CREATE TABLE events (
  event_id   int PRIMARY KEY,
  event_name text NOT NULL,
  event_date timestamp NOT NULL
);
INSERT INTO events VALUES
  (1, 'Tech Fest',      '2026-02-14 10:30:00'),
  (2, 'Sports Day',     '2026-02-28 08:00:00'),
  (3, 'Alumni Meet',    '2025-12-20 18:45:00'),
  (4, 'Hackathon',      '2026-03-07 09:15:30');

-- Example 1: year of each event
SELECT event_name, EXTRACT(YEAR FROM event_date) AS event_year
FROM events ORDER BY event_id;
--  event_name  | event_year
-- -------------+------------
--  Tech Fest   |       2026
--  Sports Day  |       2026
--  Alumni Meet |       2025
--  Hackathon   |       2026

-- Example 2: month of each event
SELECT event_name, EXTRACT(MONTH FROM event_date) AS event_month
FROM events ORDER BY event_id;
--  event_name  | event_month
-- -------------+-------------
--  Tech Fest   |           2
--  Sports Day  |           2
--  Alumni Meet |          12
--  Hackathon   |           3

-- Group by a part (my addition): events per month of 2026
SELECT EXTRACT(MONTH FROM event_date) AS month, COUNT(*) AS events
FROM events
WHERE EXTRACT(YEAR FROM event_date) = 2026
GROUP BY 1 ORDER BY 1;
--  month | events
-- -------+--------
--      2 |      2
--      3 |      1
```

## All the common fields (my addition)
```sql
SELECT EXTRACT(YEAR    FROM ts) AS year,
       EXTRACT(QUARTER FROM ts) AS quarter,
       EXTRACT(MONTH   FROM ts) AS month,
       EXTRACT(DAY     FROM ts) AS day,
       EXTRACT(HOUR    FROM ts) AS hour,
       EXTRACT(MINUTE  FROM ts) AS minute,
       EXTRACT(SECOND  FROM ts) AS second
FROM (SELECT timestamp '2026-03-07 09:15:30.25' AS ts) t;
--  year | quarter | month | day | hour | minute |  second
-- ------+---------+-------+-----+------+--------+-----------
--  2026 |       1 |     3 |   7 |    9 |     15 | 30.250000

SELECT EXTRACT(DOW    FROM d) AS dow,      -- 0 = Sunday ... 6 = Saturday
       EXTRACT(ISODOW FROM d) AS isodow,   -- 1 = Monday ... 7 = Sunday
       EXTRACT(DOY    FROM d) AS doy,      -- day of year
       EXTRACT(WEEK   FROM d) AS iso_week,
       EXTRACT(EPOCH  FROM d) AS epoch     -- seconds since 1970-01-01 00:00 UTC
FROM (SELECT date '2026-03-07' AS d) t;
--  dow | isodow | doy | iso_week |   epoch
-- -----+--------+-----+----------+------------
--    6 |      6 |  66 |       10 | 1772841600

SELECT EXTRACT(DAY  FROM interval '3 days 4 hours') AS days,
       EXTRACT(HOUR FROM interval '3 days 4 hours') AS hours;
--  days | hours
-- ------+-------
--     3 |     4
```
| Field | Meaning |
|---|---|
| `YEAR`, `QUARTER`, `MONTH`, `DAY` | calendar parts |
| `HOUR`, `MINUTE`, `SECOND` | clock parts (`SECOND` keeps fractions) |
| `DOW` / `ISODOW` | day of week (Sun=0 / Mon=1) |
| `DOY` | day of year (1–366) |
| `WEEK` | ISO week number |
| `EPOCH` | seconds since 1970-01-01 UTC |
| `CENTURY`, `DECADE`, `MILLENNIUM`, `MILLISECONDS`, `MICROSECONDS`, `TIMEZONE` | less common parts |

`date_part('month', ts)` is the older function form of the same thing (returns `double precision`).

**One line to remember:** `EXTRACT(part FROM value)` returns one number (year, month, hour...) from a date/time.

---
← [CURRENT_DATE](08-current-date.md) | [Section overview](README.md) · [Quick view](notes.md) | [CONCAT()](10-concat.md) →
