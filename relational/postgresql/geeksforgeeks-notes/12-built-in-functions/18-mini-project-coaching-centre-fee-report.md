# Mini project: coaching-centre fee report
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

My own small schema: students, batches and fee payments for a coaching centre. All dates are fixed, so the outputs never change. "Today" in this project is **2026-12-21**.

```sql
DROP TABLE IF EXISTS fee_payments, cc_students, batches CASCADE;

CREATE TABLE batches (
  batch_id   int PRIMARY KEY,
  batch_name text NOT NULL,
  fee        numeric(8,2) NOT NULL
);
CREATE TABLE cc_students (
  student_id int PRIMARY KEY,
  first_name text NOT NULL,
  last_name  text NOT NULL,
  email      text NOT NULL,
  born       date NOT NULL,
  batch_id   int REFERENCES batches
);
CREATE TABLE fee_payments (
  pay_id     int PRIMARY KEY,
  student_id int REFERENCES cc_students,
  paid_at    timestamp NOT NULL,
  amount     numeric(8,2) NOT NULL,
  mode       text NOT NULL            -- 'upi', 'cash', 'card'
);

INSERT INTO batches VALUES
  (1, 'jee morning', 30000), (2, 'NEET evening', 28000), (3, 'sql weekend', 8000);

INSERT INTO cc_students VALUES
  (1, 'Asha',  'Rao',   'ASHA.RAO@mail.in',  '2008-04-11', 1),
  (2, 'Ravi',  'Kumar', 'ravi.k@mail.in',    '2007-12-25', 1),
  (3, 'Neha',  'Singh', 'Neha.S@Mail.in',    '2008-07-02', 2),
  (4, 'Karan', 'Mehta', 'karan.m@mail.in',   '1999-01-30', 3),
  (5, 'Divya', 'Shah',  'divya-shah@mail.in','2008-12-22', 2),
  (6, 'Arjun', 'Nair',  'arjun.n@mail.in',   '2001-06-06', 3);

INSERT INTO fee_payments VALUES
  (1, 1, '2026-10-03 10:15', 15000, 'upi'),
  (2, 1, '2026-11-04 11:00', 15000, 'upi'),
  (3, 2, '2026-10-05 09:30', 10000, 'cash'),
  (4, 3, '2026-10-10 17:45', 14000, 'card'),
  (5, 3, '2026-12-01 18:10', 14000, 'upi'),
  (6, 4, '2026-11-20 08:05',  8000, 'upi'),
  (7, 5, '2026-12-15 19:00',  7000, 'cash'),
  (8, 2, '2026-12-02 09:40',  5000, 'upi');

-- Q1. Clean display names and emails (CONCAT, UPPER/INITCAP, LOWER)
SELECT CONCAT(first_name, ' ', UPPER(last_name)) AS display_name,
       LOWER(email)                              AS email_clean,
       INITCAP(b.batch_name)                     AS batch
FROM cc_students s JOIN batches b USING (batch_id)
ORDER BY student_id;
--  display_name |    email_clean     |    batch
-- --------------+--------------------+--------------
--  Asha RAO     | asha.rao@mail.in   | Jee Morning
--  Ravi KUMAR   | ravi.k@mail.in     | Jee Morning
--  Neha SINGH   | neha.s@mail.in     | Neet Evening
--  Karan MEHTA  | karan.m@mail.in    | Sql Weekend
--  Divya SHAH   | divya-shah@mail.in | Neet Evening
--  Arjun NAIR   | arjun.n@mail.in    | Sql Weekend

-- Q2. Fee status per student: paid, due (SUM, COALESCE, FORMAT)
SELECT s.first_name,
       b.fee,
       COALESCE(SUM(p.amount), 0)          AS paid,
       b.fee - COALESCE(SUM(p.amount), 0)  AS due,
       FORMAT('%s has paid %s%% of the fee', s.first_name,
              round(100 * COALESCE(SUM(p.amount), 0) / b.fee)) AS note
FROM cc_students s
JOIN batches b USING (batch_id)
LEFT JOIN fee_payments p USING (student_id)
GROUP BY s.student_id, s.first_name, b.fee
ORDER BY s.student_id;
--  first_name |   fee    |   paid   |   due    |              note
-- ------------+----------+----------+----------+--------------------------------
--  Asha       | 30000.00 | 30000.00 |     0.00 | Asha has paid 100% of the fee
--  Ravi       | 30000.00 | 15000.00 | 15000.00 | Ravi has paid 50% of the fee
--  Neha       | 28000.00 | 28000.00 |     0.00 | Neha has paid 100% of the fee
--  Karan      |  8000.00 |  8000.00 |     0.00 | Karan has paid 100% of the fee
--  Divya      | 28000.00 |  7000.00 | 21000.00 | Divya has paid 25% of the fee
--  Arjun      |  8000.00 |        0 |  8000.00 | Arjun has paid 0% of the fee

-- Q3. Batch summary (COUNT, AVG, MIN, MAX, FILTER)
SELECT b.batch_name,
       COUNT(DISTINCT s.student_id)                     AS students,
       COUNT(p.pay_id)                                  AS payments,
       COALESCE(SUM(p.amount), 0)                       AS collected,
       round(AVG(p.amount), 2)                          AS avg_payment,
       MIN(p.paid_at)::date                             AS first_payment,
       MAX(p.paid_at)::date                             AS last_payment,
       COUNT(p.pay_id) FILTER (WHERE p.mode = 'upi')    AS upi_payments
FROM batches b
LEFT JOIN cc_students s USING (batch_id)
LEFT JOIN fee_payments p USING (student_id)
GROUP BY b.batch_id, b.batch_name
ORDER BY b.batch_id;
--   batch_name  | students | payments | collected | avg_payment | first_payment | last_payment | upi_payments
-- --------------+----------+----------+-----------+-------------+---------------+--------------+--------------
--  jee morning  |        2 |        4 |  45000.00 |    11250.00 | 2026-10-03    | 2026-12-02   |            3
--  NEET evening |        2 |        3 |  35000.00 |    11666.67 | 2026-10-10    | 2026-12-15   |            1
--  sql weekend  |        2 |        1 |   8000.00 |     8000.00 | 2026-11-20    | 2026-11-20   |            1

-- Q4. Monthly collection (date_trunc) and a month label (to_char)
SELECT date_trunc('month', paid_at)::date      AS month,
       to_char(date_trunc('month', paid_at), 'Mon YYYY') AS label,
       SUM(amount)                             AS collected,
       string_agg(DISTINCT mode, '/' ORDER BY mode) AS modes
FROM fee_payments
GROUP BY 1, 2 ORDER BY 1;
--    month    |  label   | collected |     modes
-- ------------+----------+-----------+---------------
--  2026-10-01 | Oct 2026 |  39000.00 | card/cash/upi
--  2026-11-01 | Nov 2026 |  23000.00 | upi
--  2026-12-01 | Dec 2026 |  26000.00 | cash/upi

-- Q5. Each student's latest payment (ROW_NUMBER)
SELECT first_name, paid_at::date AS last_paid, amount
FROM (SELECT s.first_name, p.paid_at, p.amount,
             ROW_NUMBER() OVER (PARTITION BY p.student_id ORDER BY p.paid_at DESC) AS rn
      FROM fee_payments p JOIN cc_students s USING (student_id)) t
WHERE rn = 1
ORDER BY first_name;
--  first_name | last_paid  |  amount
-- ------------+------------+----------
--  Asha       | 2026-11-04 | 15000.00
--  Divya      | 2026-12-15 |  7000.00
--  Karan      | 2026-11-20 |  8000.00
--  Neha       | 2026-12-01 | 14000.00
--  Ravi       | 2026-12-02 |  5000.00
-- (Arjun has no payments, so he has no row here.)

-- Q6. Age of each student on 2026-12-21 and adult flag (age, EXTRACT)
SELECT first_name,
       age(date '2026-12-21', born)                     AS exact_age,
       EXTRACT(YEAR FROM age(date '2026-12-21', born))  AS years,
       EXTRACT(YEAR FROM age(date '2026-12-21', born)) >= 18 AS adult
FROM cc_students ORDER BY born DESC;
--  first_name |        exact_age         | years | adult
-- ------------+--------------------------+-------+-------
--  Divya      | 17 years 11 mons 30 days |    17 | f
--  Neha       | 18 years 5 mons 19 days  |    18 | t
--  Asha       | 18 years 8 mons 10 days  |    18 | t
--  Ravi       | 18 years 11 mons 27 days |    18 | t
--  Arjun      | 25 years 6 mons 15 days  |    25 | t
--  Karan      | 27 years 10 mons 22 days |    27 | t
-- (Divya turns 18 tomorrow, 2026-12-22, so she is not yet an adult.)

-- Q7. Students per batch as a list (string_agg, array_agg)
SELECT b.batch_name,
       string_agg(s.first_name, ', ' ORDER BY s.first_name) AS names,
       array_agg(s.student_id ORDER BY s.student_id)        AS ids
FROM batches b JOIN cc_students s USING (batch_id)
GROUP BY b.batch_id, b.batch_name ORDER BY b.batch_id;
--   batch_name  |    names     |  ids
-- --------------+--------------+-------
--  jee morning  | Asha, Ravi   | {1,2}
--  NEET evening | Divya, Neha  | {3,5}
--  sql weekend  | Arjun, Karan | {4,6}

-- Q8. Students with nothing paid yet, and a reminder line (REPLACE, FORMAT)
SELECT FORMAT('Dear %s, fee of Rs %s for %s is pending.',
              s.first_name, b.fee, REPLACE(INITCAP(b.batch_name), ' ', '-')) AS reminder
FROM cc_students s JOIN batches b USING (batch_id)
WHERE NOT EXISTS (SELECT 1 FROM fee_payments p WHERE p.student_id = s.student_id)
ORDER BY s.student_id;
--                          reminder
-- -----------------------------------------------------------
--  Dear Arjun, fee of Rs 8000.00 for Sql-Weekend is pending.
```

What each query practises:
| Query | Functions |
|---|---|
| Q1 | `CONCAT`, `UPPER`, `LOWER`, `INITCAP` |
| Q2 | `SUM`, `COALESCE`, `FORMAT` (with `%%`), `round` |
| Q3 | `COUNT(DISTINCT)`, `COUNT(col)`, `SUM`, `AVG`, `MIN`, `MAX`, `FILTER` |
| Q4 | `date_trunc`, `to_char`, `string_agg(DISTINCT ...)` |
| Q5 | `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ... DESC)` |
| Q6 | `age`, `EXTRACT` |
| Q7 | `string_agg`, `array_agg` |
| Q8 | `FORMAT`, `REPLACE`, `INITCAP`, `NOT EXISTS` |

Note `COUNT(p.pay_id)` (not `COUNT(*)`) in Q3: after a `LEFT JOIN`, a student with no payments still produces one row with NULL `pay_id`; `COUNT(*)` would count it, `COUNT(p.pay_id)` does not.

---
← [date_trunc and age() (my addition)](17-date-trunc-and-age.md) | [Section overview](README.md) · [Quick view](notes.md)
