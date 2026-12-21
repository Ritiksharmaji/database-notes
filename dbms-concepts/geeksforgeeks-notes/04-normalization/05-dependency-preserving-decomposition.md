# Dependency Preserving Decomposition
> Part of **Normalization** (GeeksforGeeks DBMS tutorial, section 4). Notes are in my own words.


When we split R into R1, R2, ..., Rn, each FD should still be **checkable inside a single small table**. If it is, we never need a costly join just to check a rule.

**Definition:** let F be the FDs on R, and Fi = the FDs of F+ that use **only** attributes of Ri (the **projection** of F on Ri). The decomposition is **dependency preserving** if

```
(F1 ∪ F2 ∪ ... ∪ Fn)+  =  F+
```

Important: Fi is taken from **F+** (all implied FDs), not just from the FDs written in F.

## Benefits
- Original FDs can be enforced **without joins**.
- Usually combined with **lossless join**, so data can also be rebuilt exactly.
- Supports normalization to **3NF** (always possible with both properties) and **BCNF** (sometimes loses dependencies).
- Less redundancy, fewer anomalies, better performance and integrity.

## Three possible outcomes (two-table case)
R split into R1 (FDs F1) and R2 (FDs F2):

| Result | Meaning |
|---|---|
| (F1 ∪ F2)+ = F+ | **Dependency preserving** |
| (F1 ∪ F2)+ ⊂ F+ (proper subset) | **Not** dependency preserving - some FD is lost |
| (F1 ∪ F2)+ ⊃ F+ (proper superset) | **Impossible** - projections can't create new FDs |

## How to test (procedure)
1. For each Ri, find Fi: for every subset X of Ri, compute X+ (using F) and keep X -> (X+ ∩ Ri).
2. Take G = F1 ∪ F2 ∪ ... ∪ Fn.
3. For every FD X -> Y in the **original** F, compute X+ using **G**. If Y ⊆ X+ for all of them, the decomposition is preserving. If any fails, that FD is lost.

(my addition) A shortcut for step 3 that avoids listing every Fi: start `result = X`; repeat over each Ri: `result = result ∪ ((result ∩ Ri)+ ∩ Ri)` (closure using F) until nothing changes. If Y ⊆ result, the FD X -> Y is preserved.

## Worked example 1 - preserving
R(A, B, C, D), F = {A -> B, B -> C, C -> D}. Decompose into R1(A, B), R2(B, C), R3(C, D).

1. Project:
   - F1 on (A, B): A+ = ABCD -> keep **A -> B**. B+ = BCD -> B -> (nothing new in R1).
   - F2 on (B, C): B+ = BCD -> **B -> C**. C+ = CD -> nothing in R2.
   - F3 on (C, D): C+ = CD -> **C -> D**.
2. G = {A -> B, B -> C, C -> D}.
3. Each FD of F is directly in G -> **dependency preserving**. (A -> C and A -> D also follow by transitivity from G, same as from F.)

## Worked example 2 - looks lost, but is preserved (trap)
R(A, B, C), F = {A -> B, B -> C, C -> A}. Decompose into R1(A, B), R2(B, C).

At first sight `C -> A` is "lost" because no table has both C and A. Project **F+**:
1. F1 on (A, B): A+ = ABC -> **A -> B**; B+ = ABC -> **B -> A**.
2. F2 on (B, C): B+ = ABC -> **B -> C**; C+ = ABC -> **C -> B**.
3. G = {A -> B, B -> A, B -> C, C -> B}. Check C -> A with G: C+ = {C, B, A} -> contains A.

-> **Preserved.** Lesson: always project the **closure**, not only the written FDs.

## Worked example 3 - not preserving
R(A, B, C, D), F = {AB -> C, C -> D, D -> A}. Decompose into R1(A, B, C), R2(C, D).

1. Project:
   - F1 on (A, B, C): AB+ = ABCD -> **AB -> C**. C+ = {C, D, A} -> **C -> A** (derived via C -> D -> A). A+ = A, B+ = B.
   - F2 on (C, D): **C -> D**. D+ = {D, A} -> nothing in R2.
2. G = {AB -> C, C -> A, C -> D}.
3. Check `D -> A` with G: D+ = {D}. A is not in it -> **D -> A is lost** -> **not dependency preserving**.

## Worked example 4 - with real data (BCNF loses an FD)
R(A, B, C) = (student, subject, teacher), F = {AB -> C, C -> B}. Decompose into R1(C, B) and R2(A, C).
- F1 on (teacher, subject): **C -> B**.
- F2 on (student, teacher): A+ = A, C+ = CB -> nothing new in R2.
- Check AB -> C with G = {C -> B}: AB+ = AB. **Lost.**

The BCNF SQL block above already showed the effect: Ravi got two DBMS teachers and no single-table constraint could stop it. Checking that rule needs a **join** (or a trigger).

**One line to remember:** Dependency preserving = every original FD can still be checked inside one table, without joins.

---

---
← [Domain-Key Normal Form (DKNF)](04-domain-key-normal-form.md) | [Section overview](README.md) · [Quick view](notes.md) | [Lossless Decomposition](06-lossless-decomposition.md) →
