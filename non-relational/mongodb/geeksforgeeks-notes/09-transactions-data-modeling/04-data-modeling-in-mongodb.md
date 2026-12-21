# Data Modeling in MongoDB
> Part of **Transactions and Data Modeling** (GeeksforGeeks MongoDB tutorial, section 9). Notes are in my own words.

**Data modeling** means deciding how to shape your **documents and collections** so they match the way your app **reads and writes** data.

Goals:
- fast queries,
- room to **scale** later,
- good use of MongoDB's **flexible schema**.

What data modeling covers:
- Designing document and collection structures for **efficient storage and queries**.
- Using the **flexible schema** for data that changes shape over time.
- Optimizing for the app's **read and write patterns**.
- Better performance through **storage efficiency and indexing**.
- Planning for **scalability** and new requirements.

Big difference from SQL (my addition): in SQL you first normalize the data, then write queries. In MongoDB you first list the **queries**, then design documents that answer them cheaply.

## The two data model designs
There are two main strategies. Choose based on the situation.

```
  EMBEDDED (one document)                 NORMALIZED (references)
  ┌────────────────────────────┐          ┌──────────────┐
  │ student                    │          │ students     │◀──────────┐
  │  _id, studentId            │          │ _id, studId  │           │ stdRef
  │  personal: { ... }         │          └──────────────┘           │
  │  contact:  { ... }         │          ┌──────────────┐  ┌─────────┴────┐  ┌──────────────┐
  │  address:  { ... }         │          │ personal     │  │ contacts     │  │ addresses    │
  └────────────────────────────┘          │ stdRef, ...  │  │ stdRef, ...  │  │ stdRef, ...  │
                                          └──────────────┘  └──────────────┘  └──────────────┘
```

### 1. Embedded data model
Related data is stored as **sub-documents inside one document**. You don't need joins.

```javascript
db.students.drop();
db.students.insertOne({
  _id: 1,
  studentId: "STU-2026-01",
  personal: { firstName: "Asha", lastName: "Verma", dob: ISODate("2005-08-14") },
  contact:  { email: "asha@college.test", phone: "98000 11111" },
  address:  { city: "Pune", state: "Maharashtra", pin: "411001" }
});

// one query returns everything about Asha
printjson(db.students.findOne({ studentId: "STU-2026-01" }, { _id: 0, "contact.email": 1, "address.city": 1 }));
// result: { contact: { email: 'asha@college.test' }, address: { city: 'Pune' } }

// one atomic update can change two sub-documents together
db.students.updateOne({ _id: 1 }, { $set: { "contact.phone": "98000 22222", "address.city": "Mumbai" } });
printjson(db.students.findOne({ _id: 1 }, { _id: 0, "contact.phone": 1, "address.city": 1 }));
// result: { contact: { phone: '98000 22222' }, address: { city: 'Mumbai' } }
```
In real apps `_id` is often `ObjectId()` (generated automatically). I use small numbers so the output is stable.

| Advantages | Disadvantages |
|---|---|
| **Faster reads** — one query gets all related data | **Duplicate data** — the same info may be copied into many documents, using more storage |
| **Atomic writes** — one document is updated all at once | **Size limit** — a document can be at most **16 MB** |

### 2. Normalized data model
Related data lives in **separate collections**, linked by **references** (IDs). Good for big, shared or hierarchical data.

```javascript
db.students.drop();
db.personal.drop();
db.contacts.drop();
db.addresses.drop();

db.students.insertOne({ _id: 1, studentId: "STU-2026-01" });
db.personal.insertOne({ _id: 11, stdRef: 1, firstName: "Asha", lastName: "Verma" });
db.contacts.insertOne({ _id: 21, stdRef: 1, email: "asha@college.test" });
db.addresses.insertOne({ _id: 31, stdRef: 1, city: "Pune", pin: "411001" });

// to rebuild the full picture we must join (here with $lookup)
printjson(db.students.aggregate([
  { $match: { _id: 1 } },
  { $lookup: { from: "personal",  localField: "_id", foreignField: "stdRef", as: "personal" } },
  { $lookup: { from: "addresses", localField: "_id", foreignField: "stdRef", as: "address" } },
  { $project: { _id: 0, studentId: 1, name: { $first: "$personal.firstName" }, city: { $first: "$address.city" } } }
]).toArray());
// result: [ { studentId: 'STU-2026-01', name: 'Asha', city: 'Pune' } ]
```

| Advantages | Disadvantages |
|---|---|
| **Less duplication** — shared data is stored once | **Slower reads** — needs several queries or `$lookup` joins |
| Good for **many-to-many** relationships | Relationships across collections are **harder to manage** (no foreign keys) |

## Advantages of doing data modeling
- Better app **performance** from a schema built for the queries.
- **Faster development**, because documents map easily to objects in code.
- Clearer **understanding** of the data, plus agreed standards and validation.
- Easier **scaling and maintenance** over the long run.

## Best practices
1. **Design around the app's needs** — model data the way it is queried and updated.
2. **Separate collections by entity** — keep unrelated things (students vs. invoices) in different collections.
3. **Embed data that is read together** — put it in one document.
4. **Avoid heavy joins at read time** — it is better to do the "joining" work when you **write** (copy the needed fields in) than on every read.
5. **Use the aggregation framework** for complex queries and transformations.

## Embed or reference? A quick rule table (my addition)
| Situation | Choose |
|---|---|
| Child data is always read with the parent | **Embed** |
| One-to-few (a person's 2–3 addresses) | **Embed** (array) |
| One-to-many that can grow without limit (a product's reviews, log lines) | **Reference** (or bucket) |
| Many-to-many (students ↔ courses) | **Reference** (array of ids) |
| Child is updated often and on its own | **Reference** |
| Child is shared by many parents and must stay the same everywhere | **Reference** |

## SQL ↔ MongoDB (my addition)
| SQL | MongoDB |
|---|---|
| table | collection |
| row | document |
| normalize into many tables | **embed** or **reference**, chosen by query pattern |
| `FOREIGN KEY` | a reference field (not enforced by the server) |
| `JOIN` | `$lookup` (or no join at all, by embedding) |
| fixed columns | flexible fields + optional `$jsonSchema` validation |

## One line to remember
**Embed** what you read together, **reference** what grows without limit or is shared.

---
← [Transactions in Mongoose](03-transactions-in-mongoose.md) | [Section overview](README.md) · [Quick view](notes.md) | [Creating Relationships in MongoDB](05-creating-relationships-in-mongodb.md) →
