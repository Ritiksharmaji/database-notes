# Schema Design Patterns (my addition)
> Part of **Transactions and Data Modeling** (GeeksforGeeks MongoDB tutorial, section 9). Notes are in my own words.

These patterns are common answers to "how should I shape this data?". The subset pattern is named on the relationships page; the full examples here are my addition.

## Subset pattern (my addition)
Keep only the **most-used part** of a big list in the main document; keep the rest in another collection.

```javascript
db.products.drop();
db.reviews.drop();

db.reviews.insertMany([
  { _id: 1, productId: "P1", by: "Asha",  stars: 5, at: ISODate("2026-03-01") },
  { _id: 2, productId: "P1", by: "Ravi",  stars: 3, at: ISODate("2026-03-05") },
  { _id: 3, productId: "P1", by: "Neha",  stars: 4, at: ISODate("2026-03-09") },
  { _id: 4, productId: "P1", by: "Karan", stars: 2, at: ISODate("2026-03-12") }
]);

// product page needs only the 2 newest reviews -> embed just those
const latest = db.reviews.find({ productId: "P1" }, { _id: 0, by: 1, stars: 1 })
                         .sort({ at: -1 }).limit(2).toArray();
db.products.insertOne({ _id: "P1", name: "Desk Lamp", recentReviews: latest });

printjson(db.products.findOne({ _id: "P1" }));
// result: { _id: 'P1', name: 'Desk Lamp', recentReviews: [ { by: 'Karan', stars: 2 }, { by: 'Neha', stars: 4 } ] }
print(db.reviews.countDocuments({ productId: "P1" }));   // "see all reviews" page reads this
// result: 4
```

## Bucket pattern (my addition)
Group many small, time-based items (sensor readings, log lines) into **one document per time window**. Fewer, bigger documents; no unbounded arrays.

```javascript
db.readings.drop();

function addReading(sensor, at, temp) {
  const hour = new Date(at); hour.setUTCMinutes(0, 0, 0);
  db.readings.updateOne(
    { sensor: sensor, hour: hour, count: { $lt: 60 } },      // max 60 per bucket
    { $push: { values: { at: at, temp: temp } }, $inc: { count: 1, sum: temp } },
    { upsert: true }
  );
}
addReading("lab-1", ISODate("2026-03-15T10:05:00Z"), 24);
addReading("lab-1", ISODate("2026-03-15T10:20:00Z"), 26);
addReading("lab-1", ISODate("2026-03-15T11:02:00Z"), 25);

printjson(db.readings.find({}, { _id: 0, sensor: 1, hour: 1, count: 1, sum: 1 }).sort({ hour: 1 }).toArray());
// result: [ { hour: ISODate('2026-03-15T10:00:00.000Z'), sensor: 'lab-1', count: 2, sum: 50 },
//           { hour: ISODate('2026-03-15T11:00:00.000Z'), sensor: 'lab-1', count: 1, sum: 25 } ]
```
(MongoDB's built-in **time series collections** do this bucketing for you automatically.)

## Computed pattern
Store a value that is **expensive to calculate** (a total, an average, a count) and update it **when you write**, instead of computing it on every read.

```javascript
db.courseStats.drop();
db.courseStats.insertOne({ _id: "DB1", ratingsCount: 0, ratingsSum: 0, avgRating: 0 });

function rate(courseId, stars) {
  db.courseStats.updateOne({ _id: courseId }, [
    { $set: { ratingsCount: { $add: ["$ratingsCount", 1] }, ratingsSum: { $add: ["$ratingsSum", stars] } } },
    { $set: { avgRating: { $round: [{ $divide: ["$ratingsSum", "$ratingsCount"] }, 2] } } }
  ]);
}
rate("DB1", 5); rate("DB1", 4); rate("DB1", 4);

printjson(db.courseStats.findOne({ _id: "DB1" }));
// result: { _id: 'DB1', ratingsCount: 3, ratingsSum: 13, avgRating: 4.33 }
```

## Extended reference pattern
Keep the reference id **and** copy the few fields you **always show** with it. This removes most `$lookup`s. The copied fields should change rarely.

```javascript
db.customers.drop();
db.orders.drop();
db.customers.insertOne({ _id: "cust7", name: "Neha Sharma", city: "Pune", phone: "98000 33333", loyalty: "gold" });

const c = db.customers.findOne({ _id: "cust7" });
db.orders.insertOne({
  _id: 5001,
  customer: { id: c._id, name: c.name, city: c.city },   // extended reference
  items: [{ sku: "PEN", qty: 10 }],
  total: 150
});

// the order list shows name and city with no join
printjson(db.orders.find({}, { _id: 1, "customer.name": 1, "customer.city": 1, total: 1 }).toArray());
// result: [ { _id: 5001, customer: { name: 'Neha Sharma', city: 'Pune' }, total: 150 } ]
```

| Pattern | Problem it solves | Trade-off |
|---|---|---|
| **Subset** | main document too big | the rest needs a second query |
| **Bucket** | millions of tiny documents / unbounded arrays | more complex writes |
| **Computed** | the same heavy calculation on every read | extra work on every write |
| **Extended reference** | too many `$lookup`s | copied fields must be kept in sync |

## One line to remember
Patterns trade a little **write-time work or duplication** for much **cheaper reads**.

---
← [JSON Schema Validation in MongoDB](07-json-schema-validation-in-mongodb.md) | [Section overview](README.md) · [Quick view](notes.md) | [Scaling in MongoDB](09-scaling-in-mongodb.md) →
