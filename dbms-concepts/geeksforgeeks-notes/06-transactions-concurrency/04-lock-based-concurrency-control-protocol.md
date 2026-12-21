# Lock-Based Concurrency Control Protocol
> Part of **Transactions and Concurrency Control** (GeeksforGeeks DBMS tutorial, section 6). Notes are in my own words.

A **lock** is a flag on a data item that says who may use it right now. A transaction must get a **read lock or write lock** before it reads or writes an item. Locks prevent lost updates and dirty reads and are the most common way to get serializability.

## Types of locks
| Lock | Request | Allows | Can many transactions hold it? |
|---|---|---|---|
| **Shared (S)** — read lock | `lock-S(A)` | Read only | **Yes** |
| **Exclusive (X)** — write lock | `lock-X(A)` | Read and write | **No**, only one |

## Rules of locking
- If T holds a **shared** lock on A: T can read A but not change it. Others may also take shared locks on A, but **not** an exclusive lock.
- If T holds an **exclusive** lock on A: T can read and change A. No one else can take **any** lock on A.

## Lock compatibility matrix
A request is granted only if it is compatible with locks **other** transactions already hold. Otherwise the requester **waits** until those locks are released.

```
                 Lock already held by another txn
Requested         S            X
    S            YES           NO
    X            NO            NO
```

## Types of lock-based protocols

### 1. Simplistic lock protocol
- Lock an item before insert/update/delete, unlock it when the operation is done.

Example (marks of Asha = 60):
1. T1 takes `lock-X(marks)` and changes 60 → 75.
2. T2 asks for `lock-S(marks)` to read it → must **wait**.
3. T1 finishes and unlocks.
4. T2 gets the lock and reads **75**.

Limits: does **not** stop deadlocks and gives low concurrency.

### 2. Pre-claiming lock protocol
- Before starting, the transaction **lists all locks it will need**.
- It starts only if **all** are granted; otherwise it waits (or rolls back).

Example: T1 needs X-lock on `orders` and S-lock on `customers` → both free → T1 runs. T2 also needs a lock on `orders` → waits until T1 finishes and releases everything.
- **Pro:** no deadlock (a transaction never holds some locks while waiting for others).
- **Con:** wasteful when many transactions compete; you must know all needed items in advance.

### 3. Two-Phase Locking (2PL)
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

### 4. Strict 2PL
- Follows 2PL **and** keeps all **exclusive (X) locks until commit/abort**.
- No one can read uncommitted data → **cascadeless** (and strict) schedules.

### 5. Rigorous 2PL
- Keeps **all locks (S and X) until commit/abort**.
- Even stricter; transactions are serialized in **commit order**.

| Variant | Lock rule | Cascading rollback? | Deadlock? |
|---|---|---|---|
| Basic 2PL | grow, then shrink | possible | possible |
| Strict 2PL | X locks kept till commit | no | possible |
| Rigorous 2PL | all locks kept till commit | no | possible |
| Conservative 2PL (my addition) | take all locks at start (like pre-claiming) | possible | **no** |

Lock conversion (my addition): **upgrade** S → X is allowed only in the growing phase; **downgrade** X → S only in the shrinking phase.

## Problems with simple locking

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

### Deadlock
- T1 holds X on B and waits for A.
- T2 holds S on A and waits for B.
- Each waits for the other forever → **deadlock**. One of them must be rolled back.

```
   T1 --waits for A--> T2
    ^                   |
    +---waits for B-----+
```

### Starvation
- T2 waits for an **X** lock on item Q.
- Meanwhile T3, T4, T5 ... keep getting **S** locks on Q (S is compatible with S).
- T2 may wait forever → **starvation**.
- Fix: the lock manager grants locks in **request order** (a new S request waits if an older X request is already queued).

**One line to remember:** 2PL = grow then shrink; strict 2PL holds X locks till commit (no cascading aborts); deadlock and starvation are still possible.

---
← [Concurrency Control in DBMS](03-concurrency-control-in-dbms.md) | [Section overview](README.md) · [Quick view](notes.md) | [Graph-Based Concurrency Control Protocol](05-graph-based-concurrency-control-protocol.md) →
