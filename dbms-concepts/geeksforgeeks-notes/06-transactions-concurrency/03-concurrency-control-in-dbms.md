# Concurrency Control in DBMS
> Part of **Transactions and Concurrency Control** (GeeksforGeeks DBMS tutorial, section 6). Notes are in my own words.

**Concurrency control** is the part of the DBMS that lets many transactions run **at the same time** while still keeping the **ACID** properties.

It protects against:
- conflicting operations on shared data,
- the database ending in an inconsistent state,
- lost or wrong updates.

Main tools: **locking** and **timestamp ordering**.

## Why we need it
- To stop simultaneous transactions from clashing.
- To keep data correct when many users work together.
- To avoid dirty reads, lost updates and inconsistent reads.

Example:
- **Without control**: Asha and Ravi both edit the same product price; the later save silently overwrites the earlier one.
- **With control**: a lock (or timestamp rule) forces the two updates into a proper order.

## Concurrency problems
1. **Dirty read** — reading a value that is not committed yet and may be rolled back.
2. **Lost update** — two updates on the same item; one overwrites the other.
3. **Inconsistent read** — reading the same item twice in one transaction and getting different values because someone changed it in between.

(See the table in "Transaction Basics" for examples.)

## Concurrency control protocols
A **protocol** is a set of rules that every transaction follows so that the schedule stays correct.

### Lock-based
- A transaction must take a **lock** before using an item.
- **Shared lock** for reading, **exclusive lock** for writing.
- Gives serializability.
- Example: **Two-Phase Locking (2PL)** — once a transaction releases any lock, it may not take a new one.

### Timestamp-based
- Each transaction gets a **timestamp** (usually its start time).
- Conflicting operations are run in **timestamp order**.

Details of both are in the next topics.

## Recoverable and cascadeless schedules
Concurrency control also controls **when** a transaction may commit or read.
- **Recoverable**: a transaction commits only after every transaction it read from has committed. Strict 2PL gives this because writers keep their locks until commit.
- **Cascadeless**: a transaction reads an item only after the writer has committed, so one failure does not force others to roll back.

## Advantages
1. **Less waiting** — transactions run together instead of queueing.
2. **Better response time** — users get answers faster.
3. **Better resource use** — CPU, disk and DB are shared well.
4. **Higher efficiency** — more transactions finished per second (throughput).

## Disadvantages
1. **Overhead** — managing locks or timestamps costs CPU and memory.
2. **Deadlocks** — transactions may wait for each other in a circle.
3. **Less concurrency** — locks can make others wait.
4. **Complexity** — hard to build, especially in distributed systems.
5. **Temporary inconsistency** — rollbacks or long waits may show old data for a while.

**In short:** concurrency control = let transactions overlap, but make the final result look like they ran one by one.

---
← [ACID Properties](02-acid-properties.md) | [Section overview](README.md) · [Quick view](notes.md) | [Lock-Based Concurrency Control Protocol](04-lock-based-concurrency-control-protocol.md) →
