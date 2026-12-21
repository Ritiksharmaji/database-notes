# Keys and Functional Dependencies
> Part of **DBMS Practice Questions** (GeeksforGeeks DBMS tutorial, section 11). Notes are in my own words.


**Q6.** R(A, B, C, D) with F = { A → B, B → C, C → A }. Find all candidate keys.
<details><summary>Answer</summary>

1. D is **never on any right side**, so D must be in every key. D+ = {D} → not enough.
2. Try AD: AD → B (A→B) → C (B→C). AD+ = {A,B,C,D} ✓
3. Try BD: B → C → A. BD+ = {A,B,C,D} ✓
4. Try CD: C → A → B. CD+ = {A,B,C,D} ✓
5. None of these has a smaller subset that works (D alone fails).

**Candidate keys: AD, BD, CD.** (Every attribute is prime here.)
</details>

**Q7.** R(P, Q, R, S, T, U), F = { P → Q, QR → S, S → T, T → U }. Find (PR)+. Is PR a candidate key?
<details><summary>Answer</summary>

| Step | Set | FD used |
|---|---|---|
| start | {P, R} | |
| 1 | {P, Q, R} | P → Q |
| 2 | {P, Q, R, S} | QR → S |
| 3 | {P, Q, R, S, T} | S → T |
| 4 | {P, Q, R, S, T, U} | T → U |

(PR)+ = all attributes → **PR is a super key**. Check minimality: P+ = {P, Q}, R+ = {R}, neither is all → **PR is a candidate key**.
</details>

**Q8.** R(A, B, C, D) has exactly two candidate keys: A and B. How many super keys does R have?
<details><summary>Answer</summary>

- Super keys containing A: A + any subset of {B, C, D} = 2³ = 8
- Super keys containing B: 2³ = 8
- Containing both A and B (counted twice): AB + any subset of {C, D} = 2² = 4

Total = 8 + 8 − 4 = **12**.
</details>

**Q9.** Find the canonical (minimal) cover of F = { A → BC, B → C, A → B, AB → C }.
<details><summary>Answer</summary>

1. **Split right sides:** A → B, A → C, B → C, A → B, AB → C. Remove the duplicate → { A → B, A → C, B → C, AB → C }.
2. **Extraneous LHS attributes** in AB → C: compute A+ using F = {A, B, C}, which contains C → B is extraneous, so AB → C becomes A → C (already present, drop it). Now { A → B, A → C, B → C }.
3. **Redundant FDs:** is A → C implied by the others? Using { A → B, B → C }: A+ = {A, B, C} ✓ → drop A → C.

**Canonical cover = { A → B, B → C }.**
</details>

**Q10.** Are F = { A → B, AB → C, D → AC } and G = { A → BC, D → A } equivalent?
<details><summary>Answer</summary>

**F covers G?**
- A → BC: A+ under F = {A, B, C} ✓
- D → A: D+ under F = {D, A, C, B} ✓

**G covers F?**
- A → B: A+ under G = {A, B, C} ✓
- AB → C: (AB)+ under G = {A, B, C} ✓
- D → AC: D+ under G = {D, A, B, C} ✓

Both directions hold → **yes, equivalent**.
</details>

**Q11.** Using only Armstrong's three axioms, prove: if A → B and BC → D, then AC → D.
<details><summary>Answer</summary>

1. A → B (given)
2. AC → BC (augmentation of 1 with C)
3. BC → D (given)
4. AC → D (transitivity of 2 and 3)

This derived rule is called **pseudo-transitivity**.
</details>

---
← [ER Model](02-er-model.md) | [Section overview](README.md) · [Quick view](notes.md) | [Normalization](04-normalization.md) →
