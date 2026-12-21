# Transactions and Concurrency Control
> Source topics: GeeksforGeeks DBMS tutorial, section 6. Notes are in my own words.

Topics in this file:
1. Transaction basics: states, schedules, serializability, recoverability, problems (my addition)
2. ACID properties
3. Concurrency control (overview)
4. Lock-based protocols
5. Graph-based (tree) protocol
6. Multiple granularity locking
7. Timestamp-based concurrency control
8. Thomas write rule
9. Timestamps and deadlock prevention
10. Log-based recovery
11. Types of OLAP systems
12. Transactions in PostgreSQL (runnable SQL) (my addition)

## ===== Transaction Basics (my addition) =====
A **transaction** is a group of database operations that must be treated as **one unit of work**.
Example: "move 100 from Asha's account to Ravi's account" = read Asha, subtract 100, write Asha, read Ravi, add 100, write Ravi.

We write the operations in short form:
- `R(A)` = read item A
- `W(A)` = write item A
- `C` = commit, `A`/`abort` = rollback

### Transaction states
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

### Schedules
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

### Conflicting operations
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

### Conflict serializability
A schedule is **conflict serializable** if we can turn it into a serial schedule by **swapping only non-conflicting neighbouring operations**.

Easy test = **precedence graph** (also called serialization graph):
1. Draw one node for each transaction.
2. For every pair of conflicting operations where Ti's operation comes **first**, draw an edge **Ti → Tj**.
3. If the graph has **no cycle** → conflict serializable. A **topological order** of the graph gives the equivalent serial order.
4. If the graph **has a cycle** → not conflict serializable.

#### Worked example 1 (not serializable)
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

#### Worked example 2 (serializable)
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

### View serializability
Two schedules S and S' are **view equivalent** if all three rules hold:
1. **Initial read**: if a transaction reads the starting value of item A in S, it also reads the starting value of A in S'.
2. **Updated read (read-from)**: if Ti reads a value of A written by Tj in S, then Ti reads the value written by Tj in S' too.
3. **Final write**: the transaction that does the last write on A in S also does the last write on A in S'.

A schedule is **view serializable** if it is view equivalent to some serial schedule.

Facts to remember:
- Every conflict serializable schedule is also view serializable.
- Some view serializable schedules are **not** conflict serializable. These always have **blind writes** (a write with no read of that item before it in the same transaction).
- Testing view serializability is NP-complete, so real systems use conflict serializability.

#### Worked example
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

### Recoverable, cascadeless and strict schedules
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

### Concurrency problems
| Problem | What happens | Example |
|---|---|---|
| **Lost update** (write-write) | Two transactions read the same value, both change it, the second write wipes the first. | Asha's balance 500. T1 reads 500, T2 reads 500. T1 writes 400 (−100). T2 writes 450 (−50). Final 450, the −100 is lost. |
| **Dirty read** (write-read) | A transaction reads a value written by another transaction that has **not committed** and later rolls back. | T1 sets price to 0, T2 reads 0 and bills a customer, T1 rolls back. |
| **Non-repeatable read** (read-write) | A transaction reads the same row twice and gets different values, because another transaction updated and committed in between. Also called **inconsistent read**. | T1 reads Ravi's marks = 70; T2 updates to 75 and commits; T1 reads again = 75. |
| **Phantom read** | A transaction runs the same **range query** twice and new rows appear (or disappear) because another transaction inserted/deleted. | `COUNT(*) WHERE dept='IT'` gives 3, then Karan is inserted, now 4. |

### SQL isolation levels (my addition)
| Level | Dirty read | Non-repeatable read | Phantom |
|---|---|---|---|
| READ UNCOMMITTED | possible (by the standard) | possible | possible |
| READ COMMITTED | no | possible | possible |
| REPEATABLE READ | no | no | possible (by the standard) |
| SERIALIZABLE | no | no | no |

In PostgreSQL: **READ UNCOMMITTED behaves exactly like READ COMMITTED**, so Postgres never allows a dirty read. Its REPEATABLE READ also blocks phantoms (it uses a snapshot).

**In short:** serializable schedule = same result as some serial order; test it with a precedence graph (no cycle = OK). Cascadeless/strict schedules stop one abort from spreading.

## ===== ACID Properties =====
A transaction reads and changes data. The **ACID** properties keep it correct and reliable, even when something crashes.

### 1. Atomicity
- **All or nothing.** Either every operation of the transaction happens, or none of them happen.
- If any part fails, the whole transaction is **rolled back**.
- **Commit**: the transaction succeeded; its changes become permanent.
- **Abort / Rollback**: the transaction failed; its changes are thrown away.

Example: transfer 100 from Asha to Ravi has two parts.
```
Part 1: Asha = Asha - 100     (500 -> 400)
Part 2: Ravi = Ravi + 100     (200 -> 300)
```
If the system crashes after Part 1 but before Part 2, atomicity **undoes Part 1**, so Asha is back to 500. Money is never "half moved".

### 2. Consistency
- The database must be in a **valid state before and after** each transaction.
- Valid = all rules hold: primary keys, foreign keys, CHECK constraints, business rules.
- A transaction that would break a rule is rolled back.

Example: total money in the bank must stay the same during a transfer.
```
Before: Asha 500 + Ravi 200 = 700
After : Asha 400 + Ravi 300 = 700   ✓ consistent
```
If only the debit happened (400 + 200 = 600), the total is wrong, so the transaction must be rolled back.

### 3. Isolation
- Transactions running at the same time must **not disturb each other**.
- Changes of one transaction are **not visible** to others until it commits.
- The result of running them together must be the **same as running them one after another**.
- Isolation prevents: **dirty reads**, **non-repeatable reads**, **phantom reads**.

Example: Accounts X = 500, Y = 500 (total 1000).
- T moves 50 from X to Y: X becomes 450, then Y becomes 550.
- T' calculates X + Y while T is in the middle.
- Without isolation, T' may read X = 450 and Y = 500 → total **950** (wrong).
- With isolation, T' sees only committed values → total **1000**.

### 4. Durability
- Once a transaction **commits**, its changes stay, **even if the system crashes** right after.
- Changes (or the log of them) are stored on **non-volatile storage** (disk), so the DB can recover the last committed state.

Example: Neha's transfer commits, and one second later the power goes off. After restart the transfer is still there.

### How ACID shapes the DBMS
| Area | How ACID helps |
|---|---|
| **Data integrity** | No partial updates; the DB only moves from one valid state to another. |
| **Concurrency control** | Isolation stops lost updates, temporary inconsistency and reading uncommitted data. |
| **Recovery / fault tolerance** | Atomicity + durability let the DB return to a correct state after a crash. |

### Who is responsible for each property
| Property | Responsible component |
|---|---|
| Atomicity | Transaction manager |
| Consistency | Application programmer (writes correct transactions and constraints) |
| Isolation | Concurrency control manager |
| Durability | Recovery manager (recovery subsystem) |

### Where ACID is critical
- **Banking**: deposits, withdrawals, transfers — no lost or duplicated money.
- **E-commerce**: stock count, orders and payments must match even with heavy traffic.
- **Healthcare**: patient records, test results and prescriptions must be correct and safe.

**One line to remember:** Atomicity = all or nothing, Consistency = valid to valid, Isolation = no interference, Durability = committed means saved.

## ===== Concurrency Control in DBMS =====
**Concurrency control** is the part of the DBMS that lets many transactions run **at the same time** while still keeping the **ACID** properties.

It protects against:
- conflicting operations on shared data,
- the database ending in an inconsistent state,
- lost or wrong updates.

Main tools: **locking** and **timestamp ordering**.

### Why we need it
- To stop simultaneous transactions from clashing.
- To keep data correct when many users work together.
- To avoid dirty reads, lost updates and inconsistent reads.

Example:
- **Without control**: Asha and Ravi both edit the same product price; the later save silently overwrites the earlier one.
- **With control**: a lock (or timestamp rule) forces the two updates into a proper order.

### Concurrency problems
1. **Dirty read** — reading a value that is not committed yet and may be rolled back.
2. **Lost update** — two updates on the same item; one overwrites the other.
3. **Inconsistent read** — reading the same item twice in one transaction and getting different values because someone changed it in between.

(See the table in "Transaction Basics" for examples.)

### Concurrency control protocols
A **protocol** is a set of rules that every transaction follows so that the schedule stays correct.

#### Lock-based
- A transaction must take a **lock** before using an item.
- **Shared lock** for reading, **exclusive lock** for writing.
- Gives serializability.
- Example: **Two-Phase Locking (2PL)** — once a transaction releases any lock, it may not take a new one.

#### Timestamp-based
- Each transaction gets a **timestamp** (usually its start time).
- Conflicting operations are run in **timestamp order**.

Details of both are in the next topics.

### Recoverable and cascadeless schedules
Concurrency control also controls **when** a transaction may commit or read.
- **Recoverable**: a transaction commits only after every transaction it read from has committed. Strict 2PL gives this because writers keep their locks until commit.
- **Cascadeless**: a transaction reads an item only after the writer has committed, so one failure does not force others to roll back.

### Advantages
1. **Less waiting** — transactions run together instead of queueing.
2. **Better response time** — users get answers faster.
3. **Better resource use** — CPU, disk and DB are shared well.
4. **Higher efficiency** — more transactions finished per second (throughput).

### Disadvantages
1. **Overhead** — managing locks or timestamps costs CPU and memory.
2. **Deadlocks** — transactions may wait for each other in a circle.
3. **Less concurrency** — locks can make others wait.
4. **Complexity** — hard to build, especially in distributed systems.
5. **Temporary inconsistency** — rollbacks or long waits may show old data for a while.

**In short:** concurrency control = let transactions overlap, but make the final result look like they ran one by one.

## ===== Lock-Based Concurrency Control Protocol =====
A **lock** is a flag on a data item that says who may use it right now. A transaction must get a **read lock or write lock** before it reads or writes an item. Locks prevent lost updates and dirty reads and are the most common way to get serializability.

### Types of locks
| Lock | Request | Allows | Can many transactions hold it? |
|---|---|---|---|
| **Shared (S)** — read lock | `lock-S(A)` | Read only | **Yes** |
| **Exclusive (X)** — write lock | `lock-X(A)` | Read and write | **No**, only one |

### Rules of locking
- If T holds a **shared** lock on A: T can read A but not change it. Others may also take shared locks on A, but **not** an exclusive lock.
- If T holds an **exclusive** lock on A: T can read and change A. No one else can take **any** lock on A.

### Lock compatibility matrix
A request is granted only if it is compatible with locks **other** transactions already hold. Otherwise the requester **waits** until those locks are released.

```
                 Lock already held by another txn
Requested         S            X
    S            YES           NO
    X            NO            NO
```

### Types of lock-based protocols

#### 1. Simplistic lock protocol
- Lock an item before insert/update/delete, unlock it when the operation is done.

Example (marks of Asha = 60):
1. T1 takes `lock-X(marks)` and changes 60 → 75.
2. T2 asks for `lock-S(marks)` to read it → must **wait**.
3. T1 finishes and unlocks.
4. T2 gets the lock and reads **75**.

Limits: does **not** stop deadlocks and gives low concurrency.

#### 2. Pre-claiming lock protocol
- Before starting, the transaction **lists all locks it will need**.
- It starts only if **all** are granted; otherwise it waits (or rolls back).

Example: T1 needs X-lock on `orders` and S-lock on `customers` → both free → T1 runs. T2 also needs a lock on `orders` → waits until T1 finishes and releases everything.
- **Pro:** no deadlock (a transaction never holds some locks while waiting for others).
- **Con:** wasteful when many transactions compete; you must know all needed items in advance.

#### 3. Two-Phase Locking (2PL)
Every transaction has two phases:
1. **Growing phase** — may **take** locks, may not release any.
2. **Shrinking phase** — may **release** locks, may not take any new one.

The moment of the last lock taken is the **lock point**. Serial order = order of lock points.

```
number of
locks held
   ^           lock point
   |              /\
   |             /  \
   |            /    \
   |  growing  /      \  shrinking
   +------------------------------> time
```
2PL guarantees **conflict serializability**, but it can still have deadlocks and cascading rollbacks.

#### 4. Strict 2PL
- Follows 2PL **and** keeps all **exclusive (X) locks until commit/abort**.
- No one can read uncommitted data → **cascadeless** (and strict) schedules.

#### 5. Rigorous 2PL
- Keeps **all locks (S and X) until commit/abort**.
- Even stricter; transactions are serialized in **commit order**.

| Variant | Lock rule | Cascading rollback? | Deadlock? |
|---|---|---|---|
| Basic 2PL | grow, then shrink | possible | possible |
| Strict 2PL | X locks kept till commit | no | possible |
| Rigorous 2PL | all locks kept till commit | no | possible |
| Conservative 2PL (my addition) | take all locks at start (like pre-claiming) | possible | **no** |

Lock conversion (my addition): **upgrade** S → X is allowed only in the growing phase; **downgrade** X → S only in the shrinking phase.

### Problems with simple locking

Partial schedule (my own numbers):
```
Step   T1                   T2
1      lock-X(B)
2      read(B)
3      B := B - 50
4      write(B)
5                           lock-S(A)
6                           read(A)
7                           lock-S(B)   -> waits (T1 holds X on B)
8      lock-X(A)  -> waits (T2 holds S on A)
```

#### Deadlock
- T1 holds X on B and waits for A.
- T2 holds S on A and waits for B.
- Each waits for the other forever → **deadlock**. One of them must be rolled back.

```
   T1 --waits for A--> T2
    ^                   |
    +---waits for B-----+
```

#### Starvation
- T2 waits for an **X** lock on item Q.
- Meanwhile T3, T4, T5 ... keep getting **S** locks on Q (S is compatible with S).
- T2 may wait forever → **starvation**.
- Fix: the lock manager grants locks in **request order** (a new S request waits if an older X request is already queued).

**One line to remember:** 2PL = grow then shrink; strict 2PL holds X locks till commit (no cascading aborts); deadlock and starvation are still possible.

## ===== Graph-Based Concurrency Control Protocol =====
### Core idea
- When transactions touch the same items they can conflict.
- A graph-based protocol uses a **directed graph** to control this so execution stays **conflict serializable**.
  - **Nodes** = transactions.
  - **Edges** = conflicts / dependencies.
- Before granting a lock, the system checks the graph. If the new edge would make a **cycle**, that is a deadlock risk, and one transaction is rolled back.
- So the graph always stays **acyclic** → consistent.

### Properties
- **Deadlock-free** — cycles are not allowed.
- **Recoverability is not guaranteed** — cascading rollbacks can still happen.
- **More powerful than simple locking** — handles more complex dependencies.
- **Costly** — building and checking the graph is expensive in large databases.

### Partial ordering of data items
- First, a **partial order** is defined on all data items D = {d1, d2, ..., dn}.
- If di comes before dj (di → dj), any transaction that uses both must access **di first**.
- This order forms a DAG called the **database graph**.

### Tree protocol
The simplest graph-based protocol: the database graph is a **tree**. It gives conflict serializability and freedom from deadlock **without** being two-phase.

#### Rules
1. Only **exclusive (X) locks** are used (no S locks).
2. The **first lock** of a transaction can be on **any** node.
3. After that, a node can be locked **only if the transaction currently holds a lock on its parent**.
4. A node can be **unlocked at any time** (no two-phase rule).
5. A node that was unlocked **cannot be locked again** by the same transaction.

#### Example (my own tree and schedule)
```
            A
          /   \
         B     C
        / \     \
       D   E     F
```
```
Step   T1             T2             T3
1      lock-X(A)
2      lock-X(B)
3      unlock(A)
4                     lock-X(C)                  <- first lock, any node is fine
5                     lock-X(F)                  <- parent C is held
6                     unlock(C)
7      lock-X(D)                                 <- parent B is held
8      unlock(B)
9                                    lock-X(B)   <- first lock of T3
10                                   lock-X(E)   <- parent B is held
11     unlock(D)
12                                   unlock(E)
13                                   unlock(B)
14                    unlock(F)
```
Check the rules:
- T1 releases A at step 3 and later takes D → allowed (not two-phase).
- T1 could **not** lock A again after step 3 (no relocking).
- T3 could **not** lock E before holding B.
- Conflicts: only on B (T1 then T3) → edge T1 → T3. T2 touches different items.
- Equivalent serial order: **T1, T3** with T2 anywhere (e.g. T2, T1, T3). Conflict serializable ✓.

**Note:** the tree protocol is a good balance between concurrency and deadlock safety, useful for tree-shaped data like B+ tree indexes.

### Advantages
- **No deadlock** — locks follow the tree order, no cycles, no rollbacks for deadlock.
- **More concurrency** — locks can be released early, so less waiting than 2PL.
- **Accepts some schedules that 2PL rejects.**

### Disadvantages
- **No recoverability guarantee** — cascading rollbacks can happen unless handled separately (e.g. hold X locks till commit, or track commit dependencies).
- **Extra locks** — to reach a deep node you may have to lock ancestors you don't even use → more waiting and overhead.
- **Rejects some schedules that 2PL accepts.** (Neither protocol is a superset of the other.)

**In short:** tree protocol = lock parent before child, unlock anytime, never relock → deadlock-free and serializable, but not always recoverable.

## ===== Multiple Granularity Locking =====
**Granularity** = the size of the thing you lock (a whole database, a table, a page, a single row).
- Big locks → few locks to manage, but low concurrency.
- Small locks → high concurrency, but many locks to manage.

**Multiple granularity locking** lets a transaction lock at **any level** of a hierarchy, so it can pick the right size.

### Granularity hierarchy (tree)
```
                         DB                      level 1: database
                 /                \
               A1                  A2            level 2: areas
           /        \               |
         Fa          Fb             Fc           level 3: files (tables)
       /  |  \      /  \          /  \
     ra1 ra2 ra3  rb1  rb2      rc1  rc2         level 4: records (rows)
```
- Locking a node **implicitly locks all its descendants** in the same mode.
- Example: T1 locks file **Fc** in X mode → T1 has X access to **rc1, rc2** without locking each one.

Problem: before T2 locks the whole DB in S mode, how does it know that someone holds an X lock deep down on rc1? Searching the whole tree is slow. Solution → **intention locks**.

### Intention lock modes
An intention lock on a node says: "I am going to lock something **below** this node."

| Mode | Meaning |
|---|---|
| **IS** (intention-shared) | I will take S locks at a lower level. |
| **IX** (intention-exclusive) | I will take X (or S) locks at a lower level. |
| **S** (shared) | This node and its whole subtree are locked for reading. |
| **SIX** (shared + intention-exclusive) | Whole subtree locked in S, **and** I will take X locks on some lower nodes. |
| **X** (exclusive) | This node and its whole subtree are locked for writing. |

### Compatibility matrix
```
                 Lock already held
Requested    IS    IX    S     SIX   X
   IS        Y     Y     Y     Y     N
   IX        Y     Y     N     N     N
   S         Y     N     Y     N     N
   SIX       Y     N     N     N     N
   X         N     N     N     N     N
```
Tip: IS is the friendliest (only conflicts with X). X conflicts with everything.

### Protocol rules (transaction Ti)
1. Follow the **lock compatibility matrix**.
2. Lock the **root first**, in any mode.
3. To lock a node in **S or IS**, Ti must hold the **parent** in **IS or IX**.
4. To lock a node in **X, IX or SIX**, Ti must hold the **parent** in **IX or SIX**.
5. Ti follows **two-phase locking** (no new lock after it unlocks something).
6. A node can be unlocked only when Ti holds **no locks on its children**.

Key point: **locks are taken top-down (root → leaf) and released bottom-up (leaf → root).**

### Worked examples (using the tree above)
| Txn | Task | Locks taken (in order) |
|---|---|---|
| T1 | read record **ra2** | DB: IS → A1: IS → Fa: IS → ra2: **S** |
| T2 | update record **ra3** | DB: IX → A1: IX → Fa: IX → ra3: **X** |
| T3 | read **all** records of Fa | DB: IS → A1: IS → Fa: **S** |
| T4 | read the **whole** database | DB: **S** |

Which can run together?
1. **T1, T3, T4** → only IS and S locks → all compatible → run together.
2. **T1 and T2** → IS vs IX at DB, A1, Fa are compatible; leaves ra2 and ra3 are different → run together.
3. **T2 and T3** → at Fa, T2 holds IX and T3 wants S → IX vs S = **No** → cannot run together.
4. **T2 and T4** → at DB, T2 holds IX and T4 wants S → **No** → cannot run together.

### Benefits and limits
- **Benefit:** better concurrency and less locking overhead (lock big when you need a lot, small when you need a little).
- **Limit:** **deadlock is still possible** (it uses 2PL). Use deadlock prevention or detection techniques with it.

**One line to remember:** put intention locks (IS/IX/SIX) on every ancestor, then the real lock (S/X) on the target; lock top-down, unlock bottom-up.

## ===== Timestamp-Based Concurrency Control =====
A method that gives serializability **without locks**.
- Every transaction T gets a unique **timestamp TS(T)** when it enters the system.
- Smaller TS = **older** transaction.
- Conflicting operations must run in **timestamp order**: the result must look like the serial schedule "oldest first".

### Timestamp Ordering (TO) protocol
- Older transactions (smaller TS) get **priority**.
- Example: T1 enters at time 105 → TS(T1) = 105. T2 enters at time 110 → TS(T2) = 110. T1 is older, so the result must be as if **T1 ran before T2**.
- No locks → **no deadlock**.

### Features
- **Transaction priority**: older first.
- **Early conflict management**: the order is fixed when the transaction is **created**, not while it runs (lock-based protocols decide during execution).
- **Serializability**: the schedule is equivalent to the serial schedule in timestamp order.

### How it works
Each data item X keeps two values:
- **W_TS(X)** — the largest timestamp of any transaction that **wrote** X successfully.
- **R_TS(X)** — the largest timestamp of any transaction that **read** X successfully.

### Basic Timestamp Ordering
Every read and write of T is checked against these values. In the precedence graph all edges go from older (smaller TS) to younger, so there can be no cycle.

#### Read rule: T wants `R(X)`
1. If **W_TS(X) > TS(T)** → a **younger** transaction already wrote X. T would read a "future" value → **abort and roll back T**.
2. Else → allow the read, and set **R_TS(X) = max(R_TS(X), TS(T))**.

#### Write rule: T wants `W(X)`
1. If **R_TS(X) > TS(T)** → a younger transaction already read the old value; T's write comes too late → **abort T**.
2. If **W_TS(X) > TS(T)** → a younger transaction already wrote X → **abort T**.
3. Else → allow the write, and set **W_TS(X) = TS(T)**.

An aborted transaction restarts with a **new** (larger) timestamp.

#### Worked example
TS(T1) = 5, TS(T2) = 10. Start: R_TS(X) = W_TS(X) = 0.
```
Step  Operation   Check                               Result         R_TS(X) W_TS(X)
1     T1: R(X)    W_TS 0 <= 5                         allowed           5       0
2     T2: W(X)    R_TS 5 <= 10, W_TS 0 <= 10          allowed           5      10
3     T2: R(X)    W_TS 10 <= 10                       allowed          10      10
4     T1: W(X)    R_TS 10 > 5                         T1 ABORTED       10      10
```
T1 is older but tries to write after younger T2 already read and wrote X, so T1 is rolled back.

### Strict Timestamp Ordering
Basic TO can cause **cascading rollbacks** (a transaction may read a value from a transaction that later aborts). Strict TO fixes this by **delaying** instead of aborting at once.
- **Strict order**: an operation that would break the order (or read uncommitted data) waits.
- **No cascading rollbacks**: T waits until the older transaction that wrote X has **committed or aborted**.
- **Still conflict serializable.**

Rules:
- **Read R(X)**: allowed if W_TS(X) ≤ TS(T) **and** the transaction that last wrote X has **committed**. Otherwise wait.
- **Write W(X)**: allowed if R_TS(X) ≤ TS(T) **and** W_TS(X) ≤ TS(T) **and** all earlier readers/writers of X have **committed**. Otherwise wait.

### Advantages
- Conflict serializable — correct order.
- **Deadlock-free** — nobody waits for a lock (in Basic TO).
- Simple: decisions use only timestamps.
- No lock-manager overhead.
- Predictable order.

### Disadvantages
- **Cascading rollbacks** in Basic TO.
- **Starvation** — a transaction may be aborted and restarted again and again.
- Overhead of updating R_TS and W_TS on every read/write.
- Lower throughput when there are many conflicts (many aborts).
- Strict TO adds waiting (delays) in exchange for safety.

**One line to remember:** in timestamp ordering, if an older transaction arrives "too late" for an item that a younger one has already touched, the older one is rolled back.

## ===== Thomas Write Rule =====
- An improvement of **Basic Timestamp Ordering**, proposed by **R. H. Thomas (1979)**.
- Goal: **fewer useless rollbacks**, while keeping **view serializability**.
- Idea: if a write is already **outdated** (a younger transaction has written a newer value), just **ignore** the old write instead of aborting the transaction. The final database is the same anyway.

### Notation
- **TS(T)** — timestamp of T
- **R_TS(X)** — largest timestamp that read X
- **W_TS(X)** — largest timestamp that wrote X

### Write rules (T wants `W(X)`)
1. **R_TS(X) > TS(T)** → a younger transaction has **read** X. Writing now would change what it should have seen → **abort and roll back T**.
2. **W_TS(X) > TS(T)** → a younger transaction already **wrote** X. T's write is **obsolete** → **ignore the write**, T **continues**.
3. Otherwise → do the write, set **W_TS(X) = TS(T)**.

(Read rules are the same as Basic TO.)

### Example: ignoring an outdated write
TS(T1) = 10 (older), TS(T2) = 20 (younger).
```
Step   T1 (TS=10)     T2 (TS=20)      What happens
1      R(A)                           R_TS(A) = 10
2                     W(A)            allowed, W_TS(A) = 20
3                     Commit
4      W(A)                           R_TS(A)=10 is not > 10 -> rule 1 no
                                      W_TS(A)=20 > 10        -> rule 2: IGNORE
5      Commit
```
- **Basic TO**: step 4 aborts T1.
- **Thomas write rule**: step 4 is skipped, T1 continues and commits.
- Why is that safe? In the serial order T1 → T2, T2's write of A would overwrite T1's write anyway. Nobody read T1's value. So dropping it changes nothing.

### View serializable but not conflict serializable
The same schedule `R1(A), W2(A), W1(A)` is:
- **Not conflict serializable**: R1(A) → W2(A) gives T1 → T2; W2(A) → W1(A) gives T2 → T1 → cycle.
- **View serializable**: equal to T1, T2 (T1 reads the initial A, and the final write of A — after ignoring W1 — is by T2).

So Thomas write rule guarantees **view serializability**, not always conflict serializability.

### Basic TO vs Thomas write rule
| Point | Basic TO | Thomas write rule |
|---|---|---|
| Basis | Strict TS checks on reads and writes | Same, but outdated writes are ignored |
| Outdated write | Transaction **aborted** | Write **ignored** |
| Serializability | Conflict serializable | View serializable |
| Concurrency | Lower (more rollbacks) | Higher (fewer rollbacks) |
| Throughput | Lower | Higher |

### Pros and cons
- **Pros:** fewer aborts, more concurrency and throughput, no restart for transactions that only wrote an obsolete value.
- **Cons:** only guarantees view serializability, not conflict serializability.

**One line to remember:** Thomas write rule = "if a younger transaction already wrote it, throw away my old write and keep going."

## ===== Timestamps and Deadlock Prevention Schemes =====
A **deadlock** is when two or more transactions wait for each other forever. Timestamps can be used to **prevent** deadlocks by deciding who waits and who is rolled back.

### Timestamps
- A **timestamp** is a unique number given to a transaction when it **starts**.
- **Older** transaction → **smaller** timestamp. **Newer** → **larger**.
- Two ways to generate one:
  1. **Counter** — a number that goes up by 1 for each new transaction.
  2. **System clock** — the current date and time.
- Timestamps keep the execution order consistent with a serial order.

### Timestamp-based scheduling
- When a transaction asks for an item, its timestamp is compared with the timestamp of the transaction that last used (or holds) the item.
- Access is not always granted; a transaction that breaks the order may be rolled back.
- Usually the **younger** transaction is rolled back.

### Timestamp-based deadlock prevention
Waiting is allowed **only in one direction** (only old→young or only young→old), so a cycle of waits can never form. Two schemes:

#### 1. Wait-Die (non-preemptive)
Ti asks for an item held by Tj:
- If **Ti is older** (TS(Ti) < TS(Tj)) → Ti **waits**.
- If **Ti is younger** → Ti **dies** (is rolled back) and restarts later **with its original timestamp**.

Example: TS(Asha's txn T1) = 10, TS(Ravi's txn T2) = 20.
- T1 asks for an item held by T2 → T1 is older → **T1 waits**.
- T2 asks for an item held by T1 → T2 is younger → **T2 dies**, restarts later with TS 20.

Only older waits for younger → no cycle → no deadlock.

#### 2. Wound-Wait (preemptive)
Ti asks for an item held by Tj:
- If **Ti is older** → Ti **wounds** Tj: Tj is rolled back (restarts later with its original timestamp), Ti gets the item.
- If **Ti is younger** → Ti **waits**.

Example with the same TS:
- T1 (10) asks for an item held by T2 (20) → T1 older → **T2 is rolled back**.
- T2 (20) asks for an item held by T1 (10) → T2 younger → **T2 waits**.

Older transactions **never wait**.

Why keep the **original timestamp** on restart? The restarted transaction gets older over time, so finally it becomes the oldest and cannot be killed again → **no starvation**.

#### Comparison
| Point | Wait-Die | Wound-Wait |
|---|---|---|
| Who waits? | Older waits for younger | Younger waits for older |
| Who is rolled back? | Younger (it "dies" itself) | Younger (it is "wounded" by older) |
| Style | Less aggressive (non-preemptive) | More aggressive (preemptive) |
| Number of rollbacks | Fewer restarts (as given on the topic page) | More restarts (as given on the topic page) |
| Starvation risk | Possible — an old transaction may keep waiting | Less likely — old transactions never wait |

Note (my addition): many textbooks say the opposite about restart counts — in Wait-Die a young transaction may die **again and again** while the old one still holds the item, so Wait-Die often has **more** rollbacks. Both views appear in exams; explain your reasoning.

**Key idea:** in both schemes **only the younger transaction is ever rolled back**.

### Deadlock prevention without timestamps
#### No-Wait
- If a lock is not free **right now**, abort the transaction and restart later.
- No one ever waits → no deadlock.
- Downside: lots of needless restarts → poor performance.

#### Cautious Waiting
Ti asks for an item held by Tj:
- If **Tj is not waiting** for anything → Ti may wait.
- If **Tj is itself waiting** → abort Ti (otherwise a chain/cycle could form).
- Fewer aborts than No-Wait, still deadlock-free.

### Deadlock detection: wait-for graph (WFG)
Used when we **allow** deadlocks and then find them.
- **Nodes** = transactions.
- **Edge Ti → Tj** = Ti is waiting for an item held by Tj.
- A **cycle** = deadlock.
- Fix: choose a **victim** in the cycle and abort it.

```
   T1 ----> T2
    ^        |
    |        v
    +------ T3        cycle T1 -> T2 -> T3 -> T1  => deadlock
```
PostgreSQL uses detection: after waiting `deadlock_timeout` (1 s by default) it checks the wait-for graph and aborts one transaction with `ERROR: deadlock detected` (my addition, demo below).

### Starvation
- A transaction **starves** when it waits forever because others are always chosen first.
- Common cause: repeated aborts/restarts, or an old transaction that keeps waiting (Wait-Die).
- Fix: **First-Come-First-Serve (FCFS)** queue — serve requests in arrival order; also keep the original timestamp on restart.

### Role of the concurrency control manager
- Schedule transactions fairly.
- Avoid both deadlock and starvation.
- Keep serializability, isolation and consistency.
- Tools: timestamps, lock manager, wait-for graphs, FCFS queues.

**One line to remember:** Wait-Die: old waits, young dies. Wound-Wait: old wounds, young waits. Younger is always the one rolled back.

## ===== Log-Based Recovery =====
After a crash the DBMS must bring data back to a correct state. **Log-based recovery** does this with a **log** kept on **stable storage**.
- Every operation is written to the log **before** it is applied to the database (this is the **write-ahead logging** rule).

### Log records
A **log** is a sequence of records describing what each transaction did.

Example: transaction T1 changes student Neha's city from Pune to Jaipur.
| Record | Format | Example |
|---|---|---|
| **Start** | `<Tn, Start>` | `<T1, Start>` |
| **Update** | `<Tn, Item, Old_Value, New_Value>` | `<T1, City, Pune, Jaipur>` |
| **Commit** | `<Tn, Commit>` | `<T1, Commit>` |
| **Abort** | `<Tn, Abort>` | `<T1, Abort>` |

After a crash the log tells the DBMS which transactions to **roll back** and which to **redo**.

### Undo and Redo
#### Undo
- Cancels the changes of a transaction that did **not commit**.
- Needed because its changed ("dirty") pages may already be on disk.
- Uses the **old value** from the log.
- Example: Karan's balance is 800. T1 sets it to 900, then fails before commit. Undo puts back **800** and writes `<T1, Abort>`.

#### Redo
- Re-applies the changes of a transaction that **did commit**.
- Needed because committed changes may still have been only in memory when the crash happened.
- Uses the **new value** from the log.
- Example: Neha's balance is 300. T2 sets it to 350 and commits, then the system crashes before the page reaches disk. Redo writes **350**.

#### Combined example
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

### Two ways to modify the database
#### 1. Immediate modification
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

#### 2. Deferred modification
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

### Recovery using log records
After a crash:
1. **Undo** every transaction that has `<Start>` but no `<Commit>` / `<Abort>`.
2. **Redo** every transaction that has both `<Start>` and `<Commit>`.

### Recovery using checkpoints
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

### Advantages
- **Durability** — committed work survives crashes.
- **Faster recovery** — replaying the log is usually quicker than restoring full copies.
- **Incremental backup** — only changes since the last backup need to be saved.
- **Less corruption risk** — partial transactions are cleaned up.

### Disadvantages
- **Overhead** — writing logs costs time.
- **Complexity** — log management must be done carefully.
- **Storage** — logs grow large with many transactions.
- **Time** — replaying a long log can be slow (checkpoints help).

PostgreSQL's log is called the **WAL** (write-ahead log), kept in the `pg_wal` folder (my addition).

**One line to remember:** log first, data later; after a crash, redo the committed and undo the uncommitted.

## ===== Types of OLAP Systems =====
**OLAP (Online Analytical Processing)** is software for **analysing** large data collected from many sources. It uses a **multidimensional model** (a "cube"), e.g. sales by **region × product × month**.

(Why in this section? OLTP = many small transactions — the topic of this file. OLAP = big read-only analysis. They are opposites.) (my addition)

### Main OLAP servers
1. Relational OLAP (ROLAP)
2. Multidimensional OLAP (MOLAP)
3. Hybrid OLAP (HOLAP)
4. Transparent OLAP (TOLAP)

#### 1. ROLAP — relational, star schema
- Shows data as multidimensional **without** storing it as a cube.
- Data stays in **normal relational tables** (often a star schema) and is queried with **SQL**.
- **Slice / dice** = just add `WHERE` conditions.
- Scales to **very large** data, because relational databases are good at that.

```
            +-----------+
            | dim_time  |
            +-----+-----+
                  |
+-----------+  +--+--------+  +-------------+
| dim_store |--| fact_sales|--| dim_product |
+-----------+  +-----------+  +-------------+
```

#### 2. MOLAP — multidimensional, cube
- Data is stored on disk in a special **multidimensional array**.
- Each **cell** = one combination of dimension values, holding a **measure** (fact), e.g. qty sold.
- Cells are laid out in a fixed order, so the DB jumps directly to a cell (fast random access).
- ROLAP stores only rows that exist (non-zero facts). MOLAP has a cell for **every** combination, so many cells are empty → the array is **sparse**. Indexing and hashing are used to handle this.
- Strengths: very fast reads, great for slice and dice, heavy calculations are **pre-computed** when the cube is built.

```
               product
             Pen  Book
region North [10]  [5]
       South [ 7]  [3]     <- one 2-D layer of the cube (third axis: month)
```

#### 3. HOLAP — hybrid
- Mix of ROLAP and MOLAP.
- **Detailed** data stays in relational tables (scales like ROLAP).
- **Summaries** are kept in cubes (fast like MOLAP).
- Cubes are smaller than in pure MOLAP.

#### 4. TOLAP — transparent
- Works **directly** on an existing RDBMS.
- Users get OLAP features **without moving data** into a separate OLAP system.
- Tight link between OLAP and the normal relational database.

### Other kinds of OLAP
| Type | Idea |
|---|---|
| **Web OLAP (WOLAP)** | Used through a **browser**; 3-tier (client, middleware, DB server); nothing to install. |
| **Desktop OLAP (DOLAP)** | User downloads a slice of data and analyses it **locally**; cheap, limited features. |
| **Mobile OLAP** | Analysis from **phones/tablets** over wireless. (Don't confuse its short name with Multidimensional OLAP.) |
| **Spatial OLAP (SOLAP)** | OLAP + **GIS** (maps); handles text, image and map (vector) data in one interface. |
| **Real-time OLAP** | OLTP + OLAP together; analysis as data changes; unified view across sources; supports prediction. (Don't confuse with Relational OLAP.) |
| **Cloud OLAP (COLAP)** | Hosted in the **cloud**; no own servers; scalable, cheap, highly available, built-in disaster recovery. |
| **Big Data OLAP (BOLAP)** | Works on huge data from platforms like **Hadoop**; complex queries at scale. |
| **In-memory OLAP (IOLAP)** | Keeps data in **RAM** for very fast, real-time analysis, data mining and prediction. |

### Quick comparison (my addition)
| Point | ROLAP | MOLAP | HOLAP |
|---|---|---|---|
| Storage | Relational tables | Cube arrays | Detail in tables, summary in cube |
| Speed | Slower | Fastest | In between |
| Data size | Very large | Limited | Large |
| Pre-computation | Little | Heavy | Summaries only |

### Advantages
- Fast answers to queries.
- Handles big, complex queries quickly.
- Multidimensional analysis (by time, region, product ...).
- Flexible: you can define dimensions, hierarchies and calculations.
- Helps take better business decisions.

### Disadvantages
- Complex to set up; needs special skills.
- Multidimensional storage needs a lot of space.
- Not meant for transaction processing (bad for OLTP work).
- Can slow down with extremely large data.

**One line to remember:** ROLAP = SQL on tables, MOLAP = pre-built cube, HOLAP = both.

## ===== Transactions in PostgreSQL (my addition) =====
All `sql` blocks below were run on PostgreSQL 17. The two-session demos are timelines (they need two terminals).

### BEGIN / COMMIT / ROLLBACK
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

### SAVEPOINT (partial rollback)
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

### Atomicity + consistency: a CHECK failure cancels the whole transfer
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

### SELECT ... FOR UPDATE (row lock = exclusive lock)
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

### Isolation levels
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

### Two-session demo: Postgres never gives a dirty read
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

### Two-session demo: non-repeatable read (READ COMMITTED)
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

### Two-session demo: lost update blocked by REPEATABLE READ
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

### Two-session demo: deadlock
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

### Precedence graph check in SQL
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

### ROLAP in plain SQL: slice and CUBE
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
