# Functional Dependency and Attribute Closure (recap)
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

- **FD `X → Y`**: rows that agree on X must agree on Y. X = **determinant**, Y = **dependent**.
- Data can only **disprove** an FD; the real rule comes from the meaning of the columns.
- **Attribute closure X⁺** = every attribute that X determines. Start with X, keep adding the RHS of any FD whose LHS is already inside, until nothing changes.
- If X⁺ contains **all** attributes, X is a **superkey**; a minimal superkey is a **candidate key**.
- Closure is also used to test FD equivalence and to find a **canonical cover**.

Full notes: [Functional Dependency, Attribute Closure, Canonical Cover](../../../../dbms-concepts/geeksforgeeks-notes/03-relational-model-and-fd/notes.md)

---
← [Normalization (recap)](04-normalization.md) | [Section overview](README.md) · [Quick view](notes.md) | [Normal Forms (recap)](06-normal-forms.md) →
