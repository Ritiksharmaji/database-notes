# Canonical Cover of Functional Dependencies
> Part of **Relational Model and Functional Dependencies** (GeeksforGeeks DBMS tutorial, section 3). Notes are in my own words.

Large FD sets are costly to check on every update. A **canonical cover (Fc)** is a **minimal set of FDs equivalent to the original set F**.
- No **redundant FDs**, no **extraneous attributes**.
- Other names: **minimal cover**, **irreducible set**.
- An attribute is **extraneous** if removing it does **not change the closure** of the FD set.

## Steps to find a canonical cover
1. **Split the RHS** – make every FD have one attribute on the right. `X → AB` ⇒ `X → A`, `X → B`.
2. **Remove extraneous attributes**
   - **LHS:** in `X → Y`, try removing attribute A from X (call it X'). If X'⁺ (with the original F) still contains Y, A is extraneous → replace with `X' → Y`.
   - **RHS:** in `X → Y`, try removing B from Y. If B can still be derived from X using the other FDs, B is extraneous.
3. **Remove redundant FDs** – take one FD `X → Y` out, compute X⁺ with the rest. If Y ⊆ X⁺, the FD was redundant → delete it.
4. **Combine** FDs with the same LHS: `A → B`, `A → C` ⇒ `A → BC` (optional, for neat writing).
5. **Verify** – no extraneous LHS attributes, single-attribute RHS (before step 4), and Fc⁺ = F⁺.

## Checking whether F "covers" G
1. Compute closures under both sets.
2. They must be equivalent: each FD of one must be derivable from the other.
3. **G from F:** for each `X → Y` in G, compute X⁺ under F, check Y ⊆ X⁺.
4. **F from G:** for each `X → Y` in F, compute X⁺ under G, check Y ⊆ X⁺.
5. (Optional) If F is also minimal and passes, F is a canonical cover of G.

Example: F = {A → B, B → C}, G = {A → BC}.
- G from F: A⁺ under F = {A, B, C} ⊇ BC ✓ → F covers G.
- F from G: B⁺ under G = {B} → B → C **cannot** be derived ✗.
- (my addition, careful) So F **implies** G, but G does not imply F – they are **not equivalent**, and F is **not** a canonical cover of G. To be a canonical cover, **both** directions must hold.

## Features of a canonical cover
- **Minimal** – fewest FDs that express the same rules.
- **Preserves all rules** – it is equivalent to F (nothing lost).
- **No redundancy** – no FD can be inferred from the others; no extra attributes.
- **Faster checks** – fewer FDs to test on each insert/update.
- **Easier maintenance** – fewer rules to think about when changing data.

## Worked example 1
```
F = { P → QR,  Q → R,  PQ → R,  R → S,  P → S }
```
**Step 1 – split RHS:**
`P → Q, P → R, Q → R, PQ → R, R → S, P → S`

**Step 2 – extraneous LHS attributes** (only PQ → R has 2 attributes):
- Remove Q: is R ∈ P⁺? P⁺ = {P, Q, R, S} ✓ → Q is extraneous → PQ → R becomes **P → R** (already present, so it is a duplicate).
- Now: `P → Q, P → R, Q → R, R → S, P → S`

**Step 3 – redundant FDs** (remove one, compute closure with the rest):
| FD tested | Closure without it | Redundant? |
|---|---|---|
| P → Q | P⁺ = {P, R, S} | no (Q missing) |
| P → R | P⁺ = {P, Q, R, S} (via Q → R) | **yes** → delete |
| Q → R | Q⁺ = {Q} | no |
| R → S | R⁺ = {R} | no |
| P → S | P⁺ = {P, Q, R, S} (via Q → R → S) | **yes** → delete |

**Step 4 – combine:** nothing shares a LHS.

**Fc = { P → Q,  Q → R,  R → S }**

## Worked example 2
```
F = { X → YZ,  YW → V,  Z → W,  V → X }
```
**Step 1 – split:** `X → Y, X → Z, YW → V, Z → W, V → X`
**Step 2 – LHS of YW → V:** Y⁺ = {Y} (no V), W⁺ = {W} (no V) → nothing extraneous.
**Step 3 – redundancy:**
| FD tested | Closure without it | Redundant? |
|---|---|---|
| X → Y | X⁺ = {X, Z, W} | no |
| X → Z | X⁺ = {X, Y} | no |
| YW → V | (YW)⁺ = {Y, W} | no |
| Z → W | Z⁺ = {Z} | no |
| V → X | V⁺ = {V} | no |

Already minimal. **Fc = { X → Y, X → Z, YW → V, Z → W, V → X }**, written combined as **{ X → YZ, YW → V, Z → W, V → X }**.

**One line to remember:** split RHS → drop extra LHS attributes → drop redundant FDs → combine.

---
← [Equivalence of Functional Dependency Sets](05-equivalence-of-functional-dependency-sets.md) | [Section overview](README.md) · [Quick view](notes.md) | [Anomalies in the Relational Model](07-anomalies-in-the-relational-model.md) →
