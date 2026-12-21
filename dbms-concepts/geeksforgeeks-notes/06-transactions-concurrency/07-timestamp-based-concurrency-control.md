# Timestamp-Based Concurrency Control
> Part of **Transactions and Concurrency Control** (GeeksforGeeks DBMS tutorial, section 6). Notes are in my own words.

A method that gives serializability **without locks**.
- Every transaction T gets a unique **timestamp TS(T)** when it enters the system.
- Smaller TS = **older** transaction.
- Conflicting operations must run in **timestamp order**: the result must look like the serial schedule "oldest first".

## Timestamp Ordering (TO) protocol
- Older transactions (smaller TS) get **priority**.
- Example: T1 enters at time 105 → TS(T1) = 105. T2 enters at time 110 → TS(T2) = 110. T1 is older, so the result must be as if **T1 ran before T2**.
- No locks → **no deadlock**.

## Features
- **Transaction priority**: older first.
- **Early conflict management**: the order is fixed when the transaction is **created**, not while it runs (lock-based protocols decide during execution).
- **Serializability**: the schedule is equivalent to the serial schedule in timestamp order.

## How it works
Each data item X keeps two values:
- **W_TS(X)** — the largest timestamp of any transaction that **wrote** X successfully.
- **R_TS(X)** — the largest timestamp of any transaction that **read** X successfully.

## Basic Timestamp Ordering
Every read and write of T is checked against these values. In the precedence graph all edges go from older (smaller TS) to younger, so there can be no cycle.

### Read rule: T wants `R(X)`
1. If **W_TS(X) > TS(T)** → a **younger** transaction already wrote X. T would read a "future" value → **abort and roll back T**.
2. Else → allow the read, and set **R_TS(X) = max(R_TS(X), TS(T))**.

### Write rule: T wants `W(X)`
1. If **R_TS(X) > TS(T)** → a younger transaction already read the old value; T's write comes too late → **abort T**.
2. If **W_TS(X) > TS(T)** → a younger transaction already wrote X → **abort T**.
3. Else → allow the write, and set **W_TS(X) = TS(T)**.

An aborted transaction restarts with a **new** (larger) timestamp.

### Worked example
TS(T1) = 5, TS(T2) = 10. Start: R_TS(X) = W_TS(X) = 0.
```
Step  Operation   Check                               Result         R_TS(X) W_TS(X)
1     T1: R(X)    W_TS 0 <= 5                         allowed           5       0
2     T2: W(X)    R_TS 5 <= 10, W_TS 0 <= 10          allowed           5      10
3     T2: R(X)    W_TS 10 <= 10                       allowed          10      10
4     T1: W(X)    R_TS 10 > 5                         T1 ABORTED       10      10
```
T1 is older but tries to write after younger T2 already read and wrote X, so T1 is rolled back.

## Strict Timestamp Ordering
Basic TO can cause **cascading rollbacks** (a transaction may read a value from a transaction that later aborts). Strict TO fixes this by **delaying** instead of aborting at once.
- **Strict order**: an operation that would break the order (or read uncommitted data) waits.
- **No cascading rollbacks**: T waits until the older transaction that wrote X has **committed or aborted**.
- **Still conflict serializable.**

Rules:
- **Read R(X)**: allowed if W_TS(X) ≤ TS(T) **and** the transaction that last wrote X has **committed**. Otherwise wait.
- **Write W(X)**: allowed if R_TS(X) ≤ TS(T) **and** W_TS(X) ≤ TS(T) **and** all earlier readers/writers of X have **committed**. Otherwise wait.

## Advantages
- Conflict serializable — correct order.
- **Deadlock-free** — nobody waits for a lock (in Basic TO).
- Simple: decisions use only timestamps.
- No lock-manager overhead.
- Predictable order.

## Disadvantages
- **Cascading rollbacks** in Basic TO.
- **Starvation** — a transaction may be aborted and restarted again and again.
- Overhead of updating R_TS and W_TS on every read/write.
- Lower throughput when there are many conflicts (many aborts).
- Strict TO adds waiting (delays) in exchange for safety.

**One line to remember:** in timestamp ordering, if an older transaction arrives "too late" for an item that a younger one has already touched, the older one is rolled back.

---
← [Multiple Granularity Locking](06-multiple-granularity-locking.md) | [Section overview](README.md) · [Quick view](notes.md) | [Thomas Write Rule](08-thomas-write-rule.md) →
