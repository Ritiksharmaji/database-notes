# Thomas Write Rule
> Part of **Transactions and Concurrency Control** (GeeksforGeeks DBMS tutorial, section 6). Notes are in my own words.

- An improvement of **Basic Timestamp Ordering**, proposed by **R. H. Thomas (1979)**.
- Goal: **fewer useless rollbacks**, while keeping **view serializability**.
- Idea: if a write is already **outdated** (a younger transaction has written a newer value), just **ignore** the old write instead of aborting the transaction. The final database is the same anyway.

## Notation
- **TS(T)** — timestamp of T
- **R_TS(X)** — largest timestamp that read X
- **W_TS(X)** — largest timestamp that wrote X

## Write rules (T wants `W(X)`)
1. **R_TS(X) > TS(T)** → a younger transaction has **read** X. Writing now would change what it should have seen → **abort and roll back T**.
2. **W_TS(X) > TS(T)** → a younger transaction already **wrote** X. T's write is **obsolete** → **ignore the write**, T **continues**.
3. Otherwise → do the write, set **W_TS(X) = TS(T)**.

(Read rules are the same as Basic TO.)

## Example: ignoring an outdated write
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

## View serializable but not conflict serializable
The same schedule `R1(A), W2(A), W1(A)` is:
- **Not conflict serializable**: R1(A) → W2(A) gives T1 → T2; W2(A) → W1(A) gives T2 → T1 → cycle.
- **View serializable**: equal to T1, T2 (T1 reads the initial A, and the final write of A — after ignoring W1 — is by T2).

So Thomas write rule guarantees **view serializability**, not always conflict serializability.

## Basic TO vs Thomas write rule
| Point | Basic TO | Thomas write rule |
|---|---|---|
| Basis | Strict TS checks on reads and writes | Same, but outdated writes are ignored |
| Outdated write | Transaction **aborted** | Write **ignored** |
| Serializability | Conflict serializable | View serializable |
| Concurrency | Lower (more rollbacks) | Higher (fewer rollbacks) |
| Throughput | Lower | Higher |

## Pros and cons
- **Pros:** fewer aborts, more concurrency and throughput, no restart for transactions that only wrote an obsolete value.
- **Cons:** only guarantees view serializability, not conflict serializability.

**One line to remember:** Thomas write rule = "if a younger transaction already wrote it, throw away my old write and keep going."

---
← [Timestamp-Based Concurrency Control](07-timestamp-based-concurrency-control.md) | [Section overview](README.md) · [Quick view](notes.md) | [Timestamps and Deadlock Prevention Schemes](09-timestamps-and-deadlock-prevention-schemes.md) →
