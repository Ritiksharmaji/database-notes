# Types of Indexes
> Part of **Indexing** (GeeksforGeeks MongoDB tutorial, section 8). Notes are in my own words.

Indexes speed up reads by keeping field values **organised**, so MongoDB avoids **full collection scans**. The price is extra **storage**.

- Fast lookup of documents → better query performance.
- A **tree-based** (B-tree) structure for efficient searching.
- A default index on **`_id`** in every collection.
- Stores **sorted values** with references to the documents.
- Trades **disk space** for **faster reads**.

You create every type with `createIndex()`:

```javascript
// no-run
db.collection.createIndex({ fieldName: 1 | -1 | "text" | "2dsphere" | "2d" | "hashed" }, options, commitQuorum)
```

You choose the type by the **kind of data** and the **queries** you run:

| Type | Key value | Use it for |
|---|---|---|
| **Single field** | `{ f: 1 }` | queries/sorts on one field |
| **Compound** | `{ a: 1, b: -1 }` | queries/sorts on several fields together |
| **Multikey** | `{ arrayField: 1 }` (automatic) | values **inside arrays** |
| **Geospatial** | `"2dsphere"`, `"2d"` | locations, "near me" queries |
| **Text** | `"text"` | word search in strings |
| **Hashed** | `"hashed"` | even data spread in **sharding**; equality only |
| **Wildcard** | `{ "$**": 1 }`, `{ "f.$**": 1 }` | unknown / changing field names |

## 1. Single field index
Indexes **one** field; MongoDB can read it in **either direction**.

```javascript
// no-run
db.collection.createIndex({ "<fieldName>": <1 or -1> })
```

Use case: find a student by `studentId`.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, studentId: 101, studentName: "Asha",  studentAge: 20 },
  { _id: 2, studentId: 102, studentName: "Ravi",  studentAge: 22 },
  { _id: 3, studentId: 103, studentName: "Neha",  studentAge: 20 },
  { _id: 4, studentId: 104, studentName: "Karan" }               // no age
]);

print(db.students.createIndex({ studentId: 1 }));
// result: studentId_1
printjson(db.students.find({ studentId: 103 }, { _id: 0, studentName: 1 }).toArray());
// result: [ { studentName: 'Neha' } ]
```

## 2. Compound index
Several fields in **one** index, for queries that use those fields **together**. A compound index may contain **one hashed field** (4.4+).

```javascript
// no-run
db.collection.createIndex({ <field1>: <type1>, <field2>: <type2>, ... })
```

Index on age, then name; then sort by age and name:

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, studentName: "Ravi",  studentAge: 22 },
  { _id: 2, studentName: "Neha",  studentAge: 20 },
  { _id: 3, studentName: "Asha",  studentAge: 20 },
  { _id: 4, studentName: "Karan" }                 // no age
]);

print(db.students.createIndex({ studentAge: 1, studentName: 1 }));
// result: studentAge_1_studentName_1
printjson(db.students.find({}, { _id: 0 }).sort({ studentAge: 1, studentName: 1 }).toArray());
// result:
// [ { studentName: 'Karan' },
//   { studentName: 'Asha', studentAge: 20 },
//   { studentName: 'Neha', studentAge: 20 },
//   { studentName: 'Ravi', studentAge: 22 } ]
```

What the output shows:
- Sorted by **age ascending**. Karan has **no age**; a missing field sorts like `null`, which comes **before** numbers, so he is first.
- Asha and Neha have the **same age** (20), so they are ordered by **name**.
- This sort pattern matches the index exactly, so the index provides the order.

## 3. Multikey index
When the indexed field holds an **array**, MongoDB **automatically** makes a **multikey** index: **each element** gets its own index entry.

```javascript
// no-run
db.collection.createIndex({ <arrayField>: <1 or -1> })
```

Use case: find students by a **skill** inside a `skillsets` array.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, studentName: "Asha", skillsets: ["Java", "Android"] },
  { _id: 2, studentName: "Ravi", skillsets: ["Python", "Java"] },
  { _id: 3, studentName: "Neha", skillsets: ["Go"] }
]);

print(db.students.createIndex({ skillsets: 1 }));
// result: skillsets_1

// exact whole-array match (same elements, same order)
printjson(db.students.find({ skillsets: ["Java", "Android"] }, { _id: 0, studentName: 1 }).toArray());
// result: [ { studentName: 'Asha' } ]

// any element equal to "Java"
printjson(db.students.find({ skillsets: "Java" }, { _id: 0, studentName: 1 }).sort({ _id: 1 }).toArray());
// result: [ { studentName: 'Asha' }, { studentName: 'Ravi' } ]
```

## 4. Geospatial indexes
For **location** data (coordinates).

| Index | Data | Geometry |
|---|---|---|
| `2d` | legacy **coordinate pairs** `[x, y]` | a **flat** plane |
| `2dsphere` | coordinate pairs **and GeoJSON** (`Point`, `LineString`, `Polygon`) | a **sphere** (the Earth) |

```javascript
// no-run
db.collection.createIndex({ <locationField>: "2dsphere" })
```

Example: offices around Pune. GeoJSON coordinates are **[longitude, latitude]** (longitude first!).

```javascript
db.offices.drop();
db.offices.insertMany([
  { _id: 1, name: "Shivajinagar Office", location: { type: "Point", coordinates: [73.8478, 18.5308] } },
  { _id: 2, name: "Hinjewadi Office",    location: { type: "Point", coordinates: [73.7389, 18.5912] } },
  { _id: 3, name: "Kharadi Office",      location: { type: "Point", coordinates: [73.9400, 18.5515] } },
  { _id: 4, name: "Mumbai Office",       location: { type: "Point", coordinates: [72.8777, 19.0760] } }
]);

print(db.offices.createIndex({ location: "2dsphere" }));
// result: location_2dsphere

// offices between 1 km and 15 km from Pune railway station, nearest first
printjson(db.offices.find({
  location: {
    $near: {
      $geometry: { type: "Point", coordinates: [73.8742, 18.5286] },
      $minDistance: 1000,      // metres
      $maxDistance: 15000
    }
  }
}, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Shivajinagar Office' }, { name: 'Kharadi Office' } ]
```

Hinjewadi is about 15.9 km away and Mumbai about 121 km, so both are outside the range (see the distances in the next block). `$near` returns results **sorted by distance**.

Other geospatial operators:

| Operator | Does |
|---|---|
| `$near` | documents near a point, nearest first |
| `$nearSphere` | like `$near`, distances on a sphere |
| `$geoWithin` | documents **inside** a shape (circle, polygon, box) |
| `$geoIntersects` | documents whose shape **intersects** a given shape |
| `$geoNear` | **aggregation stage**; must be the first stage; adds a distance field |

```javascript
db.offices.drop();
db.offices.insertMany([
  { _id: 1, name: "Shivajinagar Office", location: { type: "Point", coordinates: [73.8478, 18.5308] } },
  { _id: 2, name: "Hinjewadi Office",    location: { type: "Point", coordinates: [73.7389, 18.5912] } },
  { _id: 3, name: "Mumbai Office",       location: { type: "Point", coordinates: [72.8777, 19.0760] } }
]);
db.offices.createIndex({ location: "2dsphere" });

// (my addition) $geoNear stage: distance in km, rounded
printjson(db.offices.aggregate([
  { $geoNear: {
      near: { type: "Point", coordinates: [73.8742, 18.5286] },
      distanceField: "metres",
      spherical: true
  } },
  { $project: { _id: 0, name: 1, km: { $round: [ { $divide: ["$metres", 1000] }, 1 ] } } }
]).toArray());
// result:
// [ { name: 'Shivajinagar Office', km: 2.8 }, { name: 'Hinjewadi Office', km: 15.9 },
//   { name: 'Mumbai Office', km: 121.4 } ]
```

## 5. Text index
For **full-text search** on string fields (and arrays of strings).
- Only **one text index per collection**, but it may cover **several fields**.
- It can be part of a **compound** index.
- **Exact phrase**: put the phrase in **double quotes** inside `$search`.
- **Exclude a word**: put a **minus** sign in front.

```javascript
// no-run
db.collection.createIndex({ <field>: "text" })
```

```javascript
db.accessories.drop();
db.accessories.insertMany([
  { _id: 1, name: "Wireless Keyboard", description: "Input device with silent keys" },
  { _id: 2, name: "Gaming Mouse",      description: "Fast input with RGB light" },
  { _id: 3, name: "USB Hub",           description: "Four port hub for laptops" }
]);

print(db.accessories.createIndex({ name: "text", description: "text" }));
// result: name_text_description_text

// one word
printjson(db.accessories.find({ $text: { $search: "input" } }, { _id: 1 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 2 } ]

// exact phrase (escaped quotes inside the string)
printjson(db.accessories.find({ $text: { $search: "\"silent keys\"" } }, { _id: 1 }).toArray());
// result: [ { _id: 1 } ]

// "input" but NOT "mouse"
printjson(db.accessories.find({ $text: { $search: "input -mouse" } }, { _id: 1 }).toArray());
// result: [ { _id: 1 } ]
```

(See the Text Indexes topic for weights, scores and limits.)

## 6. Hashed index
Stores a **hash** of the field value instead of the value. Mostly used as a **hashed shard key**, so documents spread **evenly** across shards.
- Supports **equality** queries only, not ranges or sorting (my addition).
- **Compound hashed** indexes (one hashed field + normal fields) exist since **4.4**.

```javascript
// no-run
db.<collection>.createIndex({ _id: "hashed" })
```

```javascript
db.users.drop();
db.users.insertMany([ { _id: 1, email: "asha@example.com" }, { _id: 2, email: "ravi@example.com" } ]);

print(db.users.createIndex({ email: "hashed" }));
// result: email_hashed
print(db.users.createIndex({ email: "hashed", _id: 1 }, { name: "compound_hashed" }));  // 4.4+
// result: compound_hashed
printjson(db.users.find({ email: "ravi@example.com" }).toArray());   // equality: can use the hash
// result: [ { _id: 2, email: 'ravi@example.com' } ]
```

## 7. Wildcard index
Indexes fields whose names you **don't know in advance** (dynamic attributes).
- `_id` is **left out** by default unless you include it.
- You may create **several** wildcard indexes on one collection.

| Form | Indexes |
|---|---|
| `{ "field.$**": 1 }` | every path **under one field** |
| `{ "$**": 1 }` | **all** fields of the document |
| `{ "$**": 1 }` + `wildcardProjection` | only the fields you include (or all except those you exclude) |

```javascript
db.book.drop();
db.book.insertMany([
  { _id: 1, title: "SQL Basics",     authorTags: { inclusions: "RDBMS", level: "beginner" } },
  { _id: 2, title: "Mongo in Depth", authorTags: { usedin: "Multipurpose", level: "advanced" } },
  { _id: 3, title: "Data Patterns",  authorTags: { inclusions: "NoSQL" } }
]);

print(db.book.createIndex({ "authorTags.$**": 1 }));
// result: authorTags.$**_1
printjson(db.book.find({ "authorTags.inclusions": "RDBMS" }, { _id: 0, title: 1 }).toArray());
// result: [ { title: 'SQL Basics' } ]
printjson(db.book.find({ "authorTags.usedin": "Multipurpose" }, { _id: 0, title: 1 }).toArray());
// result: [ { title: 'Mongo in Depth' } ]
```

## Best practices
- **Don't create too many** indexes: each one speeds up some reads but slows down **every write**.
- **Check** with `explain()` that your queries really use the index you expect.
- **Index fields you sort on** often, to avoid in-memory sorts.
- Use **compound** indexes only for **common** multi-field queries (they take space).
- In **write-heavy** apps, keep the number of indexes small to keep writes fast.

## SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| B-tree index | single field / compound index |
| GIN index on an array column | multikey index |
| GiST / PostGIS spatial index | `2dsphere` index |
| GIN index on `to_tsvector(...)` | `text` index |
| `USING HASH` | `"hashed"` index |
| GIN on a `jsonb` column | wildcard index |

## One line to remember
Choose the index type by the data: plain values → single/compound, arrays → multikey (automatic), places → 2dsphere, words → text, sharding → hashed, unknown fields → wildcard.

---
← [dropIndex() Method](05-dropindex-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [Single Field Indexes](07-single-field-indexes.md) →
