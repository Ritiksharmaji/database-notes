# Normalization

GeeksforGeeks DBMS tutorial — section 04. Notes are in my own words.

How to read the SQL in this file:
- Every ```sql block runs alone on PostgreSQL 17 in a fresh database. It drops and creates its own tables.
- For each normal form I keep the **original (bad) table** and the **decomposed (good) tables** side by side, then run a **lossless-join proof**: join the small tables back and compare with the original using `EXCEPT` in both directions. **0 extra rows and 0 missing rows = lossless.** (my addition: this proof style)

---

## Topics

- [x] The Problem of Redundancy → [`01-the-problem-of-redundancy.md`](01-the-problem-of-redundancy.md)
- [x] Introduction to Database Normalization → [`02-introduction-to-database-normalization.md`](02-introduction-to-database-normalization.md)
- [x] Normal Forms in DBMS → [`03-normal-forms-in-dbms.md`](03-normal-forms-in-dbms.md)
- [x] Domain-Key Normal Form (DKNF) → [`04-domain-key-normal-form.md`](04-domain-key-normal-form.md)
- [x] Dependency Preserving Decomposition → [`05-dependency-preserving-decomposition.md`](05-dependency-preserving-decomposition.md)
- [x] Lossless Decomposition → [`06-lossless-decomposition.md`](06-lossless-decomposition.md)
- [x] How to Find the Highest Normal Form of a Relation → [`07-how-to-find-the-highest-normal-form-of-a-relation.md`](07-how-to-find-the-highest-normal-form-of-a-relation.md)
- [x] Denormalization → [`08-denormalization.md`](08-denormalization.md)
- [x] Data Replication → [`09-data-replication.md`](09-data-replication.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
