# Rules of Inference for Functional Dependencies (Armstrong's Axioms)
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

A **rule of inference** is a pattern that lets us **derive a new true statement** from statements we already know (the **premises**). Each step of a proof must follow one rule, so the conclusion is guaranteed to be valid.

For databases the important rules are **Armstrong's axioms**: rules to derive **new FDs** from a given set F. The set of all FDs we can derive is the **closure of F**, written **F⁺**.

## Logic background (short)
In general logic there are two families of rules.

**Propositional logic** – works on whole statements p, q, r joined with ∧ (and), ∨ (or), ¬ (not), → (implies).

| Rule | Form (premises ⊢ conclusion) | Tiny example (my own) |
|---|---|---|
| **Modus Ponens** | p → q, p ⊢ q | If the server is down, the site fails. The server is down. So the site fails. |
| **Modus Tollens** | p → q, ¬q ⊢ ¬p | If the server is down, the site fails. The site works. So the server is not down. |
| **Hypothetical Syllogism** | p → q, q → r ⊢ p → r | Down → site fails; site fails → alert. So down → alert. |
| **Disjunctive Syllogism** | p ∨ q, ¬p ⊢ q | Bug is in API or DB. Not in API. So in DB. |
| **Conjunction** | p, q ⊢ p ∧ q | Disk is full. CPU is high. So disk is full and CPU is high. |
| **Simplification** | p ∧ q ⊢ p | Disk full and CPU high. So disk full. |
| **Addition** | p ⊢ p ∨ q | Disk is full. So disk is full or CPU is high. |
| **Absorption** | p → q ⊢ p → (p ∧ q) | If login fails, alert. So if login fails, login fails and alert. |
| **Resolution** | p ∨ q, ¬p ∨ r ⊢ q ∨ r | API or DB is slow; API is fine or cache is cold. So DB is slow or cache is cold. |

Each rule matches a **tautology** (a formula that is always true), for example Modus Ponens = `(p ∧ (p → q)) → q`, Hypothetical Syllogism = `((p → q) ∧ (q → r)) → (p → r)`, Resolution = `((p ∨ q) ∧ (¬p ∨ r)) → (q ∨ r)`.

**Predicate logic** – adds variables and quantifiers (∀ "for all", ∃ "there exists"):

| Rule | Form | Meaning |
|---|---|---|
| Universal instantiation | ∀x P(x) ⊢ P(c) | true for all → true for this one |
| Universal generalization | P(c) for an **arbitrary** c ⊢ ∀x P(x) | proved for any one → true for all |
| Existential instantiation | ∃x P(x) ⊢ P(c) for a **new** name c | something exists → give it a name |
| Existential generalization | P(c) ⊢ ∃x P(x) | this one has it → something has it |

(my addition) How this connects to FDs: an FD `X → Y` behaves like an implication "if two rows agree on X, they agree on Y". So:
- **Transitivity** of FDs is the database version of **hypothetical syllogism**.
- **Union** is like **conjunction**, **decomposition** is like **simplification**.
- Using an FD to fill in a value (we know X, so we know Y) is like **modus ponens**.

## Armstrong's axioms (the 3 basic rules)
Let X, Y, Z, W be sets of attributes of a relation R. `XZ` means X ∪ Z.

| # | Axiom | Rule | Why it is true |
|---|---|---|---|
| 1 | **Reflexivity** | if Y ⊆ X then X → Y | a set always determines its own parts (these are the trivial FDs) |
| 2 | **Augmentation** | if X → Y then XZ → YZ | adding the same columns to both sides keeps it true |
| 3 | **Transitivity** | if X → Y and Y → Z then X → Z | chain of two FDs |

These three are:
- **Sound** – they never produce a false FD.
- **Complete** – every FD that really follows from F can be produced by them.

## Derived (secondary) rules
These can be proved from the three axioms, so they are also safe to use.

| Rule | Statement |
|---|---|
| **Union** | X → Y and X → Z ⊢ X → YZ |
| **Decomposition** | X → YZ ⊢ X → Y and X → Z |
| **Pseudo-transitivity** | X → Y and WY → Z ⊢ WX → Z |
| **Composition** | X → Y and Z → W ⊢ XZ → YW |
| **Self-determination** | X → X |

## Proving the derived rules from the axioms
**Union** (given X → Y, X → Z; prove X → YZ):
```
1. X  → Y          given
2. X  → XY         augment (1) with X:   XX → XY,  and XX = X
3. X  → Z          given
4. XY → YZ         augment (3) with Y:   XY → ZY
5. X  → YZ         transitivity (2),(4)
```

**Decomposition** (given X → YZ; prove X → Y):
```
1. X  → YZ         given
2. YZ → Y          reflexivity (Y ⊆ YZ)
3. X  → Y          transitivity (1),(2)      (same for Z)
```

**Pseudo-transitivity** (given X → Y, WY → Z; prove WX → Z):
```
1. X  → Y          given
2. WX → WY         augment (1) with W
3. WY → Z          given
4. WX → Z          transitivity (2),(3)
```

**Composition** (given X → Y, Z → W; prove XZ → YW):
```
1. XZ → YZ         augment X → Y with Z
2. YZ → YW         augment Z → W with Y
3. XZ → YW         transitivity (1),(2)
```

## Worked derivation 1 – a student schema (my own)
R(S, N, D, B, C, T) where S = student_id, N = name, D = dept, B = building, C = course_id, T = teacher.

F = { S → N, S → D, D → B, DC → T }

**(a) Prove S → B**
```
1. S → D            given
2. D → B            given
3. S → B            transitivity (1),(2)
```

**(b) Prove S → NDB**
```
1. S → N            given
2. S → D            given
3. S → B            from (a)
4. S → ND           union (1),(2)
5. S → NDB          union (4),(3)
```

**(c) Prove SC → T**
```
1. S  → D           given
2. SC → DC          augmentation of (1) with C
3. DC → T           given
4. SC → T           transitivity (2),(3)
   (or in one step: pseudo-transitivity with X=S, Y=D, W=C)
```

**(d) Prove SC is a superkey of R**
```
1. SC → S, SC → C   reflexivity
2. SC → NDB         augment S → NDB with C gives SC → NDBC, then decomposition
3. SC → T           from (c)
4. SC → SNDBCT      union of all of the above  →  SC determines every attribute
```
Check with closure: `{S,C}⁺ = {S,C} → +N, +D (S→N, S→D) → +B (D→B) → +T (DC→T) = {S,C,N,D,B,T}` = all attributes. Neither S⁺ = {S,N,D,B} nor C⁺ = {C} is complete, so **SC is a candidate key**.

## Worked derivation 2 – letters only
F = { A → B, B → C, CD → E }. Prove AD → E.
```
1. A  → B           given
2. B  → C           given
3. A  → C           transitivity (1),(2)
4. AD → CD          augmentation of (3) with D
5. CD → E           given
6. AD → E           transitivity (4),(5)
```

**One line to remember:** Reflexivity, Augmentation, Transitivity ("RAT") are sound and complete; Union, Decomposition and Pseudo-transitivity are shortcuts built from them.

---
← [Types of Functional Dependencies](07-types-of-functional-dependencies.md) | [Section overview](README.md) · [Quick view](notes.md) | [Database Design in DBMS](09-database-design-in-dbms.md) →
