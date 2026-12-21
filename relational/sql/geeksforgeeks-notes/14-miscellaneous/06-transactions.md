# Transactions
> Part of **Miscellaneous SQL Topics** (GeeksforGeeks SQL tutorial, section 14). Notes are in my own words.


A **transaction** is a group of SQL statements treated as **one unit of work**: either **all** changes are saved (**commit**) or **none** are (**rollback**). Full theory (schedules, serializability, locking, recovery) is in my DBMS notes: [Transactions and Concurrency Control](../../../../dbms-concepts/geeksforgeeks-notes/06-transactions-concurrency/notes.md).

Classic reason: a **bank transfer**. Taking ₹500 from Asha and giving it to Ravi are two updates. If the server crashes between them, money disappears. A transaction makes them all-or-nothing.

## ACID properties

| Property | Meaning in one line |
|---|---|
| **Atomicity** | all statements succeed, or the whole thing is undone |
| **Consistency** | the database goes from one valid state to another; constraints always hold |
| **Isolation** | transactions running at the same time don't see each other's half-done work |
| **Durability** | once committed, the change survives a crash or power loss |

## Transaction control commands

| Command | What it does |
|---|---|
| `BEGIN` / `BEGIN TRANSACTION` / `START TRANSACTION` | start a transaction |
| `COMMIT` | save all changes permanently |
| `ROLLBACK` | undo everything since `BEGIN` |
| `SAVEPOINT name` | put a named marker inside the transaction |
| `ROLLBACK TO SAVEPOINT name` | undo only the work done **after** that marker |
| `RELEASE SAVEPOINT name` | delete the marker (its changes stay); you can no longer roll back to it |

### BEGIN + COMMIT — the bank transfer

```sql
DROP TABLE IF EXISTS accounts CASCADE;
CREATE TABLE accounts (holder text PRIMARY KEY, balance int CHECK (balance >= 0));
INSERT INTO accounts VALUES ('Asha', 1000), ('Ravi', 200);

BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE holder = 'Asha';
UPDATE accounts SET balance = balance + 500 WHERE holder = 'Ravi';
COMMIT;

SELECT * FROM accounts ORDER BY holder;
--  holder | balance
-- --------+---------
--  Asha   |     500
--  Ravi   |     700
```

### ROLLBACK — undo a delete

```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (id int, name text, age int);
INSERT INTO student VALUES (1, 'Asha', 20), (2, 'Ravi', 21), (3, 'Neha', 20), (4, 'Karan', 22);

BEGIN;
DELETE FROM student WHERE age = 20;
SELECT count(*) FROM student;        -- 2 (inside the transaction)
ROLLBACK;

SELECT count(*) FROM student;
--  count
-- -------
--      4          (the delete was undone)

BEGIN;
DELETE FROM student WHERE age = 20;
COMMIT;
SELECT name FROM student ORDER BY id;
--  name
-- -------
--  Ravi
--  Karan          (now the delete is permanent)
```

### SAVEPOINT, ROLLBACK TO, RELEASE

```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (id int, name text, age int);
INSERT INTO student VALUES (1, 'Asha', 20), (2, 'Ravi', 21), (3, 'Neha', 20), (4, 'Karan', 22);

BEGIN;
SAVEPOINT sp1;
DELETE FROM student WHERE age = 20;          -- removes Asha, Neha
SAVEPOINT sp2;
DELETE FROM student WHERE age = 22;          -- removes Karan
ROLLBACK TO SAVEPOINT sp2;                   -- Karan comes back
RELEASE SAVEPOINT sp1;                       -- markers sp1 (and sp2 inside it) are gone
COMMIT;

SELECT name FROM student ORDER BY id;
--  name
-- -------
--  Ravi
--  Karan
```

## Types of transactions

| Type | Meaning |
|---|---|
| **Read** | only reads data (`SELECT`) |
| **Write** | changes data (`INSERT`/`UPDATE`/`DELETE`) |
| **Distributed** | spans more than one database/server (needs two-phase commit) |
| **Implicit** | started automatically by the server — in Postgres every single statement outside `BEGIN` is its own transaction (autocommit) |
| **Explicit** | you start and end it yourself with `BEGIN` ... `COMMIT`/`ROLLBACK` |

## Tips

- **Watch locks** to avoid long waits and deadlocks (`pg_locks`, `pg_stat_activity` in Postgres).
- Keep transactions **short** — never wait for user input inside one.
- **Batch** big changes (e.g. delete 10,000 rows at a time instead of 10 million at once).

**One line to remember:** `BEGIN` … `COMMIT` = all or nothing; savepoints let you undo just part of it.

---
← [Stored Procedures (and Functions)](05-stored-procedures.md) | [Section overview](README.md) · [Quick view](notes.md) | [Window Functions](07-window-functions.md) →
