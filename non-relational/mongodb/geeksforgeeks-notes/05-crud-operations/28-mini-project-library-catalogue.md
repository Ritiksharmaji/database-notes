# Mini project: Library Catalogue (my addition)
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

A small library system that uses **every** method from this section. One script, three collections:

```
  books                         members                 loans (log)
  { _id: "B1", title,           { _id: "M1", name,      { _id, bookId, memberId,
    author: {first,last},         city, phone? }          issued, returned? }
    tags: [...], copies,
    ratings: [ {by, stars} ] }
```

```javascript
// ---------- setup: clean slate ----------
["books", "members", "loans", "counters", "archive"].forEach(c => db.getCollection(c).drop());

// ---------- CREATE ----------
db.createCollection("books");                                     // explicit
db.books.insertOne({ _id: "B1", title: "Wings of Fire", author: { first: "A.P.J.", last: "Kalam" },
                     tags: ["biography", "india"], copies: 3, ratings: [ { by: "M1", stars: 5 } ] });
db.books.insertMany([
  { _id: "B2", title: "The Guide", author: { first: "R.K.", last: "Narayan" },
    tags: ["fiction", "india"], copies: 2, ratings: [ { by: "M2", stars: 4 }, { by: "M1", stars: 2 } ] },
  { _id: "B3", title: "Malgudi Days", author: { first: "R.K.", last: "Narayan" },
    tags: ["fiction", "short-stories"], copies: 0, ratings: [] },
  { _id: "B4", title: "Clean Code", author: { first: "Robert", last: "Martin" },
    tags: ["programming"], copies: 1, ratings: [ { by: "M3", stars: 5 } ] }
]);
db.members.insertMany([                                            // implicit collection creation
  { _id: "M1", name: "Asha", city: "Pune", phone: "98200-11111" },
  { _id: "M2", name: "Ravi", city: "Goa",  phone: null },
  { _id: "M3", name: "Neha", city: "Pune" }
]);
db.books.createIndex({ "author.last": 1 });

// ---------- READ ----------
// all fiction books by Narayan, titles only, A-Z
printjson(db.books.find({ "author.last": "Narayan", tags: "fiction" }, { _id: 0, title: 1 }).sort({ title: 1 }).toArray());
// result: [ { title: 'Malgudi Days' }, { title: 'The Guide' } ]

// one book, with only its first rating
printjson(db.books.findOne({ _id: "B2" }, { _id: 0, title: 1, ratings: { $slice: 1 } }));
// result: { title: 'The Guide', ratings: [ { by: 'M2', stars: 4 } ] }

// books where member M1 gave fewer than 3 stars (same element -> $elemMatch)
printjson(db.books.find({ ratings: { $elemMatch: { by: "M1", stars: { $lt: 3 } } } }, { _id: 1 }).toArray());
// result: [ { _id: 'B2' } ]

// members without a usable phone (null or missing)
printjson(db.members.find({ phone: null }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' }, { name: 'Neha' } ]

// out of stock
printjson(db.books.find({ copies: { $lte: 0 } }, { _id: 1 }).toArray());
// result: [ { _id: 'B3' } ]

// ---------- issue a book: atomic "take one copy if available" ----------
function nextLoanId() {
  return db.counters.findAndModify({ query: { _id: "loan" }, update: { $inc: { seq: 1 } }, new: true, upsert: true }).seq;
}
function issue(bookId, memberId) {
  const book = db.books.findOneAndUpdate(
    { _id: bookId, copies: { $gt: 0 } },          // only if a copy is left
    { $inc: { copies: -1 } },
    { returnDocument: "after" });
  if (book === null) return "not available: " + bookId;
  db.loans.insertOne({ _id: nextLoanId(), bookId, memberId, issued: ISODate("2026-03-15") });
  return "issued " + book.title + ", copies left " + book.copies;
}
print(issue("B4", "M2"));
// result: issued Clean Code, copies left 0
print(issue("B4", "M3"));
// result: not available: B4
print(issue("B1", "M3"));
// result: issued Wings of Fire, copies left 2

// ---------- UPDATE ----------
// return a book: mark the loan and put the copy back
db.loans.updateOne({ bookId: "B4", returned: { $exists: false } }, { $set: { returned: ISODate("2026-03-20") } });
db.books.updateOne({ _id: "B4" }, { $inc: { copies: 1 } });

// add a tag to every Narayan book
printjson(db.books.updateMany({ "author.last": "Narayan" }, { $addToSet: { tags: "classic" } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 2, modifiedCount: 2, upsertedCount: 0 }

// fix one rating inside the array (M1 changes 2 stars -> 3 stars on B2)
db.books.updateOne({ _id: "B2" }, { $set: { "ratings.$[r].stars": 3 } }, { arrayFilters: [ { "r.by": "M1" } ] });

// upsert a new member
db.members.updateOne({ _id: "M4" }, { $set: { name: "Karan", city: "Delhi" } }, { upsert: true });

// replace a member record completely (Ravi moved; old phone field disappears)
db.members.replaceOne({ _id: "M2" }, { name: "Ravi", city: "Mumbai", email: "ravi@example.com" });

// replace a book and see the old version (e.g. for an audit trail)
const oldB3 = db.books.findOneAndReplace({ _id: "B3" },
  { title: "Malgudi Days (2nd ed.)", author: { first: "R.K.", last: "Narayan" }, tags: ["fiction"], copies: 4, ratings: [] });
db.archive.insertOne(Object.assign({}, oldB3, { _id: "B3-v1" }));

// ---------- DELETE ----------
// remove members from Delhi (one) and then all members who never borrowed
db.members.deleteOne({ city: "Delhi" });
const borrowers = db.loans.distinct("memberId");
printjson(db.members.deleteMany({ _id: { $nin: borrowers } }));
// result: { acknowledged: true, deletedCount: 1 }       (Asha never borrowed)

// remove the oldest finished loan and keep its data
const closed = db.loans.findOneAndDelete({ returned: { $exists: true } }, { sort: { issued: 1 } });
print("closed loan for book " + closed.bookId);
// result: closed loan for book B4

// ---------- final state ----------
printjson(db.books.find({}, { _id: 1, copies: 1, tags: 1 }).sort({ _id: 1 }).toArray());
// result: [
//   { _id: 'B1', tags: [ 'biography', 'india' ], copies: 2 },
//   { _id: 'B2', tags: [ 'fiction', 'india', 'classic' ], copies: 2 },
//   { _id: 'B3', tags: [ 'fiction' ], copies: 4 },
//   { _id: 'B4', tags: [ 'programming' ], copies: 1 }
// ]
printjson(db.books.findOne({ _id: "B2" }).ratings);
// result: [ { by: 'M2', stars: 4 }, { by: 'M1', stars: 3 } ]
printjson(db.members.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 'M2', name: 'Ravi', city: 'Mumbai', email: 'ravi@example.com' }, { _id: 'M3', name: 'Neha', city: 'Pune' } ]
print(db.archive.findOne().title + " | loans left: " + db.loans.countDocuments());
// result: Malgudi Days | loans left: 1

// ---------- clean up: drop the collections, then the whole (test) database ----------
printjson(db.archive.drop());
// result: true
print(db.dropDatabase().ok);
// result: 1
```

Methods used: `createCollection`, `insertOne`, `insertMany`, `createIndex`, `find` (+ `sort`, projection, `$slice`, `$elemMatch`, null query, dot notation), `findOne`, `findAndModify`, `findOneAndUpdate`, `updateOne` (+ `upsert`, `arrayFilters`), `updateMany`, `replaceOne`, `findOneAndReplace`, `deleteOne`, `deleteMany`, `findOneAndDelete`, `countDocuments`, `distinct`, `drop`, `dropDatabase`.

---
← [SQL ↔ MongoDB CRUD mapping (my addition)](27-sql-mongodb-crud-mapping.md) | [Section overview](README.md) · [Quick view](notes.md)
