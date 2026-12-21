# Query and Projection Operators
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

- **Query operators** decide **which documents** come back (like SQL `WHERE`).
- **Projection operators** decide **which fields** come back (like the column list in SQL `SELECT`).
- Returning only needed fields makes queries **faster** and lighter.
- Both work on fields inside **embedded documents** too.

## Query operators: what they can do
- filter by **conditions**
- **compare** values (`$eq`, `$gt`, `$lt`, `$in` ...)
- match **patterns** (text search, regex)
- query **arrays**
- **geospatial** filtering (near a point, inside a shape)
- **combine** conditions on several fields

## Setting up
We create a collection `people` with `createCollection()` and add data:

```javascript
db.people.drop();
db.createCollection("people");
db.people.insertMany([
  { _id: 1, name: "Asha",  age: 25, likes: 50 },
  { _id: 2, name: "Ravi",  age: 21, likes: 10 },
  { _id: 3, name: "Neha",  age: 40, likes: 50 },
  { _id: 4, name: "Karan", age: 17, likes: 5 },
  { _id: 5, name: "Meera", age: 25, likes: 30, colors: ["Red", "Green", "Blue"] }
]);

// --- 1. Comparison operators ---
// $gte: 25 or older
printjson(db.people.find({ age: { $gte: 25 } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Neha' }, { name: 'Meera' } ]
// $gt: older than 21
printjson(db.people.find({ age: { $gt: 21 } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Neha' }, { name: 'Meera' } ]
// $eq: is there someone called Ravi?
printjson(db.people.find({ name: { $eq: "Ravi" } }, { _id: 0 }).toArray());
// result: [ { name: 'Ravi', age: 21, likes: 10 } ]

// --- 2. Logical operators ---
// $and: likes 50 AND age 25
printjson(db.people.find({ $and: [ { likes: 50 }, { age: 25 } ] }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' } ]
printjson(db.people.find({ $and: [ { likes: 5 }, { age: 25 } ] }).toArray());
// result: []        (nobody matches both -> empty)
// $or: age 21 OR 40
printjson(db.people.find({ $or: [ { age: 21 }, { age: 40 } ] }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' }, { name: 'Neha' } ]

// --- 3. Array operators ---
// $all on a plain number field: works like equality for a single value
printjson(db.people.find({ age: { $all: [25] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Meera' } ]
// $elemMatch + countDocuments: how many have "Red" in colors?
print(db.people.countDocuments({ colors: { $elemMatch: { $eq: "Red" } } }));
// result: 1          (a count, not documents)
```

Full operator lists (the extra operators in these tables are my addition, for completeness):

| Comparison | Meaning | | Logical | Meaning |
|---|---|---|---|---|
| `$eq` | equal | | `$and` | all conditions true |
| `$ne` | not equal | | `$or` | at least one true |
| `$gt` / `$gte` | greater / greater or equal | | `$nor` | none true |
| `$lt` / `$lte` | less / less or equal | | `$not` | invert one operator expression |
| `$in` / `$nin` | in / not in a list | | | |

| Array | Meaning |
|---|---|
| `$all` | array contains all given values |
| `$elemMatch` | one element meets all conditions |
| `$size` | array has exactly N elements |

## 4. Evaluation operators
| Operator | Syntax | Meaning |
|---|---|---|
| `$mod` | `{ f: { $mod: [divisor, remainder] } }` | value **modulo** divisor equals remainder |
| `$expr` | `{ $expr: <aggregation expression> }` | use **aggregation expressions** in a query (compare two fields, compute) |
| `$where` | `{ $where: <JavaScript> }` | run **JavaScript** for every document — slow, cannot use indexes; deprecated since MongoDB 8.0 together with other server-side JavaScript (version detail is my addition) |
| `$regex` | `{ f: { $regex: /pattern/ } }` | pattern match (my addition) |
| `$text` | `{ $text: { $search: "words" } }` | text search with a text index (my addition) |

```javascript
db.people.drop();
db.people.insertMany([
  { _id: 1, name: "Asha",  age: 25, likes: 50, shares: 70 },
  { _id: 2, name: "Ravi",  age: 21, likes: 10, shares: 5 },
  { _id: 3, name: "Neha",  age: 40, likes: 50, shares: 20 }
]);

// $mod: age divisible by 5
printjson(db.people.find({ age: { $mod: [5, 0] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Neha' } ]

// $expr: compare two fields of the same document (shares > likes)
printjson(db.people.find({ $expr: { $gt: ["$shares", "$likes"] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' } ]

// $regex: names starting with "R" or "N"
printjson(db.people.find({ name: { $regex: /^[RN]/ } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' }, { name: 'Neha' } ]
```

`$where` (old, avoid — prefer `$expr`):

```javascript
// no-run   (server-side JavaScript; deprecated since MongoDB 8.0)
db.people.find({ $where: "this.shares > this.likes" })
// same result as the $expr query above, but much slower
```

## 5. Element operators
| Operator | Syntax | Meaning |
|---|---|---|
| `$exists` | `{ f: { $exists: true/false } }` | field is present / absent |
| `$type` | `{ f: { $type: <BSON type number or alias> } }` | field has this **BSON type** |

Common type codes: `1` = `"double"`, `2` = `"string"`, `8` = `"bool"`, `10` = `"null"`, **`16` = `"int"`** (32-bit integer), `18` = `"long"`, `"number"` = any numeric type. (list is my addition)

```javascript
db.people.drop();
db.people.insertMany([
  { _id: 1, name: "Asha", age: 25 },          // mongosh stores whole numbers as int (32-bit)
  { _id: 2, name: "Ravi", age: 21.5 },        // double
  { _id: 3, name: "Neha", age: "forty" },     // string (bad data!)
  { _id: 4, name: "Karan" }                   // no age
]);

// $type 16 (= "int")
printjson(db.people.find({ age: { $type: 16 } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' } ]
// alias form, any number
printjson(db.people.find({ age: { $type: "number" } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Ravi' } ]
// find bad data: age stored as a string
printjson(db.people.find({ age: { $type: "string" } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Neha' } ]
// $exists
printjson(db.people.find({ age: { $exists: false } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Karan' } ]
```

**Gotcha (my addition):** **mongosh** saves a whole number like `25` as a 32-bit **int**, but the old `mongo` shell and plain JavaScript drivers often save it as a **double**. So `$type: 16` can give different answers depending on who inserted the data. `$type: "number"` is safer.

## 6. Bitwise operators
They look at the **bits** of a **number** (bit positions count from the **right**, starting at 0). Syntax: `{ field: { <operator>: <bitmask or [positions]> } }`.

| Operator | Matches when |
|---|---|
| `$bitsAllSet` | **all** given bits are `1` |
| `$bitsAnySet` | **at least one** given bit is `1` |
| `$bitsAllClear` | **all** given bits are `0` |
| `$bitsAnyClear` | **at least one** given bit is `0` |

```
 value 17 = 1 0 0 0 1      value 18 = 1 0 0 1 0
 bit no.    4 3 2 1 0                 4 3 2 1 0
 bits 0 and 4 both set -> yes        bit 0 is 0 -> no
```

```javascript
db.flags.drop();
db.flags.insertMany([
  { _id: 1, name: "Asha",  age: 17 },   // 10001
  { _id: 2, name: "Ravi",  age: 18 },   // 10010
  { _id: 3, name: "Neha",  age: 25 },   // 11001
  { _id: 4, name: "Karan", age: 4 }     // 00100
]);

// positions [0, 4] means bit 0 AND bit 4 (not "0 through 4")
printjson(db.flags.find({ age: { $bitsAllSet: [0, 4] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Neha' } ]
printjson(db.flags.find({ age: { $bitsAnySet: [1, 2] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' }, { name: 'Karan' } ]
printjson(db.flags.find({ age: { $bitsAllClear: [0, 1] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Karan' } ]
printjson(db.flags.find({ age: { $bitsAnyClear: [0, 4] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' }, { name: 'Karan' } ]
```

## 7. Geospatial operators
| Operator | Meaning |
|---|---|
| `$near` | documents **near a point**, nearest first; **needs a geospatial index** (`2dsphere` or `2d`) |
| `$center` | a **circle** (flat geometry) used inside `$geoWithin`: `{ $geoWithin: { $center: [ [x, y], radius ] } }` |
| `$maxDistance` | **upper** distance limit for `$near` / `$nearSphere` |
| `$minDistance` | **lower** distance limit for `$near` / `$nearSphere` |

```javascript
db.cafes.drop();
db.cafes.insertMany([
  { _id: 1, name: "Brew Point",   loc: { type: "Point", coordinates: [77.5946, 12.9716] } },
  { _id: 2, name: "Chai Corner",  loc: { type: "Point", coordinates: [77.6046, 12.9716] } },  // ~1.1 km east
  { _id: 3, name: "Filter House", loc: { type: "Point", coordinates: [77.6446, 12.9716] } }   // ~5.4 km east
]);
db.cafes.createIndex({ loc: "2dsphere" });     // $near needs this

// cafes between 500 m and 3 km from the point, nearest first (distances in metres)
printjson(db.cafes.find({ loc: { $near: {
  $geometry: { type: "Point", coordinates: [77.5946, 12.9716] },
  $minDistance: 500,
  $maxDistance: 3000
} } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Chai Corner' } ]

// $center: flat circle on legacy [x, y] pairs - no index needed for $geoWithin
db.spots.drop();
db.spots.insertMany([ { _id: 1, xy: [2, 2] }, { _id: 2, xy: [5, 5] }, { _id: 3, xy: [9, 1] } ]);
printjson(db.spots.find({ xy: { $geoWithin: { $center: [ [0, 0], 4 ] } } }).toArray());
// result: [ { _id: 1, xy: [ 2, 2 ] } ]
```

## 8. Comment operator
`$comment` attaches a **note** to a query. It does not change the result; it shows up in **logs and the profiler**, so you can find the query later.

```javascript
db.people.drop();
db.people.insertMany([ { _id: 1, name: "Asha", age: 25 }, { _id: 2, name: "Ravi", age: 21 } ]);

// cursor method
printjson(db.people.find({ age: { $gte: 23 } }, { _id: 0, name: 1 }).comment("adults 23+ for report").toArray());
// result: [ { name: 'Asha' } ]
// same thing as a query operator
printjson(db.people.find({ age: { $gte: 23 }, $comment: "adults 23+ for report" }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' } ]
```

## Projection operators
Projection controls **which fields come back**. This reduces **data transfer** and **response time**, and also works on **embedded** fields.

Syntax: `db.collection_name.find({}, { <field>: <value> })`

| # | Projection | Example | Meaning |
|---|---|---|---|
| 1 | include | `{ name: 1, age: 1 }` | only these fields (+ `_id` unless you hide it) |
| 2 | exclude | `{ marks: 0 }` | everything except these |
| 3 | `$elemMatch` | `{ grades: { $elemMatch: { score: { $gt: 80 } } } }` | only the **first** array element that matches |
| 4 | `$slice` | `{ comments: { $slice: 3 } }` | only the first N array elements |
| 5 | `$meta` | `{ score: { $meta: "textScore" } }` | metadata, such as the **text search score** |

You **cannot mix** include and exclude in one projection — the only exception is `_id: 0`. (my addition)

```javascript
db.people.drop();
db.people.insertMany([
  { _id: 1, name: "Asha", age: 25, bio: "loves mongodb and java",
    grades: [ { sub: "DBMS", score: 72 }, { sub: "OS", score: 88 }, { sub: "CN", score: 91 } ] },
  { _id: 2, name: "Ravi", age: 21, bio: "learning mongodb mongodb every day",
    grades: [ { sub: "DBMS", score: 95 }, { sub: "OS", score: 60 } ] }
]);

// include name and age, hide _id
printjson(db.people.find({}, { name: 1, age: 1, _id: 0 }).toArray());
// result: [ { name: 'Asha', age: 25 }, { name: 'Ravi', age: 21 } ]

// exclude two fields
printjson(db.people.find({ _id: 2 }, { grades: 0, bio: 0 }).toArray());
// result: [ { _id: 2, name: 'Ravi', age: 21 } ]

// $elemMatch projection: first grade above 80 only
printjson(db.people.find({}, { _id: 0, name: 1, grades: { $elemMatch: { score: { $gt: 80 } } } }).toArray());
// result: [ { name: 'Asha', grades: [ { sub: 'OS', score: 88 } ] }, { name: 'Ravi', grades: [ { sub: 'DBMS', score: 95 } ] } ]

// $slice projection: first 2 grades
printjson(db.people.find({ _id: 1 }, { _id: 0, grades: { $slice: 2 } }).toArray());
// result: [ { name: 'Asha', age: 25, bio: 'loves mongodb and java', grades: [ { sub: 'DBMS', score: 72 }, { sub: 'OS', score: 88 } ] } ]

// mixing include and exclude is an error (my addition)
try { db.people.find({}, { name: 1, age: 0 }).toArray(); } catch (e) { print(e.codeName); }
// result: Location31254

// $meta: text score (needs a text index)
db.people.createIndex({ bio: "text" });
const hits = db.people.find({ $text: { $search: "mongodb" } },
                            { _id: 0, name: 1, score: { $meta: "textScore" } })
                      .sort({ score: { $meta: "textScore" } }).toArray();
print(hits.map(h => h.name + ":" + (typeof h.score)).join(", "));
// result: Ravi:number, Asha:number     (Ravi says "mongodb" twice, so he scores higher)
```

One line to remember: **query operators pick documents, projection picks fields; projection is all-include or all-exclude (except `_id`).**

---
← [Query for Null or Missing Fields](20-query-for-null-or-missing-fields.md) | [Section overview](README.md) · [Quick view](notes.md) | [findAndModify() Method](22-findandmodify-method.md) →
