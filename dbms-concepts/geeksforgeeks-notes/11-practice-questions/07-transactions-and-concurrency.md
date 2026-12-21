# Transactions and Concurrency
> Part of **DBMS Practice Questions** (GeeksforGeeks DBMS tutorial, section 11). Notes are in my own words.


**Q30.** Match each ACID property to the mechanism that mainly provides it: (i) undo log / rollback, (ii) write-ahead log flushed at commit, (iii) locking or MVCC, (iv) constraints + correct transaction logic.
<details><summary>Answer</summary>

| Mechanism | Property |
|---|---|
| (i) undo log / rollback | **Atomicity** |
| (ii) WAL / redo log | **Durability** |
| (iii) locking / MVCC | **Isolation** |
| (iv) constraints + correct logic | **Consistency** |
</details>

**Q31.** Is this schedule conflict serializable?
```
S:  R1(X)  R2(Y)  W2(X)  R3(X)  W1(Y)  W3(Z)
```
<details><summary>Answer</summary>

Find conflicting pairs (same item, different transactions, at least one write), in time order:

| Pair | Edge |
|---|---|
| R1(X) … W2(X) | T1 → T2 |
| W2(X) … R3(X) | T2 → T3 |
| R1(X) … R3(X) | read-read, no conflict |
| R2(Y) … W1(Y) | T2 → T1 |

```
   T1 ----> T2
   ^         |
   +---------+      T2 ----> T3
```
T1 → T2 → T1 is a **cycle** → **not conflict serializable**.
</details>

**Q32.** Is this schedule view serializable? Is it conflict serializable?
```
S:  R1(A)  W2(A)  W1(A)  W3(A)
```
<details><summary>Answer</summary>

**Conflict check:** R1(A)→W2(A) gives T1 → T2; W2(A)→W1(A) gives T2 → T1 → cycle → **not conflict serializable**.

**View check** against serial order T1, T2, T3:
1. Initial read: T1 reads the original A in both S and serial ✓
2. Reads-from: no other reads ✓
3. Final write: T3 writes A last in both ✓

So **S is view serializable** (equivalent to T1 → T2 → T3). The writes of T2 and T1 are **blind writes** (written without reading), which is the only way a schedule can be view- but not conflict-serializable.
</details>

**Q33.** Classify each schedule as non-recoverable, recoverable (but cascading), or cascadeless:
```
S1:  W1(A)  R2(A)  W2(B)  C2  C1
S2:  W1(A)  R2(A)  C1  C2
S3:  W1(A)  C1  R2(A)  C2
```
<details><summary>Answer</summary>

- **S1: non-recoverable.** T2 read A written by T1 (dirty read) and **committed before T1**. If T1 now aborts, T2's committed work is based on garbage and cannot be undone.
- **S2: recoverable, not cascadeless.** T2 still does a dirty read, but commits **after** T1. If T1 aborted before C1, T2 would have to be rolled back too (cascading rollback).
- **S3: cascadeless** (and strict here). T2 reads A only **after T1 committed**.
</details>

**Q34.** TS(T1) = 10, TS(T2) = 20. Schedule: `R1(Q)  W2(Q)  W1(Q)`. What happens at W1(Q) under (a) basic timestamp ordering, (b) Thomas write rule?
<details><summary>Answer</summary>

After R1(Q): R-TS(Q) = 10. After W2(Q): W-TS(Q) = 20.

At W1(Q), TS(T1) = 10:
- Check reads: TS(T1) < R-TS(Q)? 10 < 10 → no, fine.
- Check writes: TS(T1) < W-TS(Q)? 10 < 20 → **yes**, a younger transaction already wrote Q.

(a) **Basic TO:** T1 is **rolled back** (and restarted with a new timestamp).
(b) **Thomas write rule:** T1's write is **obsolete** (T2's newer value would overwrite it anyway in serial order), so the write is **ignored** and T1 **continues**. The resulting schedule is view serializable, not necessarily conflict serializable.
</details>

---
← [SQL](06-sql.md) | [Section overview](README.md) · [Quick view](notes.md) | [Indexing and B+ Trees](08-indexing-and-b-trees.md) →
