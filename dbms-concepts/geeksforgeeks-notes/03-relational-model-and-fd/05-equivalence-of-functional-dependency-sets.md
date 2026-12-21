# Equivalence of Functional Dependency Sets
> Part of **Relational Model and Functional Dependencies** (GeeksforGeeks DBMS tutorial, section 3). Notes are in my own words.

Two FD sets are **equivalent** when they put **the same constraints** on a relation: every FD of one set can be **derived** from the other (using closure / Armstrong's axioms).
- Equivalent sets allow exactly the same valid relations and keep the same integrity.
- Checking equivalence helps normalization and optimization without losing any rule.

## Relationship between two FD sets
Let F1 and F2 be FD sets on R. "F2 covers F1" is written **F2 ⊇ F1** (also read "F2 ⊃ F1").
| Case | Condition | Result |
|---|---|---|
| 1 | every FD of F1 can be derived from F2 | F2 ⊇ F1 |
| 2 | every FD of F2 can be derived from F1 | F1 ⊇ F2 |
| 3 | both 1 and 2 | **F1 = F2** (equivalent) |

```
  Case 1            Case 2            Case 3
 +--------+        +--------+        +--------+
 |  F2    |        |  F1    |        | F1=F2  |
 | +----+ |        | +----+ |        |        |
 | | F1 | |        | | F2 | |        |        |
 | +----+ |        | +----+ |        |        |
 +--------+        +--------+        +--------+
```

## Why compare?
Two designers may convert the same ER diagram into **different** FD sets. The DBA must check that both describe the same rules.

## Advantages
- Finds **redundant FDs** that can be removed → less redundancy, better performance.
- Lets us pick a **simpler equivalent** set and use them interchangeably.
- Keeps consistency by showing which attribute combinations are allowed.

## Disadvantages
- Can be **expensive** to compute for big FD sets.
- May need testing many candidate sets – slow and complex.
- Two sets can be logically equivalent and still not show the **real meaning** of the data.

## Method (my steps)
1. For each FD `X → Y` in F1, compute X⁺ **under F2**. If Y ⊆ X⁺ for all → F2 ⊇ F1.
2. For each FD `X → Y` in F2, compute X⁺ **under F1**. If Y ⊆ X⁺ for all → F1 ⊇ F2.
3. Both true → equivalent.

## Worked example 1
R(A, B, C, D)
```
F1 = { A → B,  B → C,  C → D }
F2 = { A → B,  B → C,  C → D,  A → D,  B → D }
```
**Step 1 – F1 from F2:** every FD of F1 is literally in F2 → **F2 ⊇ F1**.
**Step 2 – F2 from F1:**
- A → B, B → C, C → D are in F1.
- A → D: A⁺ under F1 = {A, B, C, D} → D ∈ A⁺ ✓
- B → D: B⁺ under F1 = {B, C, D} → D ∈ B⁺ ✓
- → **F1 ⊇ F2**.
**Step 3:** both hold → **F1 = F2 (equivalent)**. A → D and B → D in F2 are just redundant.

## Worked example 2
R(A, B, C, D)
```
F1 = { A → B,  A → C,  C → D }
F2 = { A → B,  B → C,  C → D }
```
**Step 1 – F1 from F2:**
- A → B, C → D in F2.
- A → C: A⁺ under F2 = {A, B, C, D} ✓ → **F2 ⊇ F1**.
**Step 2 – F2 from F1:**
- B → C: B⁺ under F1 = {B} (no FD in F1 starts with B alone) → C ∉ B⁺ ✗
- → F1 does **not** cover F2.
**Step 3:** only one direction holds → **not equivalent**. F2 is stronger: F1 ⊂ F2.

**One line to remember:** check both directions with closures; equal only if each set derives the other.

---
← [Attribute Closure](04-attribute-closure.md) | [Section overview](README.md) · [Quick view](notes.md) | [Canonical Cover of Functional Dependencies](06-canonical-cover-of-functional-dependencies.md) →
