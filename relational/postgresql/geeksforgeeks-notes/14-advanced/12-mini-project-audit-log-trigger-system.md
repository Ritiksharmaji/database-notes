# Mini project: Audit-log trigger system
> Part of **Advanced PostgreSQL** (GeeksforGeeks PostgreSQL tutorial, section 14). Notes are in my own words.

This whole project is (my addition). Goal: **one generic trigger function** that records every `INSERT`, `UPDATE` and `DELETE` on any table it is attached to, with who did it, the old and new row as `jsonb`, and the list of changed columns.

```
 students ─┐                     ┌──────────────────────────────┐
           ├─ AFTER ROW trigger ─►  audit.log                   │
 fees    ──┘   audit.capture()   │  id, table_name, op,         │
                                 │  row_pk, old_row, new_row,   │
                                 │  changed_cols, changed_by,   │
                                 │  changed_at                  │
                                 └──────────────────────────────┘
```

Design choices:
1. `AFTER ... FOR EACH ROW` – we log the **final** row, after constraints passed.
2. `to_jsonb(OLD)` / `to_jsonb(NEW)` – works for any table shape.
3. The primary-key column name is passed as a **trigger argument** (`TG_ARGV[0]`).
4. Updates that change nothing are **not** logged (`WHEN (OLD IS DISTINCT FROM NEW)`).
5. A `SECURITY DEFINER` function would let normal users write to the log without direct rights – noted, but kept simple here.

```sql
DROP SCHEMA IF EXISTS audit CASCADE;
DROP TABLE IF EXISTS students, fees CASCADE;
CREATE SCHEMA audit;

CREATE TABLE audit.log (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  table_name   text        NOT NULL,
  op           text        NOT NULL CHECK (op IN ('INSERT','UPDATE','DELETE')),
  row_pk       text,
  old_row      jsonb,
  new_row      jsonb,
  changed_cols text[],
  changed_by   text        NOT NULL DEFAULT current_user,
  changed_at   timestamptz NOT NULL DEFAULT now()
);

CREATE FUNCTION audit.capture() RETURNS trigger
LANGUAGE plpgsql
AS $$
DECLARE
  pk_col  text  := TG_ARGV[0];
  o       jsonb := CASE WHEN TG_OP <> 'INSERT' THEN to_jsonb(OLD) END;
  n       jsonb := CASE WHEN TG_OP <> 'DELETE' THEN to_jsonb(NEW) END;
  diff    text[];
BEGIN
  IF TG_OP = 'UPDATE' THEN
    SELECT array_agg(k ORDER BY k) INTO diff
    FROM jsonb_object_keys(n) AS k
    WHERE n -> k IS DISTINCT FROM o -> k;
  END IF;

  INSERT INTO audit.log (table_name, op, row_pk, old_row, new_row, changed_cols)
  VALUES (TG_TABLE_SCHEMA || '.' || TG_TABLE_NAME, TG_OP,
          coalesce(n, o) ->> pk_col, o, n, diff);
  RETURN NULL;                                   -- AFTER trigger: value ignored
END;
$$;

CREATE TABLE students (roll int PRIMARY KEY, name text, city text, cgpa numeric(3,1));
CREATE TABLE fees     (receipt int PRIMARY KEY, roll int REFERENCES students, amount int, paid boolean);

CREATE TRIGGER students_audit_iud
  AFTER INSERT OR DELETE ON students
  FOR EACH ROW EXECUTE FUNCTION audit.capture('roll');
CREATE TRIGGER students_audit_u
  AFTER UPDATE ON students
  FOR EACH ROW WHEN (OLD IS DISTINCT FROM NEW) EXECUTE FUNCTION audit.capture('roll');
CREATE TRIGGER fees_audit
  AFTER INSERT OR UPDATE OR DELETE ON fees
  FOR EACH ROW EXECUTE FUNCTION audit.capture('receipt');

-- Some activity
INSERT INTO students VALUES (1,'Asha','Pune',8.4),(2,'Ravi','Delhi',7.1),(3,'Neha','Pune',9.0);
INSERT INTO fees VALUES (501,1,45000,false),(502,2,45000,true);
UPDATE students SET cgpa = 8.6 WHERE roll = 1;
UPDATE students SET city = 'Mumbai', cgpa = 7.4 WHERE roll = 2;
UPDATE students SET city = 'Pune' WHERE roll = 3;          -- no real change → not logged
UPDATE fees SET paid = true WHERE receipt = 501;
DELETE FROM students WHERE roll = 3;

-- Q1: full trail, oldest first
SELECT id, table_name, op, row_pk, changed_cols FROM audit.log ORDER BY id;
--  id |   table_name    |   op   | row_pk | changed_cols
-- ----+-----------------+--------+--------+--------------
--   1 | public.students | INSERT | 1      |
--   2 | public.students | INSERT | 2      |
--   3 | public.students | INSERT | 3      |
--   4 | public.fees     | INSERT | 501    |
--   5 | public.fees     | INSERT | 502    |
--   6 | public.students | UPDATE | 1      | {cgpa}
--   7 | public.students | UPDATE | 2      | {cgpa,city}
--   8 | public.fees     | UPDATE | 501    | {paid}
--   9 | public.students | DELETE | 3      |

-- Q2: count of changes per table and operation
SELECT table_name, op, count(*) FROM audit.log GROUP BY 1, 2 ORDER BY 1, 2;
--    table_name    |   op   | count
-- -----------------+--------+-------
--  public.fees     | INSERT |     2
--  public.fees     | UPDATE |     1
--  public.students | DELETE |     1
--  public.students | INSERT |     3
--  public.students | UPDATE |     2

-- Q3: old → new value for every changed column (one row per column)
SELECT l.row_pk, c AS col, l.old_row ->> c AS old_value, l.new_row ->> c AS new_value
FROM audit.log l CROSS JOIN LATERAL unnest(l.changed_cols) AS c
WHERE l.op = 'UPDATE'
ORDER BY l.id, c;
--  row_pk | col  | old_value | new_value
-- --------+------+-----------+-----------
--  1      | cgpa | 8.4       | 8.6
--  2      | cgpa | 7.1       | 7.4
--  2      | city | Delhi     | Mumbai
--  501    | paid | false     | true

-- Q4: history of one student (roll 2) in order
SELECT op, new_row ->> 'city' AS city, new_row ->> 'cgpa' AS cgpa
FROM audit.log WHERE table_name = 'public.students' AND row_pk = '2' ORDER BY id;
--    op   |  city  | cgpa
-- --------+--------+------
--  INSERT | Delhi  | 7.1
--  UPDATE | Mumbai | 7.4

-- Q5: "undelete" – rebuild a deleted row from the log
INSERT INTO students
SELECT (jsonb_populate_record(NULL::students, old_row)).*
FROM audit.log WHERE table_name = 'public.students' AND op = 'DELETE' AND row_pk = '3';
SELECT * FROM students ORDER BY roll;
--  roll | name |  city  | cgpa
-- ------+------+--------+------
--     1 | Asha | Pune   |  8.6
--     2 | Ravi | Mumbai |  7.4
--     3 | Neha | Pune   |  9.0

-- Q6: the undelete itself was audited
SELECT op, row_pk FROM audit.log ORDER BY id DESC LIMIT 1;
--    op   | row_pk
-- --------+--------
--  INSERT | 3

-- Q7: which columns change most often
SELECT c AS col, count(*) AS times_changed
FROM audit.log, unnest(changed_cols) AS c
GROUP BY c ORDER BY times_changed DESC, c;
--  col  | times_changed
-- ------+---------------
--  cgpa |             2
--  city |             1
--  paid |             1

-- Q8: who made changes (all done by one login here)
SELECT changed_by = current_user AS by_me, count(*) FROM audit.log GROUP BY 1;
--  by_me | count
-- -------+-------
--  t     |    10

-- Q9: pause auditing for a bulk load, then turn it back on
ALTER TABLE fees DISABLE TRIGGER fees_audit;
INSERT INTO fees SELECT 600 + g, 1, 1000, true FROM generate_series(1, 50) g;
ALTER TABLE fees ENABLE TRIGGER fees_audit;
SELECT count(*) AS fee_rows, (SELECT count(*) FROM audit.log WHERE table_name = 'public.fees') AS fee_log_rows FROM fees;
--  fee_rows | fee_log_rows
-- ----------+--------------
--        52 |            3

-- Q10: remove auditing from students cleanly
DROP TRIGGER IF EXISTS students_audit_iud ON students;
DROP TRIGGER IF EXISTS students_audit_u   ON students;
SELECT tgrelid::regclass AS on_table, tgname FROM pg_trigger WHERE NOT tgisinternal AND tgname LIKE '%audit%' ORDER BY 1, 2;
--  on_table |   tgname
-- ----------+------------
--  fees     | fees_audit
```

Ideas to extend it:
- add `txid_current()` (or `pg_current_xact_id()`) to group rows changed by the same transaction
- store `current_setting('app.user_id', true)` so the app user (not just the DB role) is recorded
- partition `audit.log` by month and drop old partitions instead of deleting rows

---
← [Errors and Messages](11-errors-and-messages.md) | [Section overview](README.md) · [Quick view](notes.md)
