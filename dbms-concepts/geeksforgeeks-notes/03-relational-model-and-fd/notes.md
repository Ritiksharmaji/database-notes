# Relational Model and Functional Dependencies — quick view
> Source topics: GeeksforGeeks DBMS tutorial, section 3. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with worked problems and runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Relational Model](01-relational-model.md) | Data in tables of atomic values, protected by domain, key and referential-integrity constraints. |
| 02 | [Types of Keys](02-types-of-keys-in-the-relational-model.md) | Super ⊇ candidate ⊇ primary; plus alternate, foreign, partial, secondary, unique, composite, surrogate. |
| 03 | [Functional Dependency](03-functional-dependency.md) | `X → Y`: the same X always gives the same Y. |
| 04 | [Attribute Closure](04-attribute-closure.md) | X⁺ = everything X determines; X⁺ = all attributes ⇒ super key. |
| 05 | [Equivalence of FD Sets](05-equivalence-of-functional-dependency-sets.md) | Two FD sets are equal only if each derives the other (check both ways with closures). |
| 06 | [Canonical Cover](06-canonical-cover-of-functional-dependencies.md) | Minimal equivalent FD set: split RHS, drop extra LHS attributes, drop redundant FDs, combine. |
| 07 | [Anomalies](07-anomalies-in-the-relational-model.md) | Insert, delete and update problems caused by one big redundant table. |
| 08 | [ER → Relational Mapping](08-mapping-from-er-model-to-relational-model.md) | Make tables, then merge those with the same key; M:N keeps a junction table. |
| 09 | [Strategies for Schema Design](09-strategies-for-schema-design.md) | Top-down, bottom-up, inside-out, mixed; normalize vs denormalize; partitioning; constraints. |
| 10 | [Schema Integration](10-schema-integration.md) | Merge many schemas into one global schema by resolving naming, type, domain and constraint conflicts. |

## Key definitions

| Term | Meaning |
|---|---|
| **Relation / tuple / attribute** | Table / row / column. |
| **Degree** | Number of **columns**. |
| **Cardinality** | Number of **rows**. |
| **Relation instance** | The set of tuples at one moment. |
| **Domain constraint** | Values are atomic and from the column's allowed set. |
| **Key integrity** | Every relation has a key; key values unique and not NULL. |
| **Referential integrity** | An FK value must exist in the referenced table (or be NULL). |
| **Prime attribute** | Part of at least one candidate key; otherwise **non-prime**. |
| **Extraneous attribute** | Removing it does not change the closure of the FD set. |

## Keys at a glance

```
 Super keys (any set that identifies a row)
 └─ Candidate keys (minimal super keys)
    ├─ Primary key  (the chosen one: unique, NOT NULL)
    └─ Alternate keys (candidates not chosen)
```

| Pair | Difference |
|---|---|
| Super vs candidate | Candidate is **minimal** |
| Primary vs foreign | PK unique + NOT NULL; FK **can repeat and be NULL** |
| Unique vs secondary | Unique **enforces** no duplicates; secondary only helps search |
| Partial key | Identifies a weak entity only together with the owner's key |
| Surrogate key | System-generated id with no business meaning |

## Core algorithms

**Closure X⁺**
1. result = X.
2. For each FD `A → B` with A ⊆ result, add B.
3. Repeat until nothing new.

**Finding candidate keys**
- Attributes that **never appear on a RHS** must be in every key.
- Start from them, add attributes until X⁺ = all, then check minimality.

**Does `X → Y` follow from F?** Compute X⁺ under F; it holds if Y ⊆ X⁺.

**Equivalence F1 = F2**
1. Every FD of F1 derivable from F2 (closures under F2) → F2 ⊇ F1.
2. Every FD of F2 derivable from F1 → F1 ⊇ F2.
3. Both → equivalent.

**Canonical cover Fc**
1. Split RHS to single attributes.
2. Remove extraneous LHS attributes (use closure with the original F).
3. Remove redundant FDs (closure without that FD still gives the RHS).
4. Combine FDs with the same LHS.

## ER → tables

| ER construct | Tables |
|---|---|
| 1:1, total on one side | 1 merged table, key = the always-present side |
| 1:1, partial both sides | 2 tables, UNIQUE nullable FK |
| 1:N / N:1 | 2 tables, FK on the "many" side |
| M:N | 3 tables, junction PK = both FKs |
| Weak entity | Own table, PK = owner PK + partial key |
| Multivalued attribute (my addition) | Own table, PK = owner PK + value |

## Anomalies and schema conflicts

| Anomaly | Problem |
|---|---|
| **Insertion** | Can't add a fact until unrelated data exists |
| **Deletion** | Deleting one fact loses another |
| **Update** | Same fact in many rows; partial update → contradiction |

| Conflict (integration) | Example |
|---|---|
| Synonym | `CUSTOMER` vs `BUYER` |
| Homonym | `COURSE` = subject vs meal course |
| Type | Hostel as entity vs attribute |
| Domain | phone BIGINT vs VARCHAR; cm vs inches |
| Constraint | key roll_no vs key email |

## Common confusions

- **Degree = columns, cardinality = rows** in the relational model (in ER, cardinality means 1:1/1:N/M:N).
- Data can only **disprove** an FD; whether it holds comes from the meaning of the attributes.
- A super key with extra attributes is **not** a candidate key.
- In PostgreSQL a `UNIQUE` column allows **many NULLs** (my addition in the topic file).
- "F covers G" one way is not enough: equivalence and canonical cover need **both** directions.

### One line to remember
**Relations are tables of atomic values guarded by domain, key and referential constraints; keys go super ⊇ candidate ⊇ primary; FDs (X → Y) and closures find keys, test equivalence and build the canonical cover; bad design causes anomalies; ER maps to tables by merging same-key tables (M:N keeps a junction table); design with a clear strategy and integrate schemas by resolving naming, type, domain and constraint conflicts.**

## Practice questions

**Q1.** R(A, B, C, D, E) with F = { A → B, B → C, C → D, D → E }. Find A⁺ and all candidate keys.
<details><summary>Answer</summary>

A⁺: A → B → C → D → E, so **A⁺ = {A, B, C, D, E}**. A never appears on a RHS, so every key contains A; A alone works → the only candidate key is **A**. Prime: A. Non-prime: B, C, D, E.
</details>

**Q2.** Find the canonical cover of F = { A → BC, B → C, AB → D }.
<details><summary>Answer</summary>

1. Split: A → B, A → C, B → C, AB → D.
2. LHS of AB → D: A⁺ = {A, B, C, D} contains D → B is extraneous → **A → D**.
3. Redundancy: A → C is implied by A → B, B → C → delete. Others are needed.
4. Combine: **Fc = { A → BD, B → C }**.
</details>

**Q3.** Are F1 = { A → B, B → C } and F2 = { A → B, A → C } equivalent?
<details><summary>Answer</summary>

F2 from F1: A⁺ under F1 = {A, B, C} → A → C holds → F1 ⊇ F2.
F1 from F2: B⁺ under F2 = {B} → B → C fails.
**Not equivalent.**
</details>

**Q4.** A `Doctor` treats many `Patients`, and a `Patient` can see many `Doctors`. Each visit has a date. How many tables, and what is the key of the relationship table?
<details><summary>Answer</summary>

It is **M:N**, so **3 tables**: Doctor, Patient and Visit. Visit's key is (doctor_id, patient_id), with visit_date as an attribute. If the same pair can meet on several dates, add the date to the key: (doctor_id, patient_id, visit_date).
</details>
