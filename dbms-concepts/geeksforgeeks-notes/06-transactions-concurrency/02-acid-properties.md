# ACID Properties
> Part of **Transactions and Concurrency Control** (GeeksforGeeks DBMS tutorial, section 6). Notes are in my own words.

A transaction reads and changes data. The **ACID** properties keep it correct and reliable, even when something crashes.

## 1. Atomicity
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

## 2. Consistency
- The database must be in a **valid state before and after** each transaction.
- Valid = all rules hold: primary keys, foreign keys, CHECK constraints, business rules.
- A transaction that would break a rule is rolled back.

Example: total money in the bank must stay the same during a transfer.
```
Before: Asha 500 + Ravi 200 = 700
After : Asha 400 + Ravi 300 = 700   ✓ consistent
```
If only the debit happened (400 + 200 = 600), the total is wrong, so the transaction must be rolled back.

## 3. Isolation
- Transactions running at the same time must **not disturb each other**.
- Changes of one transaction are **not visible** to others until it commits.
- The result of running them together must be the **same as running them one after another**.
- Isolation prevents: **dirty reads**, **non-repeatable reads**, **phantom reads**.

Example: Accounts X = 500, Y = 500 (total 1000).
- T moves 50 from X to Y: X becomes 450, then Y becomes 550.
- T' calculates X + Y while T is in the middle.
- Without isolation, T' may read X = 450 and Y = 500 → total **950** (wrong).
- With isolation, T' sees only committed values → total **1000**.

## 4. Durability
- Once a transaction **commits**, its changes stay, **even if the system crashes** right after.
- Changes (or the log of them) are stored on **non-volatile storage** (disk), so the DB can recover the last committed state.

Example: Neha's transfer commits, and one second later the power goes off. After restart the transfer is still there.

## How ACID shapes the DBMS
| Area | How ACID helps |
|---|---|
| **Data integrity** | No partial updates; the DB only moves from one valid state to another. |
| **Concurrency control** | Isolation stops lost updates, temporary inconsistency and reading uncommitted data. |
| **Recovery / fault tolerance** | Atomicity + durability let the DB return to a correct state after a crash. |

## Who is responsible for each property
| Property | Responsible component |
|---|---|
| Atomicity | Transaction manager |
| Consistency | Application programmer (writes correct transactions and constraints) |
| Isolation | Concurrency control manager |
| Durability | Recovery manager (recovery subsystem) |

## Where ACID is critical
- **Banking**: deposits, withdrawals, transfers — no lost or duplicated money.
- **E-commerce**: stock count, orders and payments must match even with heavy traffic.
- **Healthcare**: patient records, test results and prescriptions must be correct and safe.

**One line to remember:** Atomicity = all or nothing, Consistency = valid to valid, Isolation = no interference, Durability = committed means saved.

---
← [Transaction Basics (my addition)](01-transaction-basics.md) | [Section overview](README.md) · [Quick view](notes.md) | [Concurrency Control in DBMS](03-concurrency-control-in-dbms.md) →
