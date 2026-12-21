# Embedded Documents in MongoDB
> Part of **Transactions and Data Modeling** (GeeksforGeeks MongoDB tutorial, section 9). Notes are in my own words.

An **embedded document** (also called a **nested document** or sub-document) is a document stored **inside another document**, as the value of a field. This builds a **hierarchy** of data.

The main benefit: related data comes back in **one query**, which is great for **read-heavy** apps.

Key characteristics:
- Documents **inside** documents (a nested structure).
- Hierarchies (whole → part) are shown **naturally**.
- **One query** returns the related data.
- Fewer **joins between collections** are needed.

> **Limits:** nesting can go at most **100 levels** deep, and the whole document must stay within **16 MB**.

## Creating embedded documents
- Use **nested curly braces** `{ }` as a field's value.
- Related data becomes **sub-documents under a parent field**.
- You can nest at **several levels**.
- You read it all with **one query**.

### Syntax
```javascript
// no-run
db.collection.insertOne({
  field1: value1,
  field2: value2,
  parentField: {                 // level 1: embedded document
    subField1: valueA,
    subField2: valueB,
    deeperField: {               // level 2: embedded inside embedded
      innerField1: valueC
    }
  }
});
```

### Example 1: a name as an embedded document
```javascript
db.courses.drop();
db.courses.insertOne({
  _id: 1,
  instructor: { first: "Karan", middle: "Dev", last: "Malhotra" },
  title: "Intro to NoSQL"
});
printjson(db.courses.findOne({ _id: 1 }));
// result: { _id: 1, instructor: { first: 'Karan', middle: 'Dev', last: 'Malhotra' }, title: 'Intro to NoSQL' }
```

### Example 2: course details with nested payment details (two levels)
```javascript
db.courses.drop();
db.courses.insertMany([
  { _id: 1, instructor: { first: "Karan", middle: "Dev", last: "Malhotra" }, title: "Intro to NoSQL" },
  {
    _id: 2,
    title: "MongoDB in Practice",
    details: {
      durationWeeks: 6,
      level: "intermediate",
      payment: {                     // embedded inside "details"
        fee: 4999,
        currency: "INR",
        emi: true
      }
    }
  }
]);

print(db.courses.countDocuments());
// result: 2

// dot notation goes through each level
printjson(db.courses.find({ "details.payment.emi": true }, { _id: 0, title: 1, "details.payment.fee": 1 }).toArray());
// result: [ { title: 'MongoDB in Practice', details: { payment: { fee: 4999 } } } ]
```
Now the `courses` collection has two documents, and both use nested documents.

## Querying and updating nested fields (my addition)
```javascript
db.courses.drop();
db.courses.insertOne({
  _id: 2,
  title: "MongoDB in Practice",
  details: { durationWeeks: 6, payment: { fee: 4999, currency: "INR" } }
});

// 1) dot notation for one nested field (most common)
print(db.courses.countDocuments({ "details.payment.fee": { $lt: 5000 } }));
// result: 1

// 2) matching the WHOLE sub-document needs the exact same fields in the exact same order
print(db.courses.countDocuments({ "details.payment": { currency: "INR", fee: 4999 } }));
// result: 0   (wrong field order)
print(db.courses.countDocuments({ "details.payment": { fee: 4999, currency: "INR" } }));
// result: 1

// 3) update one nested field without touching its neighbours
db.courses.updateOne({ _id: 2 }, { $set: { "details.payment.fee": 3999 } });
printjson(db.courses.findOne({ _id: 2 }, { _id: 0, details: 1 }));
// result: { details: { durationWeeks: 6, payment: { fee: 3999, currency: 'INR' } } }
```

## SQL ↔ MongoDB (my addition)
| SQL | MongoDB |
|---|---|
| separate `payment` table + join | `details.payment` sub-document |
| `SELECT p.fee FROM ... JOIN ...` | projection `{ "details.payment.fee": 1 }` |
| `UPDATE payment SET fee = ...` | `$set: { "details.payment.fee": ... }` |

## One line to remember
Embedded documents are **objects inside objects**; reach them with **dot notation**, and stay under **100 levels and 16 MB**.

---
← [Creating Relationships in MongoDB](05-creating-relationships-in-mongodb.md) | [Section overview](README.md) · [Quick view](notes.md) | [JSON Schema Validation in MongoDB](07-json-schema-validation-in-mongodb.md) →
