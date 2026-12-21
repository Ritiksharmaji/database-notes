# Multiple Granularity Locking
> Part of **Transactions and Concurrency Control** (GeeksforGeeks DBMS tutorial, section 6). Notes are in my own words.

**Granularity** = the size of the thing you lock (a whole database, a table, a page, a single row).
- Big locks → few locks to manage, but low concurrency.
- Small locks → high concurrency, but many locks to manage.

**Multiple granularity locking** lets a transaction lock at **any level** of a hierarchy, so it can pick the right size.

## Granularity hierarchy (tree)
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

## Intention lock modes
An intention lock on a node says: "I am going to lock something **below** this node."

| Mode | Meaning |
|---|---|
| **IS** (intention-shared) | I will take S locks at a lower level. |
| **IX** (intention-exclusive) | I will take X (or S) locks at a lower level. |
| **S** (shared) | This node and its whole subtree are locked for reading. |
| **SIX** (shared + intention-exclusive) | Whole subtree locked in S, **and** I will take X locks on some lower nodes. |
| **X** (exclusive) | This node and its whole subtree are locked for writing. |

## Compatibility matrix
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

## Protocol rules (transaction Ti)
1. Follow the **lock compatibility matrix**.
2. Lock the **root first**, in any mode.
3. To lock a node in **S or IS**, Ti must hold the **parent** in **IS or IX**.
4. To lock a node in **X, IX or SIX**, Ti must hold the **parent** in **IX or SIX**.
5. Ti follows **two-phase locking** (no new lock after it unlocks something).
6. A node can be unlocked only when Ti holds **no locks on its children**.

Key point: **locks are taken top-down (root → leaf) and released bottom-up (leaf → root).**

## Worked examples (using the tree above)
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

## Benefits and limits
- **Benefit:** better concurrency and less locking overhead (lock big when you need a lot, small when you need a little).
- **Limit:** **deadlock is still possible** (it uses 2PL). Use deadlock prevention or detection techniques with it.

**One line to remember:** put intention locks (IS/IX/SIX) on every ancestor, then the real lock (S/X) on the target; lock top-down, unlock bottom-up.

---
← [Graph-Based Concurrency Control Protocol](05-graph-based-concurrency-control-protocol.md) | [Section overview](README.md) · [Quick view](notes.md) | [Timestamp-Based Concurrency Control](07-timestamp-based-concurrency-control.md) →
