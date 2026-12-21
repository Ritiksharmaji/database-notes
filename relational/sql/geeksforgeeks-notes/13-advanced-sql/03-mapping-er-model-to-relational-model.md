# Mapping ER Model to Relational Model (recap)
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

- **Strong entity** → table; key attribute → primary key.
- **Weak entity** → table whose PK = owner's PK + partial key; FK to owner (usually `ON DELETE CASCADE`).
- **1:1** → FK (with `UNIQUE`) on either side, preferably the total-participation side.
- **1:N** → FK on the "many" side.
- **M:N** → a new junction table with both FKs as a composite PK; relationship attributes go there.
- **Multivalued attribute** → its own table; **composite attribute** → separate columns; **derived attribute** → computed, not stored.

Full notes: [Mapping from ER Model to Relational Model](../../../../dbms-concepts/geeksforgeeks-notes/03-relational-model-and-fd/notes.md) (section "Mapping from ER Model to Relational Model").

---
← [How to Draw an ER Diagram](02-how-to-draw-an-er-diagram.md) | [Section overview](README.md) · [Quick view](notes.md) | [Normalization (recap)](04-normalization.md) →
