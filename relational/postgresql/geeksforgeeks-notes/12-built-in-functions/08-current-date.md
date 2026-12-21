# CURRENT_DATE
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

**`CURRENT_DATE`** returns **today's date** (type `date`, no time part), as seen in the session's **time zone** (`SHOW timezone;`). It needs no arguments and **no parentheses**.

Key points:
- Gives only the date, **no time of day**.
- Handy for filtering, comparing and doing date arithmetic in queries.

## Syntax
```sql
-- no-run
SELECT CURRENT_DATE;
```

### Example 1: show today's date
```sql
SELECT CURRENT_DATE            AS today,
       pg_typeof(CURRENT_DATE) AS type;
-- result: one row. "today" is the current date in YYYY-MM-DD form
-- (for example the day you run it), "type" is: date
```
The value changes every day, so I don't write a fixed output. It stays the **same for the whole transaction** (my addition): all calls inside one `BEGIN ... COMMIT` see the date the transaction started.

### Example 2: upcoming appointments
To keep the output stable, the sample rows are stored **relative to today** (`CURRENT_DATE ± n`).
```sql
DROP TABLE IF EXISTS appointments CASCADE;
CREATE TABLE appointments (
  appt_id          int PRIMARY KEY,
  patient_name     text NOT NULL,
  doctor_name      text NOT NULL,
  appointment_date date NOT NULL
);
INSERT INTO appointments VALUES
  (1, 'Asha',  'Dr. Mehta', CURRENT_DATE - 3),   -- 3 days ago
  (2, 'Ravi',  'Dr. Rao',   CURRENT_DATE),       -- today
  (3, 'Neha',  'Dr. Mehta', CURRENT_DATE + 2),   -- in 2 days
  (4, 'Karan', 'Dr. Iyer',  CURRENT_DATE + 10);  -- in 10 days

SELECT patient_name, doctor_name, appointment_date - CURRENT_DATE AS days_from_today
FROM appointments
WHERE appointment_date > CURRENT_DATE
ORDER BY appointment_date;
--  patient_name | doctor_name | days_from_today
-- --------------+-------------+-----------------
--  Neha         | Dr. Mehta   |               2
--  Karan        | Dr. Iyer    |              10
```
`>` is **strict**, so Ravi's appointment **today** is not included. Use `>=` to include today.

## More ways to use it (my addition)
```sql
DROP TABLE IF EXISTS tasks CASCADE;
CREATE TABLE tasks (
  task_id    int PRIMARY KEY,
  title      text NOT NULL,
  created_on date NOT NULL DEFAULT CURRENT_DATE,     -- filled in automatically
  due_on     date
);
INSERT INTO tasks (task_id, title, due_on) VALUES
  (1, 'Pay fees',      CURRENT_DATE + 7),
  (2, 'Submit report', CURRENT_DATE - 1);

SELECT title,
       created_on = CURRENT_DATE                  AS created_today,
       due_on - created_on                        AS days_given,     -- date - date = integer days
       CASE WHEN due_on < CURRENT_DATE THEN 'overdue' ELSE 'open' END AS state
FROM tasks ORDER BY task_id;
--      title     | created_today | days_given |  state
-- ---------------+---------------+------------+---------
--  Pay fees      | t             |          7 | open
--  Submit report | t             |         -1 | overdue
```

| Expression | Type | Example meaning |
|---|---|---|
| `CURRENT_DATE` | `date` | today |
| `CURRENT_DATE + 7` | `date` | a week from today |
| `CURRENT_DATE - date '2026-01-01'` | `integer` | days since 1 Jan 2026 |
| `CURRENT_DATE + interval '1 month'` | `timestamp` | one month ahead, at 00:00 |
| `CURRENT_TIMESTAMP` / `now()` | `timestamptz` | date **and** time, with time zone |
| `LOCALTIMESTAMP` | `timestamp` | date and time, no zone |
| `CURRENT_TIME` | `timetz` | time of day only |
| `clock_timestamp()` | `timestamptz` | real wall-clock time, changes **during** a statement |

**One line to remember:** `CURRENT_DATE` is today's `date` (no time, no brackets); `date ± integer` moves by days.

---
← [ROW_NUMBER()](07-row-number.md) | [Section overview](README.md) · [Quick view](notes.md) | [EXTRACT()](09-extract.md) →
