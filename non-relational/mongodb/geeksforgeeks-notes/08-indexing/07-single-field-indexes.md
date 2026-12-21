# Single Field Indexes
> Part of **Indexing** (GeeksforGeeks MongoDB tutorial, section 8). Notes are in my own words.

A **single field index** indexes **one** field of the documents.
- The values are stored in an **ordered** structure, so lookups are fast.
- Each such index covers **one field**.
- **Queries and sorts** on that field run faster.
- **Full collection scans** are avoided.

## Index properties
You can add options to change how the index behaves:

| Property | Meaning |
|---|---|
| **Unique** | every value must be **different** across the collection |
| **Sparse** | only documents that **contain** the field are indexed; the rest are skipped |
| **Partial** | only documents that match a **filter** are indexed |

(These get full examples in the "Special Indexes" topic — my addition.)

## Sample data `books`
| _id | title | author | publishedYear |
|---|---|---|---|
| 1 | Learning Mongo | Asha Rao | 2021 |
| 2 | Data at Scale | Ravi Kumar | 2019 |
| 3 | Query Craft | Neha Shah | 2023 |

## Example 1: ascending index on one field
```javascript
db.books.drop();
db.books.insertMany([
  { _id: 1, title: "Learning Mongo", author: "Asha Rao",   publishedYear: 2021 },
  { _id: 2, title: "Data at Scale",  author: "Ravi Kumar", publishedYear: 2019 },
  { _id: 3, title: "Query Craft",    author: "Neha Shah",  publishedYear: 2023 }
]);

print(db.books.createIndex({ title: 1 }));
// result: title_1
```

## Example 2: descending index on one field
Good for "**newest first**" lists.

```javascript
db.books.drop();
db.books.insertMany([
  { _id: 1, title: "Learning Mongo", author: "Asha Rao",   publishedYear: 2021 },
  { _id: 2, title: "Data at Scale",  author: "Ravi Kumar", publishedYear: 2019 },
  { _id: 3, title: "Query Craft",    author: "Neha Shah",  publishedYear: 2023 }
]);

print(db.books.createIndex({ publishedYear: -1 }));
// result: publishedYear_-1
printjson(db.books.find({}, { _id: 0, title: 1, publishedYear: 1 }).sort({ publishedYear: -1 }).toArray());
// result:
// [ { title: 'Query Craft', publishedYear: 2023 },
//   { title: 'Learning Mongo', publishedYear: 2021 },
//   { title: 'Data at Scale', publishedYear: 2019 } ]
```

## Example 3: index on an embedded field
Now `author` is a sub-document. Use **dot notation** to index one field inside it.

```javascript
db.books.drop();
db.books.insertMany([
  { _id: 1, title: "Learning Mongo", author: { firstName: "Asha", lastName: "Rao" },   publishedYear: 2021 },
  { _id: 2, title: "Data at Scale",  author: { firstName: "Ravi", lastName: "Kumar" }, publishedYear: 2019 },
  { _id: 3, title: "Query Craft",    author: { firstName: "Neha", lastName: "Shah" },  publishedYear: 2023 }
]);

print(db.books.createIndex({ "author.firstName": 1 }));
// result: author.firstName_1
printjson(db.books.find({ "author.firstName": "Ravi" }, { _id: 0, title: 1 }).toArray());
// result: [ { title: 'Data at Scale' } ]
```

## Example 4: index on a whole embedded document
`{ author: 1 }` indexes the **entire** `author` object as one value. It helps only queries that match the **whole object**, with the fields in the **same order**. (The order detail is my addition.)

```javascript
db.books.drop();
db.books.insertMany([
  { _id: 1, title: "Learning Mongo", author: { firstName: "Asha", lastName: "Rao" } },
  { _id: 2, title: "Data at Scale",  author: { firstName: "Ravi", lastName: "Kumar" } }
]);

print(db.books.createIndex({ author: 1 }));
// result: author_1

// whole object, same field order -> matches
printjson(db.books.find({ author: { firstName: "Asha", lastName: "Rao" } }, { _id: 1 }).toArray());
// result: [ { _id: 1 } ]
// same fields, different order -> NO match
printjson(db.books.find({ author: { lastName: "Rao", firstName: "Asha" } }, { _id: 1 }).toArray());
// result: []
```

So for searching by first name, Example 3 (`"author.firstName"`) is usually the better choice.

## Benefits
- **Faster queries**: quick lookups on the indexed field.
- **Less disk I/O**: no full collection scans.
- **Faster sorting** when you sort by the indexed field.
- **Efficient access**: MongoDB finds and fetches only matching documents.

## Things to consider
- **Maintenance cost**: every index uses storage and slows down writes.
- **Selectivity**: an index helps most when the field has **many different values** (like `email`). A field with only a few values (like `status: "active"/"inactive"`) gives **little** benefit, because each value still matches a large part of the collection.
- **Query patterns**: index the fields you really use in **filters, sorts and aggregations**.

Selectivity, measured (my addition):

```javascript
db.people.drop();
const docs = [];
for (let i = 1; i <= 10000; i++) docs.push({ _id: i, email: "user" + i + "@example.com", active: i % 2 === 0 });
db.people.insertMany(docs);
db.people.createIndex({ email: 1 });
db.people.createIndex({ active: 1 });

const a = db.people.find({ email: "user77@example.com" }).explain("executionStats").executionStats;
print("email :", a.nReturned, a.totalDocsExamined);
// result: email : 1 1
const b = db.people.find({ active: true }).explain("executionStats").executionStats;
print("active:", b.nReturned, b.totalDocsExamined);
// result: active: 5000 5000
```

The `email` index narrows 10 000 documents to 1. The `active` index still has to fetch half the collection, so it barely helps.

## One line to remember
A single field index speeds up filters and sorts on one field; it pays off most on fields with many distinct values.

---
← [Types of Indexes](06-types-of-indexes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Compound Indexes](08-compound-indexes.md) →
