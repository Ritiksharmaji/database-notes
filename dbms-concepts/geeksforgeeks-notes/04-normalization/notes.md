# Normalization — quick view
> Source topics: GeeksforGeeks DBMS tutorial, section 4. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with before/after tables and runnable PostgreSQL lossless-join proofs, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [The Problem of Redundancy](01-the-problem-of-redundancy.md) | The same fact stored many times causes insertion, deletion and update anomalies. |
| 02 | [Introduction to Normalization](02-introduction-to-database-normalization.md) | Split a big table into smaller linked tables so each fact lives in one place. |
| 03 | [Normal Forms in DBMS](03-normal-forms-in-dbms.md) | 1NF → 2NF → 3NF → BCNF → 4NF → 5NF, each stricter, with a worked split for each. |
| 04 | [Domain-Key Normal Form (DKNF)](04-domain-key-normal-form.md) | Every rule enforced by domain + key constraints only; strongest but rarely practical. |
| 05 | [Dependency Preserving Decomposition](05-dependency-preserving-decomposition.md) | Every original FD can still be checked inside one table, without joins. |
| 06 | [Lossless Decomposition](06-lossless-decomposition.md) | Joining the pieces gives back exactly the original: common columns must be a key of one piece. |
| 07 | [Highest Normal Form](07-how-to-find-the-highest-normal-form-of-a-relation.md) | Find keys, mark prime attributes, test 2NF → 3NF → BCNF, stop at the first failure. |
| 08 | [Denormalization](08-denormalization.md) | Add redundancy on purpose for faster reads, after measuring a bottleneck. |
| 09 | [Data Replication](09-data-replication.md) | Copies of the same data on many sites for availability and speed. |

## Normal forms in one table

| Form | Rule | Breaks it | Fix |
|---|---|---|---|
| **1NF** | Atomic values, no repeating groups, a key | `phones = '981.., 981..'` in one cell | One row per value (separate table) |
| **2NF** | 1NF + no **partial** dependency (non-prime on part of a composite key) | `student_id → student_name` with key (student_id, course_id) | Move it to a table keyed by that part |
| **3NF** | For every X → Y: **X superkey or Y prime** (no transitive dependency) | `emp_id → dept_id → dept_name` | Move dept facts to DEPARTMENT |
| **BCNF** | For every X → Y: **X is a superkey** | `teacher → subject` with key (student, subject) | Split on the violating FD |
| **4NF** | BCNF + no non-trivial MVD `X ->> Y` unless X is a superkey | student's languages × hobbies | One table per independent list |
| **5NF** | 4NF + no non-trivial **join dependency** | agent–company–product cyclic rule | Three projections |
| **DKNF** | All rules = domain + key constraints | rules needing triggers | Turn rules into domains (rarely possible) |

```
 1NF ⊃ 2NF ⊃ 3NF ⊃ BCNF ⊃ 4NF ⊃ 5NF      deeper = less redundancy
 2NF: "the whole key"   3NF: "nothing but the key"   BCNF: "no exceptions"
```

## Core tests

**Highest normal form**
1. Find all candidate keys (attributes on no RHS are in every key).
2. Mark prime / non-prime.
3. Test 2NF → 3NF → BCNF in order. The first failure decides: the answer is the form just before it.

**Lossless (binary split R → R1, R2)**
1. R1 ∪ R2 = R.
2. R1 ∩ R2 ≠ ∅.
3. (R1 ∩ R2)⁺ covers R1 **or** R2 (the common part is a key of one piece).
- For 3+ pieces at once: the **chase (tableau)** test; a row of all `a` = lossless.

**Dependency preserving**
1. Project **F⁺** (not just F) onto each Ri to get Fi.
2. G = F1 ∪ … ∪ Fn.
3. Every FD X → Y of F must give Y ⊆ X⁺ under G. Any failure = that FD is lost.

| Algorithm | Lossless | Dependency preserving |
|---|---|---|
| BCNF decomposition | always | not always |
| 3NF synthesis | always | always |

## Denormalization and replication

| Point | Normalization | Denormalization |
|---|---|---|
| Data | Each fact once | Copied / precomputed |
| Reads | Joins | Fewer joins, faster |
| Writes | One place | Update every copy |
| Best for | OLTP, write-heavy | Reports, analytics, warehouses |

Denormalization techniques: duplicate fields, precomputed totals, summary tables, merged tables, **materialized views**.

| Replication type | Idea |
|---|---|
| **Transactional** | Full copy, then every change in real time and order |
| **Snapshot** | Whole data at one moment, periodically |
| **Merge** | Both sides change; merged later (offline/mobile) |
| **Master-slave** | One writer, read-only copies |
| **Multi-master / peer-to-peer** | Every node writes; needs conflict resolution |

Schemes: **full** (everything everywhere), **none** (one site per item), **partial** (only some fragments).

## Common confusions

- A partial dependency needs a **composite** key; a single-column key in 1NF is already 2NF.
- **3NF vs BCNF:** 3NF allows X → Y when Y is prime; BCNF does not.
- A table with no FD problems can still break **4NF** (two independent lists force every combination).
- A dependency that "looks lost" may come back through the closure — always project **F⁺**.
- Going to a higher normal form does not by itself guarantee a lossless split; check it.
- Normalization removes **unplanned** redundancy; denormalization and replication add **planned** redundancy (my addition in the topic file).

### One line to remember
Normalization splits tables so every fact lives in one place (1NF -> 2NF -> 3NF -> BCNF -> 4NF -> 5NF -> DKNF), each split must be **lossless** and ideally **dependency preserving**, and denormalization/replication add redundancy back only on purpose.

---

## Practice questions

**Practice question 1.** R(W, X, Y, Z), F = {W -> X, X -> Y, Y -> X, X -> Z}. R is split into R1(W, X), R2(X, Y), R3(Y, Z). Is the split lossless? Is it dependency preserving?

<details><summary>Answer</summary>

**Lossless:** join the pieces two at a time.
- R2(X, Y) and R3(Y, Z): common = Y. Y+ = {Y, X, Z} covers R2 and R3 -> lossless, giving (X, Y, Z).
- R1(W, X) and (X, Y, Z): common = X. X+ = {X, Y, Z} covers (X, Y, Z) -> lossless.
So the whole split is **lossless**.

**Dependency preserving:** project the closure on each table.
- R1(W, X): W+ = WXYZ -> **W -> X**. X+ = XYZ -> nothing new inside R1.
- R2(X, Y): **X -> Y**, **Y -> X**.
- R3(Y, Z): Y+ = {Y, X, Z} -> **Y -> Z**. Z+ = Z.
- G = {W -> X, X -> Y, Y -> X, Y -> Z}.
- The only FD of F not written in G is `X -> Z` (no table has both X and Z). Check it with G: X+ = {X, Y, Z} -> contains Z ✓.

So it is **dependency preserving** too. Answer: **lossless and dependency preserving**. (Trap: `X -> Z` looks lost, but it comes back through `X -> Y -> Z`.)
</details>

**Practice question 2.** Find the highest normal form of R(P, Q, R, S, T) with F = {P -> Q, Q -> R, PS -> T}.

<details><summary>Answer</summary>

- P and S are on no right side -> in every key. PS+ = {P, S, Q, R, T} = all -> key **PS** (only key).
- Prime = {P, S}; non-prime = {Q, R, T}.
- 2NF: P -> Q, P is a proper part of PS, Q non-prime -> **partial dependency**. ✗

**Highest normal form = 1NF.**
Decomposition to fix it (3NF): (P, Q), (Q, R), (P, S, T).
</details>

**Practice question 3.** R(E, F, G, H), FDs = {EF -> G, G -> F, G -> H}. Find the candidate keys. Is R in BCNF? Can R be split into BCNF tables that are **both** lossless and dependency preserving? If not, give a 3NF design that is.

<details><summary>Answer</summary>

**Keys:** E is on no right side -> in every key. E+ = E. EF+ = {E, F, G, H} -> key **EF**. EG+ = {E, G, F, H} -> key **EG**. (EH+ = EH, not a key.)
Prime = {E, F, G}; non-prime = {H}.

**BCNF?** `G -> F` and `G -> H`: G is not a superkey -> **not BCNF**. (Also `G -> H` has a non-prime right side and G is a part of key EG -> partial dependency, so R is only in **1NF**.)

**BCNF split on G -> FH:** R1(G, F, H) with key G, R2(E, G) with key EG.
- Lossless: common = G, G+ = {G, F, H} = R1 -> ✓.
- Preserved? R1 gives G -> F, G -> H. R2 gives nothing (E+ = E, G+ inside R2 = G). Check `EF -> G` using only the projected FDs {G -> F, G -> H}: EF+ = {E, F}. ✗ **Lost.**
- Any BCNF design must separate G from F (because `G -> F` with G not a key), so `EF -> G` (which needs E, F and G together) always spans tables. So **no** BCNF split is both lossless and dependency preserving.

**3NF design (synthesis):** one table per FD group of the canonical cover {EF -> G, G -> FH}:
- T1(E, F, G) - contains key EF, so the split is lossless.
- T2(G, F, H) - key G.
- Preserves `EF -> G` (in T1) and `G -> F`, `G -> H` (in T2).
- T1 is in 3NF but not BCNF (`G -> F`, F is prime). This is the usual trade-off: 3NF keeps every dependency, BCNF may not.
</details>

**Practice question 4.** A table STUDENT_CLUB(student, club, sport) stores each student's clubs and sports, and clubs and sports are unrelated. It holds every club × sport combination per student. Which normal form does it break, and what is the fix?

<details><summary>Answer</summary>

It has two independent multivalued dependencies: `student ->> club` and `student ->> sport`. The only key is all three columns, so it is in BCNF, but `student` is not a superkey, so it **breaks 4NF**.
Fix: split into STUDENT_CLUB(student, club) and STUDENT_SPORT(student, sport). The split is lossless because joining on `student` rebuilds all the combinations.
</details>
