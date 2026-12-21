# Graph-Based Concurrency Control Protocol
> Part of **Transactions and Concurrency Control** (GeeksforGeeks DBMS tutorial, section 6). Notes are in my own words.

## Core idea
- When transactions touch the same items they can conflict.
- A graph-based protocol uses a **directed graph** to control this so execution stays **conflict serializable**.
  - **Nodes** = transactions.
  - **Edges** = conflicts / dependencies.
- Before granting a lock, the system checks the graph. If the new edge would make a **cycle**, that is a deadlock risk, and one transaction is rolled back.
- So the graph always stays **acyclic** → consistent.

## Properties
- **Deadlock-free** — cycles are not allowed.
- **Recoverability is not guaranteed** — cascading rollbacks can still happen.
- **More powerful than simple locking** — handles more complex dependencies.
- **Costly** — building and checking the graph is expensive in large databases.

## Partial ordering of data items
- First, a **partial order** is defined on all data items D = {d1, d2, ..., dn}.
- If di comes before dj (di → dj), any transaction that uses both must access **di first**.
- This order forms a DAG called the **database graph**.

## Tree protocol
The simplest graph-based protocol: the database graph is a **tree**. It gives conflict serializability and freedom from deadlock **without** being two-phase.

### Rules
1. Only **exclusive (X) locks** are used (no S locks).
2. The **first lock** of a transaction can be on **any** node.
3. After that, a node can be locked **only if the transaction currently holds a lock on its parent**.
4. A node can be **unlocked at any time** (no two-phase rule).
5. A node that was unlocked **cannot be locked again** by the same transaction.

### Example (my own tree and schedule)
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

## Advantages
- **No deadlock** — locks follow the tree order, no cycles, no rollbacks for deadlock.
- **More concurrency** — locks can be released early, so less waiting than 2PL.
- **Accepts some schedules that 2PL rejects.**

## Disadvantages
- **No recoverability guarantee** — cascading rollbacks can happen unless handled separately (e.g. hold X locks till commit, or track commit dependencies).
- **Extra locks** — to reach a deep node you may have to lock ancestors you don't even use → more waiting and overhead.
- **Rejects some schedules that 2PL accepts.** (Neither protocol is a superset of the other.)

**In short:** tree protocol = lock parent before child, unlock anytime, never relock → deadlock-free and serializable, but not always recoverable.

---
← [Lock-Based Concurrency Control Protocol](04-lock-based-concurrency-control-protocol.md) | [Section overview](README.md) · [Quick view](notes.md) | [Multiple Granularity Locking](06-multiple-granularity-locking.md) →
