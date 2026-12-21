# Normalization (recap)
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

- **Normalization** = splitting tables so each fact is stored **once**. It removes **redundancy** and the **insert, update and delete anomalies** it causes.
- It is guided by **functional dependencies** and done in steps called **normal forms**.
- Good decompositions are **lossless** (joining back gives the original rows) and ideally **dependency preserving**.
- Too much normalization means many joins, so read-heavy systems sometimes **denormalize** on purpose.

Full notes: [Normalization](../../../../dbms-concepts/geeksforgeeks-notes/04-normalization/notes.md)

---
← [Mapping ER Model to Relational Model (recap)](03-mapping-er-model-to-relational-model.md) | [Section overview](README.md) · [Quick view](notes.md) | [Functional Dependency and Attribute Closure (recap)](05-functional-dependency-and-attribute-closure.md) →
