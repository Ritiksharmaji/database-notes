# Transactions
> Part of **Advanced PostgreSQL** (GeeksforGeeks PostgreSQL tutorial, section 14). Notes are in my own words.

A **transaction** groups one or more SQL statements into **one unit of work**: either **all** of them take effect, or **none** do.
- several statements run as one unit
- changes are saved only when everything succeeds; on an error they are rolled back
- this keeps the data reliable and consistent

## ACID properties
| Property | Meaning | Bank example (₹500 from Asha to Ravi) |
|---|---|---|
| **Atomicity** | all steps happen, or none | never "Asha debited but Ravi not credited" |
| **Consistency** | the data moves from one valid state to another; all rules (constraints) hold | `balance >= 0` is never broken |
| **Isolation** | running transactions don't disturb each other | another session doesn't see the half-done transfer |
| **Durability** | once committed, the change survives a crash | it's written to the WAL on disk before `COMMIT` returns |

## Transaction control commands
| Command | Job |
|---|---|
| `BEGIN` / `BEGIN TRANSACTION` / `START TRANSACTION` | start a transaction |
| `COMMIT` (or `END`) | save all changes permanently |
| `ROLLBACK` | cancel all changes of the transaction |
| `SAVEPOINT name` | set a checkpoint inside the transaction |
| `ROLLBACK TO SAVEPOINT name` | undo only the work after that checkpoint |
| `RELEASE SAVEPOINT name` | forget the checkpoint (its work stays) |

```
BEGIN ── stmt ── stmt ── SAVEPOINT s1 ── stmt ── stmt ──┬── COMMIT   → all saved
                                                        ├── ROLLBACK TO s1 → work after s1 undone, still in txn
                                                        └── ROLLBACK → everything undone
```

## BEGIN
`BEGIN` opens a transaction. Every statement after it belongs to it until `COMMIT` or `ROLLBACK`. `BEGIN` and `BEGIN TRANSACTION` are the same.

```sql
DROP TABLE IF EXISTS wallet CASCADE;
CREATE TABLE wallet (owner text PRIMARY KEY, balance int CHECK (balance >= 0));
INSERT INTO wallet VALUES ('Asha',1000),('Ravi',300);

BEGIN TRANSACTION;
UPDATE wallet SET balance = balance - 500 WHERE owner = 'Asha';
UPDATE wallet SET balance = balance + 500 WHERE owner = 'Ravi';
COMMIT;

SELECT * FROM wallet ORDER BY owner;
--  owner | balance
-- -------+---------
--  Asha  |     500
--  Ravi  |     800
```

## COMMIT
`COMMIT` makes the transaction's changes **permanent** and **visible to other sessions**. Before `COMMIT`, other sessions cannot see them.

```sql
DROP TABLE IF EXISTS wallet CASCADE;
CREATE TABLE wallet (owner text PRIMARY KEY, balance int CHECK (balance >= 0));

BEGIN;
INSERT INTO wallet VALUES ('Neha', 2000);
COMMIT;

SELECT * FROM wallet;
--  owner | balance
-- -------+---------
--  Neha  |    2000
```

```
Session A                          Session B
BEGIN;
INSERT ('Neha',2000);
                                   SELECT * FROM wallet;   → 0 rows (not committed yet)
COMMIT;
                                   SELECT * FROM wallet;   → Neha | 2000
```

## ROLLBACK
`ROLLBACK` throws away everything done since `BEGIN`.

```sql
DROP TABLE IF EXISTS wallet CASCADE;
CREATE TABLE wallet (owner text PRIMARY KEY, balance int CHECK (balance >= 0));
INSERT INTO wallet VALUES ('Karan',900);

BEGIN;
UPDATE wallet SET balance = 0 WHERE owner = 'Karan';
ROLLBACK;

SELECT * FROM wallet;
--  owner | balance
-- -------+---------
--  Karan |     900
```

## SAVEPOINT, ROLLBACK TO SAVEPOINT, RELEASE SAVEPOINT
- `SAVEPOINT name` – mark a point you may come back to.
- `ROLLBACK TO SAVEPOINT name` – undo work **after** that point. Work **before** it stays, and the transaction is **still open**.
- `RELEASE SAVEPOINT name` – remove the mark. You can no longer roll back to it, but its work is kept (it is saved when the transaction commits).

```sql
DROP TABLE IF EXISTS wallet CASCADE;
CREATE TABLE wallet (owner text PRIMARY KEY, balance int CHECK (balance >= 0));
INSERT INTO wallet VALUES ('Asha',1000),('Ravi',300),('Meera',100);

BEGIN;
UPDATE wallet SET balance = balance + 100 WHERE owner = 'Asha';    -- kept
SAVEPOINT bonus_done;
UPDATE wallet SET balance = balance - 300 WHERE owner = 'Ravi';    -- will be undone
ROLLBACK TO SAVEPOINT bonus_done;
UPDATE wallet SET balance = balance + 50 WHERE owner = 'Meera';    -- kept
SAVEPOINT meera_done;
RELEASE SAVEPOINT meera_done;                                      -- mark removed, work stays
COMMIT;

SELECT * FROM wallet ORDER BY owner;
--  owner | balance
-- -------+---------
--  Asha  |    1100
--  Meera |     150
--  Ravi  |     300
```

## Types of transactions
| Type | What it is |
|---|---|
| **Read** transaction | only reads data (`SELECT`) |
| **Write** transaction | changes data (`INSERT`, `UPDATE`, `DELETE`) |
| **Implicit** (autocommit) | no `BEGIN` given → every single statement is its own transaction and commits by itself. This is psql's default. |
| **Explicit** | you control it with `BEGIN` ... `COMMIT` / `ROLLBACK` |

You can also say what kind you want: `BEGIN READ ONLY;` refuses any write inside it (my addition).

## An error aborts the transaction (my addition)
In Postgres, after **any** error inside a transaction block, the whole transaction is **aborted**: every next statement fails until you `ROLLBACK` (or roll back to a savepoint made before the error).

```sql
-- no-run   (session log typed by hand)
BEGIN;
INSERT INTO wallet VALUES ('Asha', -5);
-- ERROR:  new row for relation "wallet" violates check constraint "wallet_balance_check"
-- DETAIL:  Failing row contains (Asha, -5).
SELECT 1;
-- ERROR:  current transaction is aborted, commands ignored until end of transaction block
ROLLBACK;
```
Savepoints save you here: roll back to a savepoint taken before the bad statement and continue.

## Isolation levels (my addition)
Set them with `BEGIN ISOLATION LEVEL ...;` or `SET TRANSACTION ISOLATION LEVEL ...;` as the first statement.

| Level | Dirty read | Non-repeatable read | Phantom read | Serialization anomaly |
|---|---|---|---|---|
| Read Uncommitted (acts as Read Committed in PG) | no | possible | possible | possible |
| **Read Committed** (default) | no | possible | possible | possible |
| Repeatable Read | no | no | no (in PG) | possible |
| Serializable | no | no | no | no |

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SHOW transaction_isolation;
--  transaction_isolation
-- -----------------------
--  repeatable read
COMMIT;
```
Under Repeatable Read and Serializable, a conflicting transaction can fail with SQLSTATE `40001` (serialization failure). The app should then **retry** the whole transaction.

## Best practices
1. Keep transactions **short**: locks are held until the end.
2. Check every step worked before `COMMIT`.
3. On an error, `ROLLBACK` and start again (or retry).
4. Use `SAVEPOINT` when only a part may need undoing.
5. Avoid long-running and idle-in-transaction sessions; they block `VACUUM` and other users (my addition: set `idle_in_transaction_session_timeout`).

**One line to remember:** `BEGIN; ... COMMIT;` – all or nothing; savepoints let you undo just a part; any error aborts the whole block until `ROLLBACK`.

See also: [SQL transactions notes](../../../sql/geeksforgeeks-notes/14-miscellaneous/notes.md)

---
← [Common Table Expressions (CTE)](07-common-table-expressions.md) | [Section overview](README.md) · [Quick view](notes.md) | [Triggers: Creating Them (my addition)](09-triggers-creating-them.md) →
