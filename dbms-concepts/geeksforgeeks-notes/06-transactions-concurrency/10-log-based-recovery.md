# Log-Based Recovery
> Part of **Transactions and Concurrency Control** (GeeksforGeeks DBMS tutorial, section 6). Notes are in my own words.

After a crash the DBMS must bring data back to a correct state. **Log-based recovery** does this with a **log** kept on **stable storage**.
- Every operation is written to the log **before** it is applied to the database (this is the **write-ahead logging** rule).

## Log records
A **log** is a sequence of records describing what each transaction did.

Example: transaction T1 changes student Neha's city from Pune to Jaipur.
| Record | Format | Example |
|---|---|---|
| **Start** | `<Tn, Start>` | `<T1, Start>` |
| **Update** | `<Tn, Item, Old_Value, New_Value>` | `<T1, City, Pune, Jaipur>` |
| **Commit** | `<Tn, Commit>` | `<T1, Commit>` |
| **Abort** | `<Tn, Abort>` | `<T1, Abort>` |

After a crash the log tells the DBMS which transactions to **roll back** and which to **redo**.

## Undo and Redo
### Undo
- Cancels the changes of a transaction that did **not commit**.
- Needed because its changed ("dirty") pages may already be on disk.
- Uses the **old value** from the log.
- Example: Karan's balance is 800. T1 sets it to 900, then fails before commit. Undo puts back **800** and writes `<T1, Abort>`.

### Redo
- Re-applies the changes of a transaction that **did commit**.
- Needed because committed changes may still have been only in memory when the crash happened.
- Uses the **new value** from the log.
- Example: Neha's balance is 300. T2 sets it to 350 and commits, then the system crashes before the page reaches disk. Redo writes **350**.

### Combined example
```
<T1, Start>
<T1, Karan_bal, 800, 900>
<T2, Start>
<T2, Neha_bal, 300, 350>
<T2, Commit>
------- crash -------
```
1. T1 has Start but no Commit → **undo** → Karan_bal = 800.
2. T2 has Start and Commit → **redo** → Neha_bal = 350.

| Operation | Applied to | Uses |
|---|---|---|
| **Undo** | Uncommitted / failed transactions | Old value |
| **Redo** | Committed transactions | New value |

## Two ways to modify the database
### 1. Immediate modification
- The DB is updated **while** the transaction runs (before commit).
- The log record must be written **before** each change.

Example T0 (A = 1000, B = 2000, transfer 100):
```
<T0, Start>
<T0, A, 1000, 900>      -> A is changed on disk now (may happen)
<T0, B, 2000, 2100>     -> B is changed on disk now (may happen)
<T0, Commit>
```
Example T1 (C = 600, withdraw 50): `<T1, Start>`, `<T1, C, 600, 550>`, `<T1, Commit>`.
- Recovery needs **both undo** (uncommitted) **and redo** (committed).

### 2. Deferred modification
- Changes are only **written in the log**; the DB is updated **after commit**.
- Partial changes never reach the database.

Example T0 (A = 1000, B = 2000):
```
<T0, Start>
<T0, A, 900>       -> DB still shows A = 1000
<T0, B, 2100>      -> DB still shows B = 2000
<T0, Commit>       -> now A = 900, B = 2100 are written
```
Example T1 (C = 600): `<T1, C, 550>` logged, applied only at `<T1, Commit>`.
- Recovery needs **only redo** (uncommitted work never touched the DB). Old values are not even needed in the log.

| Point | Immediate | Deferred |
|---|---|---|
| When DB changes | During the transaction | After commit |
| Log has old value? | Yes | Not needed |
| Recovery needs | Undo + Redo | Redo only |

## Recovery using log records
After a crash:
1. **Undo** every transaction that has `<Start>` but no `<Commit>` / `<Abort>`.
2. **Redo** every transaction that has both `<Start>` and `<Commit>`.

## Recovery using checkpoints
Scanning the whole log is slow. A **checkpoint** writes all changed pages to disk and logs `<checkpoint L>`, where **L = list of transactions active at that moment**.

Recovery steps:
1. Scan the log **backwards** to find the **last checkpoint**.
2. Keep going back to the **Start** of the oldest transaction in L. Anything that finished before the checkpoint is already safe on disk → ignore it.
3. **Undo** transactions with no Commit record (needed only for immediate modification).
4. **Redo** transactions that have a Commit record.

Example (my own numbers):
```
time ----------------------------------------------------------->
T1  |---------|  commit
T2       |-----------------------|  commit
T3             |------------------------------  (no commit)
T4                        |-----------|  commit
T5                                       |------ (no commit)
                    ^ checkpoint <checkpoint {T2, T3}>          ^ crash
```
| Txn | Situation | Action |
|---|---|---|
| T1 | Committed before the checkpoint | Nothing |
| T2 | Active at checkpoint, committed later | Redo |
| T3 | Active at checkpoint, never committed | Undo |
| T4 | Started after checkpoint, committed | Redo |
| T5 | Started after checkpoint, not committed | Undo |

## Advantages
- **Durability** — committed work survives crashes.
- **Faster recovery** — replaying the log is usually quicker than restoring full copies.
- **Incremental backup** — only changes since the last backup need to be saved.
- **Less corruption risk** — partial transactions are cleaned up.

## Disadvantages
- **Overhead** — writing logs costs time.
- **Complexity** — log management must be done carefully.
- **Storage** — logs grow large with many transactions.
- **Time** — replaying a long log can be slow (checkpoints help).

PostgreSQL's log is called the **WAL** (write-ahead log), kept in the `pg_wal` folder (my addition).

**One line to remember:** log first, data later; after a crash, redo the committed and undo the uncommitted.

---
← [Timestamps and Deadlock Prevention Schemes](09-timestamps-and-deadlock-prevention-schemes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Types of OLAP Systems](11-types-of-olap-systems.md) →
