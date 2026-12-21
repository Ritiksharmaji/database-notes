# Query an Array
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

Documents can hold strings, numbers, objects and **arrays**. An array keeps **ordered, related values** in one document (tags, marks, comments). Good array queries pull out exactly the data you need.

Before this topic you should know: **JSON/BSON**, **basic CRUD**, and how to use **mongosh** or **Compass**.

Sample collection: `posts`, each with a `comments` array of small documents.

```
 posts
 { _id: 1, title: "...", comments: [ {user, likes}, {user, likes}, ... ] }
                                     ^ element 0     ^ element 1
```

## The methods
| # | Method | What it does |
|---|---|---|
| 1 | **dot notation** `"comments.user"` | match a field inside **any** element |
| 2 | **`$elemMatch`** (query) | **one** element must satisfy **all** given conditions |
| 3 | **`$slice`** (projection) | return only some elements of the array |
| 4 | **`$all`** | the array must contain **all** the given values / conditions |
| 5 | **`$in`** | the value must be **one of** a list |
| 6 | **`$unwind`** (aggregation) | turn each array element into its own document |

```javascript
db.posts.drop();
db.posts.insertMany([
  { _id: 1, title: "Intro to MongoDB",
    comments: [ { user: "Asha", likes: 5 }, { user: "Ravi", likes: 1 }, { user: "Neha", likes: 3 } ] },
  { _id: 2, title: "Indexes 101",
    comments: [ { user: "Karan", likes: 7 }, { user: "Asha", likes: 0 } ] },
  { _id: 3, title: "Aggregation tips",
    comments: [ { user: "Meera", likes: 2 }, { user: "Vikram", likes: 9 } ] }
]);

// 1. Dot notation: at least one comment by Asha
printjson(db.posts.find({ "comments.user": "Asha" }, { _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 2 } ]

// 2. $elemMatch: one comment by Karan
printjson(db.posts.find({ comments: { $elemMatch: { user: "Karan" } } }, { _id: 1 }).toArray());
// result: [ { _id: 2 } ]

// 3. $slice: title + only the FIRST comment
printjson(db.posts.find({ _id: 1 }, { title: 1, comments: { $slice: 1 } }).toArray());
// result: [ { _id: 1, title: 'Intro to MongoDB', comments: [ { user: 'Asha', likes: 5 } ] } ]
//         ($slice: 2 would return the first two comments)

// 4. $all with $elemMatch: BOTH Meera and Vikram must have commented
printjson(db.posts.find({ comments: { $all: [
  { $elemMatch: { user: "Meera" } },
  { $elemMatch: { user: "Vikram" } }
] } }, { _id: 1 }).toArray());
// result: [ { _id: 3 } ]

// 5. $in inside $elemMatch: a comment by Ravi OR Vikram
printjson(db.posts.find({ comments: { $elemMatch: { user: { $in: ["Ravi", "Vikram"] } } } }, { _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 3 } ]

// 6. $unwind: one output document per comment (parent fields repeated)
printjson(db.posts.aggregate([
  { $match: { _id: 2 } },
  { $unwind: "$comments" }
]).toArray());
// result: [
//   { _id: 2, title: 'Indexes 101', comments: { user: 'Karan', likes: 7 } },
//   { _id: 2, title: 'Indexes 101', comments: { user: 'Asha', likes: 0 } }
// ]
```

About each method:
- **Dot notation** reaches fields in embedded documents **and** in array elements, and filters **without reshaping** the documents.
- **`$elemMatch`** applies **several conditions to the same element**. Without it, the conditions may be satisfied by **different** elements (see below).
- **`$slice`** returns only part of an array — handy to **preview** a long list. (`$slice: -2` = last two; `$slice: [1, 2]` = skip 1, take 2 — my addition)
- **`$all`** makes sure **every** listed value/condition is present. It can be combined with `$elemMatch`.
- **`$in`** checks many possible values in **one** condition. It works on array **and** normal fields, and is a short form of several `$or` conditions on one field.
- **`$unwind`** is an **aggregation** stage. It creates **one document per element**, repeating the parent fields. Then you can filter, group or count per element.

## Why `$elemMatch` matters (my addition)
"A comment by Asha **with more than 3 likes**":

```javascript
db.posts.drop();
db.posts.insertMany([
  { _id: 1, comments: [ { user: "Asha", likes: 5 }, { user: "Ravi", likes: 1 } ] },
  { _id: 2, comments: [ { user: "Karan", likes: 7 }, { user: "Asha", likes: 0 } ] }
]);

// WITHOUT $elemMatch: conditions can be met by DIFFERENT elements
// post 2 matches because Asha commented (likes 0) and Karan has 7 likes
printjson(db.posts.find({ "comments.user": "Asha", "comments.likes": { $gt: 3 } }, { _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 2 } ]

// WITH $elemMatch: the SAME element must meet both
printjson(db.posts.find({ comments: { $elemMatch: { user: "Asha", likes: { $gt: 3 } } } }, { _id: 1 }).toArray());
// result: [ { _id: 1 } ]
```

## Arrays of plain values (my addition)
```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  subjects: ["DBMS", "OS", "CN"], marks: [78, 91, 66] },
  { _id: 2, name: "Ravi",  subjects: ["OS", "DSA"],        marks: [55, 82] },
  { _id: 3, name: "Neha",  subjects: ["DBMS", "DSA"],      marks: [95, 88] }
]);
// contains a value
printjson(db.students.find({ subjects: "DBMS" }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Neha' } ]
// exact array (same elements, same order)
printjson(db.students.find({ subjects: ["OS", "DSA"] }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' } ]
// by position (index 0)
printjson(db.students.find({ "marks.0": { $gt: 70 } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Neha' } ]
// by size
printjson(db.students.find({ subjects: { $size: 3 } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' } ]
```

**In Compass:** type the same filter (for example `{ "comments.user": "Asha" }`) in the **Filter** box, a projection like `{ title: 1, comments: { $slice: 2 } }` in **Project**, and for `$unwind` open the **Aggregations** tab, add a `$unwind` stage with `"$comments"`, and expand the preview to see all output documents.

One line to remember: **dot notation = "any element has it"; `$elemMatch` = "one element has all of it".**

---
← [Query Embedded Documents](18-query-embedded-documents.md) | [Section overview](README.md) · [Quick view](notes.md) | [Query for Null or Missing Fields](20-query-for-null-or-missing-fields.md) →
