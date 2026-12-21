# Mini project: Real-Time Reporting Database
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

My own small design for a **live sales dashboard**: cashiers record transactions, and managers see figures that are always up to date. Users have **roles**, roles get **permissions** on **reports**, and a summary table is kept up to date by a trigger so the dashboard does not need to scan all transactions.

## Entities and relationships
| Entity | Purpose | Key columns |
|---|---|---|
| `role` | a job role in the system | role_id, role_name |
| `app_user` | people who record data or read reports | user_id, name, role_id → role |
| `report` | a dashboard/report definition | report_id, title, owner_id → app_user, refresh_seconds |
| `permission` | which role may view/edit which report (M:N role–report) | (role_id, report_id), can_view, can_edit |
| `txn` | a sales transaction (the live data) | txn_id, user_id → app_user, city, amount, status, created_at |
| `minute_summary` | per-minute totals, kept by a trigger (denormalized) | (minute, city), txn_count, ok_amount, failed_count |
| `report_snapshot` | cached figures for a report at a moment | (report_id, captured_at, metric), value |

```
 ROLE 1──N APP_USER 1──N TXN ──(trigger)──> MINUTE_SUMMARY
   │           │1
   │N          N
 PERMISSION N──1 REPORT 1──N REPORT_SNAPSHOT
```

To keep outputs repeatable, "now" is fixed at **2026-12-01 10:00** in every query instead of using `now()`.

## Schema, trigger and data
```sql
DROP TABLE IF EXISTS report_snapshot, minute_summary, txn, permission, report, app_user, role CASCADE;
DROP MATERIALIZED VIEW IF EXISTS city_sales_mv CASCADE;

CREATE TABLE role     (role_id INT PRIMARY KEY, role_name TEXT UNIQUE NOT NULL);
CREATE TABLE app_user (user_id INT PRIMARY KEY, name TEXT NOT NULL, role_id INT NOT NULL REFERENCES role);
CREATE TABLE report   (report_id INT PRIMARY KEY, title TEXT NOT NULL,
                       owner_id INT REFERENCES app_user, refresh_seconds INT NOT NULL DEFAULT 60);
CREATE TABLE permission (role_id INT REFERENCES role, report_id INT REFERENCES report,
                         can_view BOOLEAN NOT NULL DEFAULT true, can_edit BOOLEAN NOT NULL DEFAULT false,
                         PRIMARY KEY (role_id, report_id));
CREATE TABLE txn (
  txn_id     BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id    INT NOT NULL REFERENCES app_user,
  city       TEXT NOT NULL,
  amount     NUMERIC(10,2) NOT NULL CHECK (amount > 0),
  status     TEXT NOT NULL CHECK (status IN ('ok','failed')),
  created_at TIMESTAMP NOT NULL
);
CREATE INDEX txn_created_idx ON txn (created_at);      -- time-range queries
CREATE TABLE minute_summary (
  minute       TIMESTAMP,
  city         TEXT,
  txn_count    INT NOT NULL,
  ok_amount    NUMERIC(12,2) NOT NULL,
  failed_count INT NOT NULL,
  PRIMARY KEY (minute, city)
);
CREATE TABLE report_snapshot (report_id INT REFERENCES report, captured_at TIMESTAMP,
                              metric TEXT, value NUMERIC, PRIMARY KEY (report_id, captured_at, metric));

-- trigger: every new txn updates its minute bucket (upsert)
CREATE OR REPLACE FUNCTION add_to_summary() RETURNS trigger AS $$
BEGIN
  INSERT INTO minute_summary AS m (minute, city, txn_count, ok_amount, failed_count)
  VALUES (date_trunc('minute', NEW.created_at), NEW.city, 1,
          CASE WHEN NEW.status = 'ok' THEN NEW.amount ELSE 0 END,
          CASE WHEN NEW.status = 'failed' THEN 1 ELSE 0 END)
  ON CONFLICT (minute, city) DO UPDATE
     SET txn_count    = m.txn_count + 1,
         ok_amount    = m.ok_amount + EXCLUDED.ok_amount,
         failed_count = m.failed_count + EXCLUDED.failed_count;
  RETURN NEW;
END $$ LANGUAGE plpgsql;
CREATE TRIGGER txn_summary AFTER INSERT ON txn FOR EACH ROW EXECUTE FUNCTION add_to_summary();

INSERT INTO role VALUES (1,'admin'), (2,'cashier'), (3,'viewer');
INSERT INTO app_user VALUES (1,'Asha',1), (2,'Ravi',2), (3,'Karan',2), (4,'Neha',3);
INSERT INTO report VALUES (1,'Live sales',1,10), (2,'Failed payments',1,30), (3,'Cashier performance',1,300);
INSERT INTO permission VALUES (1,1,true,true), (1,2,true,true), (1,3,true,true),
                              (2,1,true,false), (3,1,true,false), (3,2,true,false);
INSERT INTO txn (user_id, city, amount, status, created_at) VALUES
 (2,'Pune',   250,'ok',    '2026-12-01 09:50:10'),
 (3,'Delhi',  120,'ok',    '2026-12-01 09:51:30'),
 (2,'Pune',   900,'ok',    '2026-12-01 09:52:05'),
 (3,'Delhi',   80,'failed','2026-12-01 09:53:40'),
 (2,'Mumbai', 300,'ok',    '2026-12-01 09:55:00'),
 (3,'Delhi',  150,'failed','2026-12-01 09:56:20'),
 (2,'Pune',    60,'failed','2026-12-01 09:57:45'),
 (3,'Mumbai', 400,'ok',    '2026-12-01 09:58:10'),
 (2,'Pune',   220,'ok',    '2026-12-01 09:59:00'),
 (3,'Delhi', 2000,'ok',    '2026-12-01 09:59:30');

-- Q1. Live tile: last 5 minutes
SELECT COUNT(*) FILTER (WHERE status = 'ok')     AS ok_txns,
       COUNT(*) FILTER (WHERE status = 'failed') AS failed_txns,
       SUM(amount) FILTER (WHERE status = 'ok')  AS revenue
FROM txn
WHERE created_at >= TIMESTAMP '2026-12-01 10:00' - INTERVAL '5 minutes';
--  ok_txns | failed_txns | revenue
-- ---------+-------------+---------
--        4 |           2 | 2920.00

-- Q2. 5-minute buckets for a chart
SELECT date_bin(INTERVAL '5 minutes', created_at, TIMESTAMP '2026-12-01') AS bucket,
       COUNT(*) AS txns,
       COUNT(*) FILTER (WHERE status = 'failed') AS failed,
       COALESCE(SUM(amount) FILTER (WHERE status = 'ok'), 0) AS revenue
FROM txn GROUP BY bucket ORDER BY bucket;
--        bucket        | txns | failed | revenue
-- ---------------------+------+--------+---------
--  2026-12-01 09:50:00 |    4 |      1 | 1270.00
--  2026-12-01 09:55:00 |    6 |      2 | 2920.00

-- Q3. The trigger-maintained summary gives the same city totals without scanning txn
SELECT city, SUM(txn_count) AS txns, SUM(ok_amount) AS revenue, SUM(failed_count) AS failed
FROM minute_summary GROUP BY city ORDER BY revenue DESC;
--   city  | txns | revenue | failed
-- --------+------+---------+--------
--  Delhi  |    4 | 2120.00 |      2
--  Pune   |    4 | 1370.00 |      1
--  Mumbai |    2 |  700.00 |      0

-- Q4. Running revenue minute by minute (window function on the summary)
SELECT minute::time AS minute,
       SUM(ok_amount) AS this_minute,
       SUM(SUM(ok_amount)) OVER (ORDER BY minute) AS running_total
FROM minute_summary GROUP BY minute ORDER BY minute;
--   minute  | this_minute | running_total
-- ----------+-------------+---------------
--  09:50:00 |      250.00 |        250.00
--  09:51:00 |      120.00 |        370.00
--  09:52:00 |      900.00 |       1270.00
--  09:53:00 |        0.00 |       1270.00
--  09:55:00 |      300.00 |       1570.00
--  09:56:00 |        0.00 |       1570.00
--  09:57:00 |        0.00 |       1570.00
--  09:58:00 |      400.00 |       1970.00
--  09:59:00 |     2220.00 |       4190.00

-- Q5. Cashier performance: failure rate
SELECT u.name AS cashier, COUNT(*) AS txns,
       ROUND(100.0 * COUNT(*) FILTER (WHERE t.status = 'failed') / COUNT(*), 1) AS failure_pct
FROM txn t JOIN app_user u USING (user_id)
GROUP BY u.name ORDER BY failure_pct DESC;
--  cashier | txns | failure_pct
-- ---------+------+-------------
--  Karan   |    5 |        40.0
--  Ravi    |    5 |        20.0

-- Q6. Alert: unusually large transactions (> 3 × average ok amount)
SELECT txn_id, city, amount
FROM txn
WHERE status = 'ok'
  AND amount > 3 * (SELECT AVG(amount) FROM txn WHERE status = 'ok');
--  txn_id | city  | amount
-- --------+-------+---------
--      10 | Delhi | 2000.00

-- Q7. Latest transaction per city (DISTINCT ON is Postgres-only)
SELECT DISTINCT ON (city) city, txn_id, amount, status, created_at::time AS at
FROM txn ORDER BY city, created_at DESC;
--   city  | txn_id | amount  | status |    at
-- --------+--------+---------+--------+----------
--  Delhi  |     10 | 2000.00 | ok     | 09:59:30
--  Mumbai |      8 |  400.00 | ok     | 09:58:10
--  Pune   |      9 |  220.00 | ok     | 09:59:00

-- Q8. Access control: which reports may each user see / edit?
SELECT u.name, r.title, p.can_edit
FROM app_user u
JOIN permission p ON p.role_id = u.role_id AND p.can_view
JOIN report r USING (report_id)
WHERE u.name IN ('Karan','Neha')
ORDER BY u.name, r.report_id;
--  name  |      title      | can_edit
-- -------+-----------------+----------
--  Karan | Live sales      | f
--  Neha  | Live sales      | f
--  Neha  | Failed payments | f
-- (Karan is a cashier: one report; Neha is a viewer: two reports; nobody but admin can edit)

-- Q9. Materialized view = a stored, refreshable report (denormalized cache)
CREATE MATERIALIZED VIEW city_sales_mv AS
  SELECT city, SUM(amount) FILTER (WHERE status = 'ok') AS revenue FROM txn GROUP BY city;
INSERT INTO txn (user_id, city, amount, status, created_at)
VALUES (2,'Mumbai',500,'ok','2026-12-01 09:59:50');
SELECT revenue FROM city_sales_mv WHERE city = 'Mumbai';   -- old value until refresh
--  revenue
-- ---------
--   700.00
REFRESH MATERIALIZED VIEW city_sales_mv;
SELECT revenue FROM city_sales_mv WHERE city = 'Mumbai';
--  revenue
-- ---------
--  1200.00

-- Q10. Save a snapshot of report 1 (Live sales) for history
INSERT INTO report_snapshot (report_id, captured_at, metric, value)
SELECT 1, TIMESTAMP '2026-12-01 10:00', 'revenue_today', SUM(amount) FROM txn WHERE status = 'ok'
UNION ALL
SELECT 1, TIMESTAMP '2026-12-01 10:00', 'failed_today', COUNT(*) FROM txn WHERE status = 'failed';
SELECT metric, value FROM report_snapshot ORDER BY metric;
--     metric     |  value
-- ---------------+---------
--  failed_today  |       3
--  revenue_today | 4690.00
```

Design notes (my addition):
- **Index on `created_at`** – almost every live query filters "last N minutes".
- **Summary table + trigger** – the dashboard reads a few small rows instead of millions of transactions. The cost is slightly slower inserts.
- **Materialized view** – good for heavier reports that may be a little stale; refresh on a schedule (`REFRESH MATERIALIZED VIEW CONCURRENTLY` needs a unique index).
- **Role-based permissions** – the M:N `permission` table keeps access rules in data, not in code.
- For true "push" updates, Postgres `LISTEN/NOTIFY` or change data capture can tell the dashboard that new data arrived.

---

---
← [Denormalization (recap)](10-denormalization.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL Injection](12-sql-injection.md) →
