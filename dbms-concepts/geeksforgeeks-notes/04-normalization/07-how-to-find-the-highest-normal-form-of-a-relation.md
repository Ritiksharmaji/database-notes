# How to Find the Highest Normal Form of a Relation
> Part of **Normalization** (GeeksforGeeks DBMS tutorial, section 4). Notes are in my own words.


Goal: find the **highest** of 1NF, 2NF, 3NF, BCNF that the relation satisfies. We assume every relation is at least in **1NF** (all values atomic).

Prerequisites: functional dependencies, attribute closure, candidate keys.

## Steps

1. **Find all candidate keys.** Use closures. Tip (my addition): attributes that never appear on the right side of any FD must be in **every** key - start from them.
2. **Mark prime and non-prime attributes.** Prime = in at least one candidate key.
3. **Check 1NF.** All values atomic? A cell like `{Math, Science}` breaks 1NF.
4. **Check 2NF.** No non-prime attribute depends on a **proper part** of a candidate key. Any partial dependency -> not 2NF.
5. **Check 3NF.** For every FD X -> Y: X is a superkey **or** Y is prime. Otherwise -> not 3NF (transitive dependency).
6. **Check BCNF.** For every FD X -> Y: X is a superkey. Otherwise -> not BCNF.

The **first** test that fails tells you the answer: the highest normal form is the one **just before** it.

```
 1NF? --no--> not even 1NF
  | yes
 2NF? --no--> answer 1NF
  | yes
 3NF? --no--> answer 2NF
  | yes
 BCNF? --no--> answer 3NF
  | yes
 answer BCNF
```

## Worked example 1 -> answer 1NF
R(A, B, C, D, E), F = {AB -> C, C -> D, B -> E}

1. Keys: A and B never appear on a right side, so both are in every key. AB+ = {A, B} -> C -> D, B -> E = **ABCDE**. Candidate key = **AB** (only one, since every key must contain AB).
2. Prime = {A, B}; non-prime = {C, D, E}.
3. 1NF: yes (atomic).
4. 2NF: `B -> E` - B is a proper part of key AB, E is non-prime -> **partial dependency**. ✗

**Highest normal form = 1NF.**

## Worked example 2 -> answer 2NF
R(A, B, C, D), F = {A -> B, B -> C, A -> D}

1. Keys: A+ = {A, B, C, D} -> key **A**. A is on no right side, so every key has A; A is already a key -> only key.
2. Prime = {A}; non-prime = {B, C, D}.
3. 1NF ✓.
4. 2NF: the key has one attribute, so no partial dependency is possible ✓.
5. 3NF: `B -> C` - B is not a superkey, C is not prime ✗ (A -> B -> C is transitive).

**Highest normal form = 2NF.**

## Worked example 3 -> answer 3NF
R(A, B, C), F = {AB -> C, C -> B}

1. Keys: A is on no right side -> in every key. A+ = A. AB+ = ABC -> key **AB**. AC+ = {A, C, B} -> key **AC**.
2. Prime = {A, B, C}; non-prime = none.
3. 1NF ✓. 4. 2NF ✓ (no non-prime attributes at all).
5. 3NF: AB -> C (AB superkey ✓); C -> B (C not superkey, but B is prime ✓). In 3NF.
6. BCNF: C -> B, C is not a superkey ✗.

**Highest normal form = 3NF.** (This is the student/subject/teacher table from the BCNF section.)

## Worked example 4 -> answer BCNF
R(A, B, C, D), F = {A -> BCD, BC -> A}

1. Keys: A+ = ABCD -> key **A**. BC+ = {B, C, A, D} -> key **BC**. (B+ = B, C+ = C, so BC is minimal.)
2. Prime = {A, B, C}; non-prime = {D}.
3-5. 1NF ✓, 2NF ✓ (D depends on whole keys), 3NF ✓.
6. BCNF: left sides are A and BC - both superkeys ✓.

**Highest normal form = BCNF.**

## Key points
- Always check in order: 1NF -> 2NF -> 3NF -> BCNF.
- 1NF: no multi-valued cells.
- 2NF: no partial dependency.
- 3NF: no transitive dependency.
- BCNF: every determinant is a superkey.
- The first form that fails decides the answer.

**One line to remember:** Find keys -> mark prime -> test 2NF, 3NF, BCNF in order -> stop at the first failure.

---

---
← [Lossless Decomposition](06-lossless-decomposition.md) | [Section overview](README.md) · [Quick view](notes.md) | [Denormalization](08-denormalization.md) →
