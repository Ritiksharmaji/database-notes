# Database Recovery Techniques
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

Databases can fail: **power cuts, software bugs, hardware crashes, disk failure**. **Recovery** brings the database back to a **correct, consistent state** after a failure, without losing committed data.

Recovery protects two ACID properties:
- **Atomicity** – a transaction happens **fully or not at all**. Half-done work must be removed.
- **Durability** – once a transaction **commits**, its changes must **survive** any later failure.

Main techniques: **log-based recovery, shadow paging, checkpointing, backup & restore**.

## 1. Log-based recovery
The DBMS keeps a **log (journal)** on **stable storage**. Every change (insert, update, delete) is written to the log **before** it is written to the database (**write-ahead logging, WAL**).

Typical log records:
```
<T1, start>
<T1, balance_A, old=500, new=400>      ← old value used for UNDO, new value for REDO
<T1, balance_B, old=200, new=300>
<T1, commit>
<T2, start>
<T2, balance_C, old=900, new=850>
            ── crash ──
```
After the crash:
- **REDO T1** – it committed, so its changes must be present (durability).
- **UNDO T2** – it never committed, so its change must be removed (atomicity).

Two ways to apply updates:

| Approach | When DB is changed | After crash | Also called |
|---|---|---|---|
| **Immediate update** | may be written **before** commit | **undo** uncommitted + **redo** committed | Undo/Redo |
| **Deferred update** | written only **after** commit | only **redo** committed (nothing to undo) | No-Undo/Redo |

## 2. Shadow paging
A recovery method **without a log**. The database is split into **pages**, and there are two page tables during a transaction:
- **Shadow page table** – points to the **original** pages (before the transaction). Never changed during the transaction.
- **Current page table** – points to **new copies** of the pages the transaction changes.

```
 Shadow table        Current table
 p1 ──► page1        p1 ──► page1          (unchanged page is shared)
 p2 ──► page2        p2 ──► page2'  (new copy, modified)
 p3 ──► page3        p3 ──► page3
```
- **Commit** → the current table becomes the new shadow table (one atomic pointer switch).
- **Failure** → throw away the new pages, keep using the shadow table. **No undo and no redo.**
- Drawbacks: **data fragmentation** (pages scattered around the disk), garbage pages to collect, hard to use with many concurrent transactions.

## 3. Checkpointing
A **checkpoint** is an optimisation used **with** log-based recovery. Without it, after a crash the DBMS would have to read the **whole log** from the beginning, which can take very long.

At a checkpoint the DBMS:
1. Writes all log records in memory to stable storage.
2. Writes all modified (dirty) data pages in memory to disk.
3. Writes a special **`<checkpoint>`** record in the log.

On recovery, the DBMS finds the **last checkpoint**. Everything committed before it is already safe on disk, so it only processes the log **after** that point. A checkpoint is like a **bookmark** in the log.

```
 log:  ... T1 commit ... <checkpoint> ... T2 start ... T3 start ... T2 commit ... CRASH
                         ^ start here
 T1: committed before checkpoint → ignore
 T2: committed after checkpoint  → REDO
 T3: not committed               → UNDO
```

(my addition) In PostgreSQL the log is the **WAL** and the server checkpoints automatically; a superuser can force one with `CHECKPOINT;`.

## 4. Backup and restore
The **last line of defence**, for disasters the log cannot fix (e.g. the whole disk is destroyed).

| Backup type | What it copies | Restore needs |
|---|---|---|
| **Full** | the whole database | just this backup |
| **Differential** | changes since the **last full** backup | last full + latest differential |
| **Transaction log** | the log since the last log backup | full (+ differential) + every log backup in order; allows **point-in-time** restore |

Example timeline (my own):
```
 Sun 23:00  full backup
 Mon 12:00  log backup 1
 Mon 23:00  differential (all changes since Sunday)
 Tue 09:00  log backup 2
 Tue 09:40  DISK FAILS
 Restore:   Sunday full → Monday differential → log backup 2 (+ tail of the log if it survived)
            → database is back as it was just before the failure
```

## Atomicity in action (my addition)
```sql
DROP TABLE IF EXISTS account CASCADE;
CREATE TABLE account (name TEXT PRIMARY KEY, balance INT CHECK (balance >= 0));
INSERT INTO account VALUES ('Asha', 500), ('Ravi', 200);

BEGIN;
UPDATE account SET balance = balance - 100 WHERE name = 'Asha';
UPDATE account SET balance = balance + 100 WHERE name = 'Ravi';
ROLLBACK;                          -- like a crash before commit: both changes undone

SELECT * FROM account ORDER BY name;
--  name | balance
-- ------+---------
--  Asha |     500
--  Ravi |     200
```

**One line to remember:** the log gives undo (atomicity) and redo (durability), checkpoints make recovery fast, shadow paging avoids the log, and backups save you when the disk itself is gone.

---
← [SQL Data Encryption](13-sql-data-encryption.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL Backup](15-sql-backup.md) →
