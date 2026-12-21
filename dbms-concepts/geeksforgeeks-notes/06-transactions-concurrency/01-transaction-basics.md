# Transaction Basics (my addition)
> Part of **Transactions and Concurrency Control** (GeeksforGeeks DBMS tutorial, section 6). Notes are in my own words.

A **transaction** is a group of database operations that must be treated as **one unit of work**.
Example: "move 100 from Asha's account to Ravi's account" = read Asha, subtract 100, write Asha, read Ravi, add 100, write Ravi.

We write the operations in short form:
- `R(A)` = read item A
- `W(A)` = write item A
- `C` = commit, `A`/`abort` = rollback

## Transaction states
A transaction moves through these **states**:

```
                 last operation done
   +--------+   ----------------->  +---------------------+   commit ok   +-----------+
   | ACTIVE |                       | PARTIALLY COMMITTED | ------------> | COMMITTED |
   +--------+                       +---------------------+               +-----------+
       |                                      |                                 |
       | error / abort                        | failure while writing           |
       v                                      v                                 v
   +--------+    rollback done    +---------+                         +------------+
   | FAILED | ------------------> | ABORTED | ----------------------> | TERMINATED |
   +--------+                     +---------+                         +------------+
                                       |
                                       +--> restart the transaction  OR  kill it
```

| State | Meaning |
|---|---|
| **Active** | The transaction is running its reads and writes. |
| **Partially committed** | The last statement has run, but changes may still be only in memory. |
| **Committed** | Changes are safely stored (on disk / in the log). They are permanent. |
| **Failed** | Something went wrong, so it cannot continue normally. |
| **Aborted** | All its changes have been undone (rolled back). The DB is back to the old state. |
| **Terminated** | The transaction has left the system (after commit or abort). |

## Schedules
A **schedule** is the order in which the operations of several transactions are run by the system.

| Type | Meaning | Good / bad |
|---|---|---|
| **Serial schedule** | One transaction finishes fully, then the next starts. No mixing. | Always correct, but slow (no concurrency). |
| **Non-serial (concurrent) schedule** | Operations of different transactions are interleaved (mixed). | Fast, but may give wrong results. |

```
Serial (T1 then T2)          Non-serial (interleaved)
T1        T2                 T1        T2
R(A)                         R(A)
W(A)                                   R(A)
R(B)                         W(A)
W(B)                                   W(A)
C                            C
          R(A)                         C
          W(A)
          C
```

A non-serial schedule is **serializable** if its result is the same as **some** serial schedule. That is the goal of concurrency control.

## Conflicting operations
Two operations **conflict** when all three are true:
1. They belong to **different** transactions.
2. They touch the **same** data item.
3. **At least one** of them is a **write**.

| Pair | Conflict? |
|---|---|
| R1(A), R2(A) | No (two reads are safe) |
| R1(A), W2(A) | Yes (read-write) |
| W1(A), R2(A) | Yes (write-read) |
| W1(A), W2(A) | Yes (write-write) |
| W1(A), W2(B) | No (different items) |

## Conflict serializability
A schedule is **conflict serializable** if we can turn it into a serial schedule by **swapping only non-conflicting neighbouring operations**.

Easy test = **precedence graph** (also called serialization graph):
1. Draw one node for each transaction.
2. For every pair of conflicting operations where Ti's operation comes **first**, draw an edge **Ti → Tj**.
3. If the graph has **no cycle** → conflict serializable. A **topological order** of the graph gives the equivalent serial order.
4. If the graph **has a cycle** → not conflict serializable.

### Worked example 1 (not serializable)
```
Step   T1      T2
1      R(A)
2              W(A)
3              R(B)
4      W(B)
```
Find conflicts:
1. R1(A) at step 1, W2(A) at step 2 → same item A, one write → edge **T1 → T2**.
2. R2(B) at step 3, W1(B) at step 4 → same item B, one write → edge **T2 → T1**.

```
   T1 ----> T2
    ^        |
    +--------+      cycle T1 -> T2 -> T1
```
There is a cycle, so this schedule is **not conflict serializable**.

### Worked example 2 (serializable)
```
Step   T1      T2      T3
1      R(A)
2              R(B)
3      W(A)
4                      R(A)
5              W(B)
6                      W(B)
```
Check every pair on the same item:
1. Item A: R1(A)(1), W1(A)(3), R3(A)(4).
   - R1(A) vs R3(A): both reads → no conflict.
   - W1(A)(3) vs R3(A)(4): write then read → edge **T1 → T3**.
2. Item B: R2(B)(2), W2(B)(5), W3(B)(6).
   - R2(B)(2) vs W3(B)(6) → edge **T2 → T3**.
   - W2(B)(5) vs W3(B)(6) → edge **T2 → T3** (same edge again).

```
   T1 ----> T3 <---- T2        no cycle
```
No cycle, so it **is conflict serializable**. Topological orders: **T1, T2, T3** or **T2, T1, T3**.

The runnable SQL at the end of this file builds this graph and finds the cycle automatically.

## View serializability
Two schedules S and S' are **view equivalent** if all three rules hold:
1. **Initial read**: if a transaction reads the starting value of item A in S, it also reads the starting value of A in S'.
2. **Updated read (read-from)**: if Ti reads a value of A written by Tj in S, then Ti reads the value written by Tj in S' too.
3. **Final write**: the transaction that does the last write on A in S also does the last write on A in S'.

A schedule is **view serializable** if it is view equivalent to some serial schedule.

Facts to remember:
- Every conflict serializable schedule is also view serializable.
- Some view serializable schedules are **not** conflict serializable. These always have **blind writes** (a write with no read of that item before it in the same transaction).
- Testing view serializability is NP-complete, so real systems use conflict serializability.

### Worked example
```
Step   T1      T2      T3
1      R(A)
2              W(A)
3      W(A)
4                      W(A)
```
- Conflict test: R1(A) before W2(A) → T1 → T2. W2(A) before W1(A) → T2 → T1. Cycle → **not conflict serializable**.
- View test against serial order **T1, T2, T3**:
  1. Initial read: T1 reads starting A in both. ✓
  2. Read-from: no transaction reads a value written by another. ✓
  3. Final write: T3 writes A last in both. ✓
- So it **is view serializable** (equal to T1 → T2 → T3). W2(A) and W3(A) are blind writes.

## Recoverable, cascadeless and strict schedules
These are about what happens when a transaction **aborts**.

| Schedule type | Rule | Problem it avoids |
|---|---|---|
| **Irrecoverable** | Tj reads data written by Ti, and Tj **commits before** Ti. If Ti then aborts, Tj already committed a value that never existed. | — (this is the bad case) |
| **Recoverable** | If Tj reads from Ti, then Ti must **commit before** Tj commits. | Committing on top of a rolled-back value |
| **Cascadeless** (avoids cascading aborts) | Tj may read an item written by Ti **only after Ti has committed**. | **Cascading rollback** (one abort forcing many aborts) |
| **Strict** | Tj may neither **read nor write** an item written by Ti until Ti commits or aborts. | Makes undo very simple (just put the old value back) |

```
Irrecoverable                Cascading rollback
T1        T2                 T1        T2        T3
W(A)                         W(A)
          R(A)                         R(A)
          C   <- too early                       R(A)
abort                        abort  -> T2 and T3 must also abort
```

Relationship: **Strict ⊂ Cascadeless ⊂ Recoverable** (every strict schedule is cascadeless, every cascadeless schedule is recoverable).

## Concurrency problems
| Problem | What happens | Example |
|---|---|---|
| **Lost update** (write-write) | Two transactions read the same value, both change it, the second write wipes the first. | Asha's balance 500. T1 reads 500, T2 reads 500. T1 writes 400 (−100). T2 writes 450 (−50). Final 450, the −100 is lost. |
| **Dirty read** (write-read) | A transaction reads a value written by another transaction that has **not committed** and later rolls back. | T1 sets price to 0, T2 reads 0 and bills a customer, T1 rolls back. |
| **Non-repeatable read** (read-write) | A transaction reads the same row twice and gets different values, because another transaction updated and committed in between. Also called **inconsistent read**. | T1 reads Ravi's marks = 70; T2 updates to 75 and commits; T1 reads again = 75. |
| **Phantom read** | A transaction runs the same **range query** twice and new rows appear (or disappear) because another transaction inserted/deleted. | `COUNT(*) WHERE dept='IT'` gives 3, then Karan is inserted, now 4. |

## SQL isolation levels (my addition)
| Level | Dirty read | Non-repeatable read | Phantom |
|---|---|---|---|
| READ UNCOMMITTED | possible (by the standard) | possible | possible |
| READ COMMITTED | no | possible | possible |
| REPEATABLE READ | no | no | possible (by the standard) |
| SERIALIZABLE | no | no | no |

In PostgreSQL: **READ UNCOMMITTED behaves exactly like READ COMMITTED**, so Postgres never allows a dirty read. Its REPEATABLE READ also blocks phantoms (it uses a snapshot).

**In short:** serializable schedule = same result as some serial order; test it with a precedence graph (no cycle = OK). Cascadeless/strict schedules stop one abort from spreading.

---
[Section overview](README.md) · [Quick view](notes.md) | [ACID Properties](02-acid-properties.md) →
