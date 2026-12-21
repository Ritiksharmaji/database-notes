# Transactions and Data Modeling

GeeksforGeeks MongoDB tutorial — section 09. Notes are in my own words.

This section has two halves:

| Part | Topics | Main question it answers |
|---|---|---|
| **Transactions** | transactions, ACID, Mongoose transactions | How do I change many documents so that **all** changes happen or **none**? |
| **Data modeling** | data modelling, relationships, embedded documents, JSON Schema validation, scaling | How should I **shape** my documents and collections, and how do I keep them valid and fast as they grow? |

Setup used in these notes (my addition):
- Normal examples run on a standalone server (`mongodb://127.0.0.1:27017`).
- Transaction examples need a **replica set**. Their code blocks start with `// replset` and run on `mongodb://127.0.0.1:27018/?replicaSet=rs0`.
- MongoDB server **9.0**, shell **mongosh**.

## Topics

- [x] Transactions in MongoDB → [`01-transactions-in-mongodb.md`](01-transactions-in-mongodb.md)
- [x] How ACID Transactions Work in MongoDB → [`02-how-acid-transactions-work-in-mongodb.md`](02-how-acid-transactions-work-in-mongodb.md)
- [x] Transactions in Mongoose → [`03-transactions-in-mongoose.md`](03-transactions-in-mongoose.md)
- [x] Data Modeling in MongoDB → [`04-data-modeling-in-mongodb.md`](04-data-modeling-in-mongodb.md)
- [x] Creating Relationships in MongoDB → [`05-creating-relationships-in-mongodb.md`](05-creating-relationships-in-mongodb.md)
- [x] Embedded Documents in MongoDB → [`06-embedded-documents-in-mongodb.md`](06-embedded-documents-in-mongodb.md)
- [x] JSON Schema Validation in MongoDB → [`07-json-schema-validation-in-mongodb.md`](07-json-schema-validation-in-mongodb.md)
- [x] Schema Design Patterns (my addition) → [`08-schema-design-patterns.md`](08-schema-design-patterns.md)
- [x] Scaling in MongoDB → [`09-scaling-in-mongodb.md`](09-scaling-in-mongodb.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
