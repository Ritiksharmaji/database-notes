# Attribute Closure
> Part of **Relational Model and Functional Dependencies** (GeeksforGeeks DBMS tutorial, section 3). Notes are in my own words.

The **closure** of an attribute set X, written **X⁺**, is the set of **all attributes that X functionally determines** (using the given FDs).
- Shows everything derivable from X.
- Can be costly to compute for very large FD sets.
- Helps understand how attributes relate, and helps design and querying.
- Gets harder to manage as the number of attributes/tables grows.

## Algorithm
1. Start: `result = X`.
2. Repeat: for every FD `A → B`, if **A ⊆ result**, add B to result.
3. Stop when a full pass adds nothing new. `X⁺ = result`.

## Example
`STUDENT(stud_no, name, phone, state, country, age)` with FDs (my set):
```
F = { stud_no → name, stud_no → phone, stud_no → state, stud_no → age,
      state → country }
```
**(stud_no)⁺**
1. result = {stud_no}
2. stud_no → name, phone, state, age → result = {stud_no, name, phone, state, age}
3. state → country (state is in result) → add country
4. nothing new → **(stud_no)⁺ = {stud_no, name, phone, state, country, age}** (all attributes)

**(state)⁺**
1. result = {state}; state → country → {state, country}; nothing new.
2. **(state)⁺ = {state, country}**

## Candidate key and super key using closure
- **Super key**: X is a super key if **X⁺ = all attributes**.
- **Candidate key**: a super key where **no proper subset** is also a super key (minimal).

Check:
- (stud_no, name)⁺ = all → super key.
- (stud_no)⁺ = all → so (stud_no, name) is **not minimal** → not a candidate key.
- **stud_no is the candidate key.**

## Prime and non-prime attributes
- **Prime attribute** – part of **at least one** candidate key.
- **Non-prime attribute** – part of **no** candidate key.
- Here: stud_no is prime; name, phone, state, country, age are non-prime.

## Worked problem 1 – which set is the key?
R = {A, B, C, D, E, F, G, H, I, J}
```
F = { AB → C,  B → DE,  AF → GH,  G → I,  H → J }
```
Options: (a) {A, B}  (b) {A, B, F}  (c) {A, B, F, G, H}  (d) {A}

1. {A,B}⁺: start AB; AB→C → ABC; B→DE → ABCDE; AF needs F → stop. = {A,B,C,D,E} → not all.
2. {A,B,F}⁺: ABF; AB→C → ABCF; B→DE → ABCDEF; AF→GH → ABCDEFGH; G→I, H→J → **all 10**.
3. {A,B,F,G,H}⁺ = all too, but it contains {A,B,F} → **not minimal**.
4. {A}⁺ = {A}.

**Answer: (b) {A, B, F}.**
Shortcut (my addition): A, B, F never appear on any RHS, so they **must** be in every key.

## Worked problem 2 – does an FD follow from F?
Method to test whether `X → Y` follows from F:
1. Compute X⁺ using F.
2. If **Y ⊆ X⁺**, the FD holds; otherwise it does not.

## Worked problem 3 – which FD is NOT implied?
Attributes P, Q, R, S, T:
```
F = { P → Q,  P → R,  RS → T,  Q → S,  T → P }
```
Options: (a) RS → PR  (b) QS → RS  (c) QR → RS  (d) PR → QR

1. (RS)⁺: RS; RS→T → RST; T→P → PRST; P→Q → PQRST. Contains P, R → (a) holds.
2. (QS)⁺: QS; Q→S adds nothing; no other LHS fits → {Q, S}. R missing → (b) **does not hold**.
3. (QR)⁺: QR; Q→S → QRS; RS→T → QRST; T→P → all. Contains R, S → (c) holds.
4. (PR)⁺: P→Q, P→R → PQR; Q→S → PQRS; RS→T → all. Contains Q, R → (d) holds.

**Answer: (b) QS → RS.**

## Worked problem 4 – find all candidate keys
R(A, B, C, D, E, G):
```
F = { AB → C,  C → D,  D → A,  E → G }
```
1. Attributes **never on a RHS**: B, E → must be in every key.
2. {B,E}⁺ = {B, E, G} → not all. We must add something from {A, C, D}.
3. {A,B,E}⁺: ABE; AB→C → ABCE; C→D → ABCDE; E→G → **all**. Key.
4. {B,C,E}⁺: BCE; C→D → BCDE; D→A → ABCDE; E→G → **all**. Key.
5. {B,D,E}⁺: BDE; D→A → ABDE; AB→C → ABCDE; E→G → **all**. Key.
6. Each is minimal (removing any one attribute breaks it, since {B,E} alone fails and A/C/D alone can't replace B or E).

**Candidate keys: ABE, BCE, BDE.** Prime: A, B, C, D, E. Non-prime: G.

**One line to remember:** X⁺ = all attributes ⇒ X is a super key; minimal ⇒ candidate key.

---
← [Functional Dependency](03-functional-dependency.md) | [Section overview](README.md) · [Quick view](notes.md) | [Equivalence of Functional Dependency Sets](05-equivalence-of-functional-dependency-sets.md) →
