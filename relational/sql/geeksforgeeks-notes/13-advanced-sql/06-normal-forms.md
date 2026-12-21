# Normal Forms (recap)
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

| Normal form | Rule in one line |
|---|---|
| **1NF** | every cell holds one atomic value; no repeating groups |
| **2NF** | 1NF + no **partial dependency** (non-key column depending on part of a composite key) |
| **3NF** | 2NF + no **transitive dependency** (non-key → non-key); for every X → A, X is a superkey or A is prime |
| **BCNF** | for every non-trivial X → A, X is a **superkey** |
| **4NF** | BCNF + no non-trivial **multivalued dependency** |
| **5NF** | no **join dependency** that is not implied by candidate keys |

Full notes: [Normal Forms in DBMS](../../../../dbms-concepts/geeksforgeeks-notes/04-normalization/notes.md) (section "Normal Forms in DBMS" and "How to Find the Highest Normal Form of a Relation").

---
← [Functional Dependency and Attribute Closure (recap)](05-functional-dependency-and-attribute-closure.md) | [Section overview](README.md) · [Quick view](notes.md) | [Types of Functional Dependencies](07-types-of-functional-dependencies.md) →
