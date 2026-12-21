# Denormalization of Data in MongoDB
> Part of **NoSQL Querying and Design** (GeeksforGeeks NoSQL tutorial, section 4). Notes are in my own words.

**Denormalization** means storing related data **together** (often with some **copies**) so reads are faster. Key points:

- It **speeds up reads** because related data is already in one place.
- It **cuts down joins** (`$lookup`) and the number of queries.
- It can be done in two ways:
  1. **Embedded documents** (put the child data inside the parent), or
  2. **References plus some duplicated fields** (keep the ID, but also copy the fields you read most, like a name). This second style is often called the **extended reference pattern**. (my addition: the name)

## Example: a shop with customers and orders
The page compares the two designs for a user with two orders. My version uses the customer Neha.

### 1. Normalized design (references)
- `customers` and `orders` are **separate collections**, linked by IDs.
- The customer keeps an array of order IDs; each order keeps `customer_id` pointing back.
- To show a customer with her orders, you need `$lookup` (MongoDB's version of a SQL **JOIN**). It works, but it adds **work at read time**.

```javascript
db.customers.drop();
db.orders.drop();

db.customers.insertOne({ _id: 1, name: "Neha", email: "neha@ex.com", order_ids: [ 101, 102 ] });
db.orders.insertMany([
  { _id: 101, customer_id: 1, date: ISODate("2026-03-15"), total: 750 },
  { _id: 102, customer_id: 1, date: ISODate("2026-04-02"), total: 1200 }
]);

// JOIN-like read: match the order_ids array against orders._id
printjson(db.customers.aggregate([
  { $match: { _id: 1 } },
  { $lookup: { from: "orders", localField: "order_ids", foreignField: "_id", as: "order_details" } }
]).toArray());
// result: [ { _id: 1, name: 'Neha', email: 'neha@ex.com', order_ids: [ 101, 102 ],
//             order_details: [
//               { _id: 101, customer_id: 1, date: ISODate('2026-03-15T00:00:00.000Z'), total: 750 },
//               { _id: 102, customer_id: 1, date: ISODate('2026-04-02T00:00:00.000Z'), total: 1200 } ] } ]
```

### 2. Denormalized design (embedding)
- The orders live **inside** the customer document in an `orders` array.
- A plain `find` by `_id` returns the customer **and** all her orders. No second query, no `$lookup`.

```javascript
db.customers.drop();
db.customers.insertOne({
  _id: 1, name: "Neha", email: "neha@ex.com",
  orders: [
    { order_id: 101, date: ISODate("2026-03-15"), total: 750 },
    { order_id: 102, date: ISODate("2026-04-02"), total: 1200 }
  ]
});

printjson(db.customers.find({ _id: 1 }).toArray());
// result: [ { _id: 1, name: 'Neha', email: 'neha@ex.com',
//             orders: [ { order_id: 101, date: ISODate('2026-03-15T00:00:00.000Z'), total: 750 },
//                       { order_id: 102, date: ISODate('2026-04-02T00:00:00.000Z'), total: 1200 } ] } ]
```

SQL ↔ MongoDB (my addition):

| Need | SQL (normalized) | MongoDB normalized | MongoDB denormalized |
|---|---|---|---|
| customer + orders | `SELECT ... FROM customers c JOIN orders o ON o.customer_id = c.id` | `aggregate([$match, $lookup])` | `find({ _id: 1 })` |
| add an order | `INSERT INTO orders ...` | `insertOne` into `orders` (+ push ID) | `updateOne({_id:1}, { $push: { orders: {...} } })` |

## The trade-off, shown in code (my addition)
Here the **product name is copied into every order** (extended reference). Reads are easy, but when the product is renamed, **every copy** must be updated, or the data becomes **inconsistent**.

```javascript
db.products.drop();
db.orders.drop();

db.products.insertOne({ _id: "P1", name: "USB Cable", price: 199 });
db.orders.insertMany([
  { _id: 1, customer: "Asha",  product: { id: "P1", name: "USB Cable" }, qty: 2 },   // copy of name
  { _id: 2, customer: "Ravi",  product: { id: "P1", name: "USB Cable" }, qty: 1 },
  { _id: 3, customer: "Karan", product: { id: "P1", name: "USB Cable" }, qty: 5 }
]);

// Fast read: no $lookup needed to show the product name
printjson(db.orders.find({ customer: "Ravi" }, { _id: 0, "product.name": 1, qty: 1 }).toArray());
// result: [ { product: { name: 'USB Cable' }, qty: 1 } ]

// The product is renamed in the master collection...
db.products.updateOne({ _id: "P1" }, { $set: { name: "USB-C Cable" } });

// ...but the copies are now stale (inconsistent)
print(db.orders.countDocuments({ "product.name": "USB Cable" }));
// result: 3

// Fix: update every copy too (one updateMany here; in real life this may touch millions of docs)
const r = db.orders.updateMany({ "product.id": "P1" }, { $set: { "product.name": "USB-C Cable" } });
print(r.modifiedCount);
// result: 3
```

Note: for **orders**, keeping the **old** name can actually be correct (the invoice should show what was bought at the time). Copy data on purpose, and decide per field whether copies must follow the master. (my addition)

## Advantages of denormalization
- **Faster reads**: related data comes back in **one** query.
- **Simpler queries**: fewer `$lookup` stages.
- Fits **read-heavy** work, like dashboards and analytics.
- **Scales better** and gives **lower latency** in large systems (no cross-server joins).
- **Better caching**: the data you need sits together, so the working set is smaller.

## Disadvantages
- **More duplicated data**, so more storage.
- **Harder updates**: a change may have to be made in many places.
- **Risk of inconsistency** if some copies are not updated.
- **Bigger documents** can make **writes slower**.
- You must design carefully to stay under the **document size limit** (16 MB in MongoDB).

## Best practices
1. **Embed** data that is **small** and **read often**.
2. **Do not embed** data that is **large** or **changes often**.
3. Use **references**, and add **copies of the fields you read most** (extended reference).
4. **Watch document sizes** and **tune indexes**.
5. Denormalize **only** when it gives a **clear speed benefit**.

## One line to remember
Denormalization buys **fast, simple reads** by paying with **storage and harder updates**; copy only the fields you read often and change rarely.

---
← [Schema Design and Relationships in Document Databases](06-schema-design-and-relationships-in-document.md) | [Section overview](README.md) · [Quick view](notes.md) | [Related topic: Strategies for Migrating from SQL to NoSQL](08-related-topic-strategies-for-migrating-from-sql.md) →
