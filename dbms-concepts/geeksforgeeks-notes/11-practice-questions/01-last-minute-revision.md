# Last-minute revision
> Part of **DBMS Practice Questions** (GeeksforGeeks DBMS tutorial, section 11). Notes are in my own words.


| Topic | Remember this |
|---|---|
| ER → tables | Strong entity = 1 table. M:N relationship = its own table. 1:N = put FK on the "N" side. 1:1 with total participation on both sides = merge into 1 table. Multivalued attribute = separate table. |
| Weak entity | Has no key of its own. Key = owner's PK + partial key (discriminator). Always total participation in its identifying relationship. |
| Keys | Super key ⊇ candidate key (minimal) → one is chosen as primary key, the rest are alternate keys. Foreign key points to a key of another table. |
| Closure X+ | Start with X, keep adding RHS of every FD whose LHS is inside the set. If X+ = all attributes → X is a super key. |
| Finding candidate keys | Attributes **never on any RHS** must be in every key. Start from them and add others until closure = all. |
| Armstrong's axioms | Reflexivity, augmentation, transitivity. Derived: union, decomposition, pseudo-transitivity. |
| Canonical cover | 1) single attribute on RHS, 2) drop extraneous LHS attributes, 3) drop redundant FDs. |
| 1NF | Atomic values only, no repeating groups. |
| 2NF | 1NF + no non-prime attribute depends on **part** of a candidate key. |
| 3NF | For every X → A: X is a super key **or** A is prime. |
| BCNF | For every non-trivial X → A: X is a super key. (BCNF ⇒ 3NF ⇒ 2NF ⇒ 1NF) |
| Lossless join (2 parts) | R1 ∩ R2 must be a key of R1 or of R2. |
| Dependency preserving | (F1 ∪ F2 ∪ ...)+ = F+. 3NF can always be lossless + preserving; BCNF not always preserving. |
| Relational algebra | σ = rows, π = columns (removes duplicates), × = all pairs (\|R\|·\|S\|), ⋈ = join, ÷ = "for all". |
| SQL order of execution | FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT. |
| NULL traps | `COUNT(col)` skips NULLs. `x = NULL` is never true. `NOT IN (list with NULL)` returns no rows. |
| ACID | Atomicity (undo log), Consistency (constraints + correct code), Isolation (locks / MVCC), Durability (redo log / WAL). |
| Conflict | Two ops on the **same item**, from **different transactions**, at least one is a **write**. |
| Conflict serializable | Precedence graph has **no cycle**. Serial order = topological order. |
| View serializable | Same initial reads, same reads-from, same final writes as some serial schedule. Every conflict-serializable schedule is view-serializable, not the reverse (blind writes). |
| Recoverable → cascadeless → strict | Recoverable: reader commits after writer. Cascadeless: read only committed data. Strict: no read **or write** of uncommitted data. |
| 2PL | Growing phase then shrinking phase → conflict serializable, but deadlocks are still possible. Strict 2PL holds X-locks till commit → no cascading rollback. Rigorous 2PL holds all locks till commit. |
| Timestamp ordering | Older transaction must go first. Thomas write rule: an outdated write is **ignored** instead of rolling back. |
| B+ tree | All data pointers in leaves; leaves linked. Internal order p: p·(block ptr) + (p−1)·(key) ≤ block size. |
| Index types | Primary (on sorted key, sparse), clustering (on sorted non-key), secondary (dense). Only **one** clustered index per table. |
| DELETE / TRUNCATE / DROP | DELETE = DML, row by row, WHERE allowed. TRUNCATE = DDL, all rows, fast. DROP = removes the table itself. |

---
[Section overview](README.md) · [Quick view](notes.md) | [ER Model](02-er-model.md) →
