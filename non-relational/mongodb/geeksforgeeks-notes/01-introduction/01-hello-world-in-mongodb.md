# Hello World in MongoDB (my addition)
> Part of **Introduction to NoSQL and MongoDB** (GeeksforGeeks MongoDB tutorial, section 1). Notes are in my own words.

In SQL, the first program is usually `SELECT 'Hello World';`. In MongoDB, the "hello world" is: **put one document in a collection and read it back**.

```javascript
db.greetings.drop();

// 1. insert one document (the collection is created automatically)
db.greetings.insertOne({ _id: 1, message: "Hello World", from: "Asha" });

// 2. read it back
printjson(db.greetings.findOne({ _id: 1 }));
// result: { _id: 1, message: 'Hello World', from: 'Asha' }

// 3. read only the message
print(db.greetings.findOne({ _id: 1 }).message);
// result: Hello World
```

What happened:
1. `db` is the **current database**. `greetings` is a **collection** (like a table).
2. `insertOne()` stored one **document** (like a row, but written as a JSON-like object).
3. We never ran `CREATE TABLE`. MongoDB **creates the collection on the first insert**.
4. `findOne()` returns one matching document as a normal JavaScript object, so `.message` works.

## Why learn MongoDB? (my addition)
- **Most popular document database.** It is used in many job descriptions, especially for **MERN / MEAN** stacks (MongoDB, Express, React/Angular, Node).
- **Data looks like your code.** A document is basically a JSON object, so a JavaScript or Java object maps to it directly, with no ORM table mapping.
- **Flexible schema.** You can add a new field tomorrow without an `ALTER TABLE` on millions of rows.
- **Scales out.** Replication (copies) and sharding (splitting data across servers) are built in.
- **Rich queries.** Filters, indexes, a powerful aggregation pipeline, text search, geospatial queries, and ACID transactions.
- **Free to start.** Community Server runs locally, and MongoDB Atlas has a free cloud tier (M0).
- **Good contrast with SQL.** Learning both helps you choose the right tool and answer "SQL vs NoSQL" interview questions.

One line to remember: **a MongoDB "hello world" is one `insertOne()` and one `findOne()`; collections appear on the first insert.**

---
[Section overview](README.md) · [Quick view](notes.md) | [Introduction to NoSQL](02-introduction-to-nosql.md) →
