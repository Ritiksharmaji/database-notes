# Transactions and Concurrency Control — quick view
> Source topics: GeeksforGeeks DBMS tutorial, section 6. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with worked schedules and runnable PostgreSQL demos, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Transaction Basics](01-transaction-basics.md) (my addition) | States, schedules, conflict/view serializability, recoverable schedules, read anomalies, isolation levels. |
| 02 | [ACID Properties](02-acid-properties.md) | All or nothing, valid to valid, no interference, committed means saved. |
| 03 | [Concurrency Control](03-concurrency-control-in-dbms.md) | Let transactions overlap but make the result look serial, using locks or timestamps. |
| 04 | [Lock-Based Protocols](04-lock-based-concurrency-control-protocol.md) | S/X locks; 2PL grows then shrinks; strict 2PL holds X locks till commit. |
| 05 | [Graph-Based (Tree) Protocol](05-graph-based-concurrency-control-protocol.md) | Lock parent before child, unlock any time, never relock: deadlock-free, not always recoverable. |
| 06 | [Multiple Granularity Locking](06-multiple-granularity-locking.md) | Intention locks (IS/IX/SIX) on ancestors, real lock on the target; top-down, bottom-up. |
| 07 | [Timestamp-Based Control](07-timestamp-based-concurrency-control.md) | No locks; conflicting operations run in timestamp order; a late older transaction is aborted. |
| 08 | [Thomas Write Rule](08-thomas-write-rule.md) | Ignore an obsolete write instead of aborting; gives view serializability. |
| 09 | [Deadlock Prevention](09-timestamps-and-deadlock-prevention-schemes.md) | Wait-Die and Wound-Wait (only the younger is rolled back), No-Wait, Cautious Waiting, wait-for graph. |
| 10 | [Log-Based Recovery](10-log-based-recovery.md) | Write-ahead log; after a crash undo the uncommitted, redo the committed; checkpoints shorten the scan. |
| 11 | [Types of OLAP Systems](11-types-of-olap-systems.md) | ROLAP = SQL on tables, MOLAP = pre-built cube, HOLAP = both, plus other variants. |
| 12 | [Transactions in PostgreSQL](12-transactions-in-postgresql.md) (my addition) | `BEGIN`/`COMMIT`/`ROLLBACK`, savepoints, `FOR UPDATE`, isolation levels and two-session demos. |

## Key definitions

| Term | Meaning |
|---|---|
| **Transaction** | A group of operations treated as one unit. |
| **States** | Active → partially committed → committed; or active → failed → aborted; then terminated. |
| **Schedule** | The order the system runs operations of several transactions. |
| **Conflict** | Different transactions, same item, at least one **write**. |
| **Conflict serializable** | Can be turned serial by swapping non-conflicting neighbours; precedence graph has **no cycle**. |
| **View serializable** | Same initial reads, read-from and final writes as some serial schedule; extra cases have **blind writes**. |
| **Recoverable** | Ti commits before any Tj that read from it commits. |
| **Cascadeless** | Read only committed values. **Strict:** no read or write until the writer finishes. |

```
 Strict ⊂ Cascadeless ⊂ Recoverable
 Conflict serializable ⊂ View serializable
```

## Read anomalies and isolation levels

| Level | Dirty read | Non-repeatable read | Phantom |
|---|---|---|---|
| READ UNCOMMITTED | possible | possible | possible |
| READ COMMITTED | no | possible | possible |
| REPEATABLE READ | no | no | possible (standard) |
| SERIALIZABLE | no | no | no |

Postgres: READ UNCOMMITTED acts like READ COMMITTED; REPEATABLE READ also blocks phantoms. **Lost update** = second write wipes the first.

## ACID: who is responsible

| Property | Meaning | Component |
|---|---|---|
| **Atomicity** | All or nothing | Transaction manager |
| **Consistency** | Valid state to valid state | Application programmer |
| **Isolation** | Like running one after another | Concurrency control manager |
| **Durability** | Committed survives a crash | Recovery manager |

## Protocols compared

| Protocol | Key rule | Serializable | Deadlock | Cascading rollback |
|---|---|---|---|---|
| Basic 2PL | Grow, then shrink | conflict | possible | possible |
| Strict 2PL | X locks till commit | conflict | possible | no |
| Rigorous 2PL | All locks till commit | conflict (commit order) | possible | no |
| Conservative 2PL / pre-claiming | Take all locks at start | conflict | **no** | possible |
| Tree protocol | X locks only; parent before child; no relock | conflict | **no** | possible |
| Basic TO | Abort a late older transaction | conflict | **no** | possible |
| Strict TO | Wait for the writer to commit | conflict | — | no |
| Thomas write rule | Ignore obsolete writes | **view** | **no** | — |

**Lock compatibility:** S–S yes; anything with X no.

**Multiple granularity** (Y = compatible):
```
          IS  IX  S   SIX X
   IS     Y   Y   Y   Y   N
   IX     Y   Y   N   N   N
   S      Y   N   Y   N   N
   SIX    Y   N   N   N   N
   X      N   N   N   N   N
```

## Timestamp rules (T wants an item X)

```
 R(X):  W_TS(X) > TS(T)  -> abort T            else read, R_TS(X) = max(R_TS, TS(T))
 W(X):  R_TS(X) > TS(T)  -> abort T
        W_TS(X) > TS(T)  -> abort T  (Basic TO)  |  ignore write (Thomas)
        else write, W_TS(X) = TS(T)
```

| Scheme | Older asks younger | Younger asks older |
|---|---|---|
| **Wait-Die** | older **waits** | younger **dies** |
| **Wound-Wait** | older **wounds** (younger rolled back) | younger **waits** |

Restart keeps the **original timestamp**, so no starvation. Detection: a **cycle in the wait-for graph** = deadlock; abort a victim.

## Recovery steps

| Point | Immediate modification | Deferred modification |
|---|---|---|
| DB changes | During the transaction | After commit |
| Recovery | Undo + redo | Redo only |

With a checkpoint `<checkpoint L>`: ignore work committed before it; **redo** transactions with a Commit; **undo** those without one.

## PostgreSQL cheat sheet

```sql
-- no-run  (templates)
BEGIN;  ...  COMMIT;                      -- or ROLLBACK;
SAVEPOINT s1;  ROLLBACK TO SAVEPOINT s1;  RELEASE SAVEPOINT s1;
BEGIN ISOLATION LEVEL REPEATABLE READ;    -- or SERIALIZABLE / READ COMMITTED
SELECT ... FROM t WHERE id = 1 FOR UPDATE;          -- exclusive row lock
SELECT ... FROM t WHERE id = 1 FOR UPDATE NOWAIT;   -- error instead of waiting
SELECT ... FROM t WHERE id = 1 FOR SHARE;           -- shared row lock
SELECT region, product, SUM(qty) FROM sales GROUP BY CUBE (region, product);
```

## Common confusions

- **2PL** gives conflict serializability but **not** freedom from deadlock.
- In both Wait-Die and Wound-Wait, **only the younger** transaction is rolled back.
- Thomas write rule is **view**, not conflict, serializable.
- Under REPEATABLE READ in Postgres, a lost update is not silent: the second writer gets a serialization error and must retry.
- **OLTP vs OLAP:** many small transactions vs big read-only analysis.

### One line to remember
A transaction is all-or-nothing (ACID); concurrency control (locks, timestamps) makes interleaved transactions behave like a serial order; and the log (undo/redo) brings committed work back after a crash.

### Practice questions

**Q1.** Is this schedule conflict serializable? If yes, give the serial order.
`R1(X), R2(X), W1(X), R3(Y), W2(Y), W3(Y)`
<details><summary>Answer</summary>

Conflicts:
- R2(X) before W1(X) → **T2 → T1**.
- W2(Y) before W3(Y) → **T2 → T3**.
- R3(Y) before W2(Y) → **T3 → T2**.

T2 → T3 and T3 → T2 make a **cycle**, so it is **not conflict serializable**.
</details>

**Q2.** TS(T1) = 50, TS(T2) = 60. Item Q has R_TS(Q) = 0, W_TS(Q) = 60 (T2 already wrote it), and no one younger has read it. T1 now wants `W(Q)`. What happens under Basic TO and under Thomas write rule?
<details><summary>Answer</summary>

- R_TS(Q) = 0 ≤ 50, but W_TS(Q) = 60 > 50.
- **Basic TO:** the write is too late → **T1 is aborted**.
- **Thomas write rule:** the write is obsolete → **ignored**, T1 continues.
</details>

**Q3.** T5 (TS 5) holds item A. T9 (TS 9) requests A. What happens in Wait-Die and in Wound-Wait? What if instead T9 holds A and T5 requests it?
<details><summary>Answer</summary>

- T9 (younger) requests from T5 (older): **Wait-Die** → T9 dies (rolled back, restarts with TS 9). **Wound-Wait** → T9 waits.
- T5 (older) requests from T9 (younger): **Wait-Die** → T5 waits. **Wound-Wait** → T5 wounds T9 (T9 rolled back).
</details>

**Q4.** Log after a crash (immediate modification):
```
<T1, Start>  <T1, A, 100, 150>  <T2, Start>  <T1, Commit>
<checkpoint {T2}>  <T2, B, 40, 20>  <T3, Start>  <T3, C, 9, 7>  <T3, Commit>
```
Which transactions are undone and which are redone? Final A, B, C?
<details><summary>Answer</summary>

- T1 committed **before** the checkpoint → nothing to do; A = **150**.
- T2 was active at the checkpoint and never committed → **undo** → B = **40**.
- T3 started after the checkpoint and committed → **redo** → C = **7**.
</details>
