# Timestamps and Deadlock Prevention Schemes
> Part of **Transactions and Concurrency Control** (GeeksforGeeks DBMS tutorial, section 6). Notes are in my own words.

A **deadlock** is when two or more transactions wait for each other forever. Timestamps can be used to **prevent** deadlocks by deciding who waits and who is rolled back.

## Timestamps
- A **timestamp** is a unique number given to a transaction when it **starts**.
- **Older** transaction → **smaller** timestamp. **Newer** → **larger**.
- Two ways to generate one:
  1. **Counter** — a number that goes up by 1 for each new transaction.
  2. **System clock** — the current date and time.
- Timestamps keep the execution order consistent with a serial order.

## Timestamp-based scheduling
- When a transaction asks for an item, its timestamp is compared with the timestamp of the transaction that last used (or holds) the item.
- Access is not always granted; a transaction that breaks the order may be rolled back.
- Usually the **younger** transaction is rolled back.

## Timestamp-based deadlock prevention
Waiting is allowed **only in one direction** (only old→young or only young→old), so a cycle of waits can never form. Two schemes:

### 1. Wait-Die (non-preemptive)
Ti asks for an item held by Tj:
- If **Ti is older** (TS(Ti) < TS(Tj)) → Ti **waits**.
- If **Ti is younger** → Ti **dies** (is rolled back) and restarts later **with its original timestamp**.

Example: TS(Asha's txn T1) = 10, TS(Ravi's txn T2) = 20.
- T1 asks for an item held by T2 → T1 is older → **T1 waits**.
- T2 asks for an item held by T1 → T2 is younger → **T2 dies**, restarts later with TS 20.

Only older waits for younger → no cycle → no deadlock.

### 2. Wound-Wait (preemptive)
Ti asks for an item held by Tj:
- If **Ti is older** → Ti **wounds** Tj: Tj is rolled back (restarts later with its original timestamp), Ti gets the item.
- If **Ti is younger** → Ti **waits**.

Example with the same TS:
- T1 (10) asks for an item held by T2 (20) → T1 older → **T2 is rolled back**.
- T2 (20) asks for an item held by T1 (10) → T2 younger → **T2 waits**.

Older transactions **never wait**.

Why keep the **original timestamp** on restart? The restarted transaction gets older over time, so finally it becomes the oldest and cannot be killed again → **no starvation**.

### Comparison
| Point | Wait-Die | Wound-Wait |
|---|---|---|
| Who waits? | Older waits for younger | Younger waits for older |
| Who is rolled back? | Younger (it "dies" itself) | Younger (it is "wounded" by older) |
| Style | Less aggressive (non-preemptive) | More aggressive (preemptive) |
| Number of rollbacks | Fewer restarts (as given on the topic page) | More restarts (as given on the topic page) |
| Starvation risk | Possible — an old transaction may keep waiting | Less likely — old transactions never wait |

Note (my addition): many textbooks say the opposite about restart counts — in Wait-Die a young transaction may die **again and again** while the old one still holds the item, so Wait-Die often has **more** rollbacks. Both views appear in exams; explain your reasoning.

**Key idea:** in both schemes **only the younger transaction is ever rolled back**.

## Deadlock prevention without timestamps
### No-Wait
- If a lock is not free **right now**, abort the transaction and restart later.
- No one ever waits → no deadlock.
- Downside: lots of needless restarts → poor performance.

### Cautious Waiting
Ti asks for an item held by Tj:
- If **Tj is not waiting** for anything → Ti may wait.
- If **Tj is itself waiting** → abort Ti (otherwise a chain/cycle could form).
- Fewer aborts than No-Wait, still deadlock-free.

## Deadlock detection: wait-for graph (WFG)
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

## Starvation
- A transaction **starves** when it waits forever because others are always chosen first.
- Common cause: repeated aborts/restarts, or an old transaction that keeps waiting (Wait-Die).
- Fix: **First-Come-First-Serve (FCFS)** queue — serve requests in arrival order; also keep the original timestamp on restart.

## Role of the concurrency control manager
- Schedule transactions fairly.
- Avoid both deadlock and starvation.
- Keep serializability, isolation and consistency.
- Tools: timestamps, lock manager, wait-for graphs, FCFS queues.

**One line to remember:** Wait-Die: old waits, young dies. Wound-Wait: old wounds, young waits. Younger is always the one rolled back.

---
← [Thomas Write Rule](08-thomas-write-rule.md) | [Section overview](README.md) · [Quick view](notes.md) | [Log-Based Recovery](10-log-based-recovery.md) →
