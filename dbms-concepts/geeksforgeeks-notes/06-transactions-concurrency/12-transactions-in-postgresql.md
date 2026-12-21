# Transactions in PostgreSQL (my addition)
> Part of **Transactions and Concurrency Control** (GeeksforGeeks DBMS tutorial, section 6). Notes are in my own words.

All `sql` blocks below were run on PostgreSQL 17. The two-session demos are timelines (they need two terminals).

## BEGIN / COMMIT / ROLLBACK
```sql
DROP TABLE IF EXISTS accounts CASCADE;
CREATE TABLE accounts (
  id      INT PRIMARY KEY,
  owner   TEXT NOT NULL,
  balance NUMERIC(10,2) NOT NULL
);
INSERT INTO accounts VALUES (1, 'Asha', 500), (2, 'Ravi', 200);

-- 1) A transfer that we COMMIT
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;

-- 2) A transfer that we change our mind about -> ROLLBACK
BEGIN;
UPDATE accounts SET balance = balance - 300 WHERE id = 1;
UPDATE accounts SET balance = balance + 300 WHERE id = 2;
ROLLBACK;

SELECT id, owner, balance FROM accounts ORDER BY id;
-- result:
--  id | owner | balance
-- ----+-------+---------
--   1 | Asha  |  400.00
--   2 | Ravi  |  300.00

SELECT SUM(balance) AS total FROM accounts;
-- result: 700.00   (consistency: total unchanged)
```

## SAVEPOINT (partial rollback)
```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (
  id       INT PRIMARY KEY,
  customer TEXT NOT NULL,
  amount   NUMERIC(10,2) NOT NULL
);

BEGIN;
INSERT INTO orders VALUES (1, 'Neha', 250);
SAVEPOINT after_first;
INSERT INTO orders VALUES (2, 'Karan', 900);   -- oops, wrong order
ROLLBACK TO SAVEPOINT after_first;             -- undo only order 2
INSERT INTO orders VALUES (2, 'Karan', 90);    -- correct amount
RELEASE SAVEPOINT after_first;
COMMIT;

SELECT * FROM orders ORDER BY id;
-- result:
--  id | customer | amount
-- ----+----------+--------
--   1 | Neha     | 250.00
--   2 | Karan    |  90.00
```

## Atomicity + consistency: a CHECK failure cancels the whole transfer
The `DO` block's `EXCEPTION` part acts like a savepoint: if any statement inside fails, **all** changes made inside the block are undone.
```sql
DROP TABLE IF EXISTS accounts CASCADE;
CREATE TABLE accounts (
  id      INT PRIMARY KEY,
  owner   TEXT NOT NULL,
  balance NUMERIC(10,2) NOT NULL CHECK (balance >= 0)   -- consistency rule
);
INSERT INTO accounts VALUES (1, 'Asha', 500), (2, 'Ravi', 200);

-- Ravi tries to send 300 but has only 200.
-- The credit to Asha runs first, then the debit breaks the CHECK.
DO $$
BEGIN
  UPDATE accounts SET balance = balance + 300 WHERE id = 1;  -- credit Asha
  UPDATE accounts SET balance = balance - 300 WHERE id = 2;  -- debit Ravi -> fails
EXCEPTION
  WHEN check_violation THEN
    RAISE NOTICE 'transfer cancelled: %', SQLERRM;
END $$;
-- NOTICE:  transfer cancelled: new row for relation "accounts" violates check constraint "accounts_balance_check"

SELECT id, owner, balance FROM accounts ORDER BY id;
-- result: Asha's +300 was undone too (atomicity)
--  id | owner | balance
-- ----+-------+---------
--   1 | Asha  |  500.00
--   2 | Ravi  |  200.00

SELECT SUM(balance) AS total FROM accounts;
-- result: 700.00
```

The same thing typed by hand in `psql` (the error aborts the transaction, so `COMMIT` turns into a rollback):
```sql
-- no-run
BEGIN;
UPDATE accounts SET balance = balance + 300 WHERE id = 1;   -- UPDATE 1
UPDATE accounts SET balance = balance - 300 WHERE id = 2;
-- ERROR:  new row for relation "accounts" violates check constraint "accounts_balance_check"
SELECT * FROM accounts;
-- ERROR:  current transaction is aborted, commands ignored until end of transaction block
COMMIT;
-- ROLLBACK        <- Postgres rolls back instead of committing
```

## SELECT ... FOR UPDATE (row lock = exclusive lock)
```sql
DROP TABLE IF EXISTS seats CASCADE;
CREATE TABLE seats (
  seat_no   TEXT PRIMARY KEY,
  booked_by TEXT
);
INSERT INTO seats VALUES ('A1', NULL), ('A2', NULL);

BEGIN;
-- lock the row so no other session can change it until we finish
SELECT seat_no, booked_by FROM seats WHERE seat_no = 'A1' FOR UPDATE;
-- result:
--  seat_no | booked_by
-- ---------+-----------
--  A1      |

-- which locks do I hold on the table right now?
SELECT mode, granted
FROM pg_locks
WHERE relation = 'seats'::regclass
ORDER BY mode;
-- result:
--      mode     | granted
-- --------------+---------
--  RowShareLock | t
-- (row-level locks are stored in the row itself, not listed in pg_locks;
--  the table only gets a light RowShareLock, like an intention lock)

UPDATE seats SET booked_by = 'Neha' WHERE seat_no = 'A1';
COMMIT;                                   -- row lock released here (strict 2PL style)

SELECT * FROM seats ORDER BY seat_no;
-- result:
--  seat_no | booked_by
-- ---------+-----------
--  A1      | Neha
--  A2      |
```
If a second session runs `SELECT ... WHERE seat_no = 'A1' FOR UPDATE` while the first is open, it **waits** until the first commits. `FOR UPDATE NOWAIT` errors at once instead (like the No-Wait scheme), and `FOR SHARE` takes a shared lock.

## Isolation levels
```sql
DROP TABLE IF EXISTS marks CASCADE;
CREATE TABLE marks (student TEXT PRIMARY KEY, score INT);
INSERT INTO marks VALUES ('Asha', 80), ('Ravi', 70);

SHOW default_transaction_isolation;
-- result: read committed      (Postgres default)

BEGIN;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;   -- must be first in the txn
SHOW transaction_isolation;
-- result: repeatable read
SELECT SUM(score) AS total FROM marks;
-- result: 150
COMMIT;

BEGIN ISOLATION LEVEL SERIALIZABLE;                -- short form
SHOW transaction_isolation;
-- result: serializable
COMMIT;

-- READ UNCOMMITTED is accepted (and SHOW echoes it back),
-- but Postgres actually runs it as READ COMMITTED
BEGIN ISOLATION LEVEL READ UNCOMMITTED;
SHOW transaction_isolation;
-- result: read uncommitted
COMMIT;
```

## Two-session demo: Postgres never gives a dirty read
```sql
-- no-run
-- Start: Asha's balance = 500
-- Step | Session A                                      | Session B
-- -----+------------------------------------------------+-------------------------------------------
--  1   | BEGIN;                                         |
--  2   | UPDATE accounts SET balance = 0 WHERE id = 1;  |
--  3   |                                                | BEGIN ISOLATION LEVEL READ UNCOMMITTED;
--  4   |                                                | SELECT balance FROM accounts WHERE id = 1;
--      |                                                | -- 500.00   (NOT 0: uncommitted value hidden)
--  5   | ROLLBACK;                                      |
--  6   |                                                | COMMIT;
```

## Two-session demo: non-repeatable read (READ COMMITTED)
```sql
-- no-run
-- Step | Session A (READ COMMITTED)                     | Session B
-- -----+------------------------------------------------+-------------------------------------------
--  1   | BEGIN;                                         |
--  2   | SELECT balance FROM accounts WHERE id = 1;     |
--      | -- 500.00                                      |
--  3   |                                                | UPDATE accounts SET balance = 450 WHERE id = 1;
--      |                                                | -- (autocommit, committed at once)
--  4   | SELECT balance FROM accounts WHERE id = 1;     |
--      | -- 450.00   <- changed inside one transaction  |
--  5   | COMMIT;                                        |
-- With BEGIN ISOLATION LEVEL REPEATABLE READ, step 4 would still show 500.00.
```

## Two-session demo: lost update blocked by REPEATABLE READ
```sql
-- no-run
-- Step | Session A (REPEATABLE READ)                    | Session B (REPEATABLE READ)
-- -----+------------------------------------------------+-------------------------------------------
--  1   | BEGIN ISOLATION LEVEL REPEATABLE READ;         | BEGIN ISOLATION LEVEL REPEATABLE READ;
--  2   | SELECT balance FROM accounts WHERE id = 1;     | SELECT balance FROM accounts WHERE id = 1;
--      | -- 500.00                                      | -- 500.00
--  3   |                                                | UPDATE accounts SET balance = balance - 50 WHERE id = 1;
--      |                                                | -- UPDATE 1
--  4   | UPDATE accounts SET balance = balance - 100    |
--      |   WHERE id = 1;   -- waits for B ...           |
--  5   |                                                | COMMIT;
--  6   | -- ERROR:  could not serialize access due to concurrent update
--  7   | ROLLBACK;   -- retry the whole transaction     |
-- Final balance 450.00. A must retry; B's update is not silently lost.
```

## Two-session demo: deadlock
```sql
-- no-run
-- Start: Asha (id 1) = 500, Ravi (id 2) = 200
-- Step | Session A                                         | Session B
-- -----+---------------------------------------------------+------------------------------------------------
--  1   | BEGIN;                                            | BEGIN;
--  2   | UPDATE accounts SET balance = balance - 50        |
--      |   WHERE id = 1;    -- X lock on row 1             |
--  3   |                                                   | UPDATE accounts SET balance = balance - 20
--      |                                                   |   WHERE id = 2;    -- X lock on row 2
--  4   | UPDATE accounts SET balance = balance + 50        |
--      |   WHERE id = 2;    -- waits for B                 |
--  5   |                                                   | UPDATE accounts SET balance = balance + 20
--      |                                                   |   WHERE id = 1;    -- waits for A -> cycle!
--  6   | -- after deadlock_timeout (1s) Postgres picks a victim, e.g. A:
--      | -- ERROR:  deadlock detected
--      | -- DETAIL:  Process 23429 waits for ShareLock on transaction 21800; blocked by process 23428.
--      | --          Process 23428 waits for ShareLock on transaction 21801; blocked by process 23429.
--      | -- HINT:  See server log for query details.
--  7   | ROLLBACK;                                         | -- UPDATE 1  (B continues)
--  8   |                                                   | COMMIT;
-- Final: Asha 520.00, Ravi 180.00 (only B's transfer happened).
-- Prevention tip: always lock rows in the same order (e.g. smaller id first).
```

## Precedence graph check in SQL
This builds the precedence graph for the two schedules from "Conflict serializability" and looks for a cycle.
```sql
DROP TABLE IF EXISTS schedule_ops CASCADE;
CREATE TABLE schedule_ops (
  sched TEXT,     -- which schedule
  step  INT,      -- time order
  txn   TEXT,     -- T1, T2, T3
  op    CHAR(1),  -- 'R' or 'W'
  item  TEXT      -- data item
);
INSERT INTO schedule_ops VALUES
  -- S1 (worked example 1)
  ('S1',1,'T1','R','A'), ('S1',2,'T2','W','A'),
  ('S1',3,'T2','R','B'), ('S1',4,'T1','W','B'),
  -- S2 (worked example 2)
  ('S2',1,'T1','R','A'), ('S2',2,'T2','R','B'), ('S2',3,'T1','W','A'),
  ('S2',4,'T3','R','A'), ('S2',5,'T2','W','B'), ('S2',6,'T3','W','B');

-- Edge Ti -> Tj when an op of Ti comes before a conflicting op of Tj
-- (same item, different txn, at least one W)
WITH RECURSIVE edges AS (
  SELECT DISTINCT a.sched, a.txn AS from_t, b.txn AS to_t
  FROM schedule_ops a
  JOIN schedule_ops b
    ON a.sched = b.sched AND a.item = b.item
   AND a.txn <> b.txn AND a.step < b.step
   AND (a.op = 'W' OR b.op = 'W')
),
reach AS (                       -- every path in the graph
  SELECT sched, from_t, to_t FROM edges
  UNION
  SELECT r.sched, r.from_t, e.to_t
  FROM reach r JOIN edges e ON e.sched = r.sched AND e.from_t = r.to_t
)
SELECT e.sched,
       string_agg(e.from_t || '->' || e.to_t, ', ' ORDER BY e.from_t, e.to_t) AS edges,
       EXISTS (SELECT 1 FROM reach r WHERE r.sched = e.sched AND r.from_t = r.to_t) AS has_cycle
FROM edges e
GROUP BY e.sched
ORDER BY e.sched;
-- result:
--  sched |     edges      | has_cycle
-- -------+----------------+-----------
--  S1    | T1->T2, T2->T1 | t          <- not conflict serializable
--  S2    | T1->T3, T2->T3 | f          <- conflict serializable
```

## ROLAP in plain SQL: slice and CUBE
```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (
  region  TEXT,
  product TEXT,
  qty     INT
);
INSERT INTO sales VALUES
  ('North','Pen',10), ('North','Book',5),
  ('South','Pen',7),  ('South','Book',3);

-- Slice = fix one dimension with WHERE
SELECT product, SUM(qty) AS qty FROM sales WHERE region = 'North'
GROUP BY product ORDER BY product;
-- result:
--  product | qty
-- ---------+-----
--  Book    |   5
--  Pen     |  10

-- CUBE = totals for every combination of dimensions (NULL = "all")
SELECT region, product, SUM(qty) AS qty
FROM sales
GROUP BY CUBE (region, product)
ORDER BY region NULLS LAST, product NULLS LAST;
-- result:
--  region | product | qty
-- --------+---------+-----
--  North  | Book    |   5
--  North  | Pen     |  10
--  North  |         |  15
--  South  | Book    |   3
--  South  | Pen     |   7
--  South  |         |  10
--         | Book    |   8
--         | Pen     |  17
--         |         |  25
```

**In short:** `BEGIN`/`COMMIT`/`ROLLBACK` give atomicity, `SAVEPOINT` gives partial rollback, `FOR UPDATE` is an exclusive row lock, and isolation levels decide which anomalies you can see.

---
← [Types of OLAP Systems](11-types-of-olap-systems.md) | [Section overview](README.md) · [Quick view](notes.md)
