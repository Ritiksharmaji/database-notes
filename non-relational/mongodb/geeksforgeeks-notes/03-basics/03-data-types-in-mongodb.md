# Data Types in MongoDB
> Part of **MongoDB Basics** (GeeksforGeeks MongoDB tutorial, section 3). Notes are in my own words.

A **data type** says what kind of value a field holds: text, number, date, and so on. Choosing the right type:
- saves **storage** space,
- makes queries **correct** (the number `5` and the string `"5"` are different!),
- makes queries **faster**, because **indexes** compare values by type,
- keeps your data **consistent**.

Check a value's type with the `$type` query operator or aggregation expression (my addition).

## 1. Integer
Whole numbers. Two sizes: **32-bit `int`** and **64-bit `long`**. Use for ages, counts, quantities.

## 2. Double
**64-bit floating-point** numbers (with decimals): prices, percentages, marks.

## 3. Boolean
Only **`true`** or **`false`**: passed/failed, active/inactive.

## 4. Null
**`null`** means "no value": for example a student with no phone number.

## 5. Array
**Many values in one field**, written in **square brackets** `[ ]`. Elements may even have **different types**.

## 6. Object (embedded document)
A **document inside a document**, for nested (hierarchical) data, for example an `address` with `city` and `pin`.

```javascript
db.students.drop();

db.students.insertOne({
  _id: 1,
  name: "Asha",
  age: NumberInt(20),                       // 1. int (32-bit)
  rollNo: NumberLong("2026000123"),         // 1. long (64-bit)
  marks: 87.5,                              // 2. double
  passed: true,                             // 3. boolean
  phone: null,                              // 4. null
  skills: ["Java", "SQL", "MongoDB"],       // 5. array
  address: { city: "Pune", pin: "411001" }  // 6. embedded document
});

printjson(db.students.aggregate([{ $project: { _id: 0,
  age: { $type: "$age" }, rollNo: { $type: "$rollNo" }, marks: { $type: "$marks" },
  passed: { $type: "$passed" }, phone: { $type: "$phone" },
  skills: { $type: "$skills" }, address: { $type: "$address" } } }]).toArray());
// result: [ { age: 'int', rollNo: 'long', marks: 'double', passed: 'bool', phone: 'null', skills: 'array', address: 'object' } ]

// query inside an array and inside an embedded document
print(db.students.countDocuments({ skills: "SQL", "address.city": "Pune" }));
// result: 1
```

Shell tip (my addition): in mongosh, a whole number you type (like `20`) is stored as **int**, and a number with a fraction (`87.5`) as **double**. `NumberInt()`/`Int32()`, `NumberLong()`/`Long()`, `Double()` and `NumberDecimal()`/`Decimal128()` force a type.

## 7. ObjectId
If you insert without `_id`, MongoDB creates an **ObjectId**: a **12-byte** value, shown as **24 hex characters**.
- **4 bytes:** timestamp (seconds since 1970).
- **5 bytes:** random value (unique per machine and process). Older versions used 3 bytes machine id + 2 bytes process id here.
- **3 bytes:** counter that starts at a random value.

You may use your own `_id` instead, as long as it is unique. (Full topic below.)

## 8. Undefined
`undefined` is an **old, deprecated** BSON type. Use **`null`** instead.
Fact check (my addition): mongosh does **not** store `undefined` — the driver converts it to **`null`**:

```javascript
db.projects.drop();

db.projects.insertOne({ _id: 1, title: "Library app", duration: undefined });
printjson(db.projects.findOne());
// result: { _id: 1, title: 'Library app', duration: null }
print(db.projects.countDocuments({ duration: { $type: "null" } }));
// result: 1
```

## 9. Binary data
Bytes that are not text: small images, files, encrypted values, hashes. In mongosh: `BinData(subtype, base64)`.

## 10. Date
A date is stored as a **64-bit integer**: milliseconds since **1 January 1970 UTC** (the Unix epoch). **Negative** values are dates **before 1970**. Dates are always stored in **UTC**.

Three ways to make dates in the shell:
| Call | Returns |
|---|---|
| `Date()` | the current date as a **string** (do not store this!) |
| `new Date()` | a **Date object**, shown as `ISODate(...)` |
| `ISODate()` / `new ISODate()` | also a **Date object** |

```javascript
db.events.drop();

print(typeof Date(), typeof new Date(), typeof ISODate());
// result: string object object

db.events.insertMany([
  { _id: 1, name: "Admission opens", at: ISODate("2026-03-15T10:00:00Z") },
  { _id: 2, name: "Old record",      at: new Date("1965-08-01T00:00:00Z") }
]);

printjson(db.events.findOne({ _id: 1 }).at);
// result: ISODate('2026-03-15T10:00:00.000Z')
print(db.events.findOne({ _id: 2 }).at.getTime() < 0);
// result: true       <- before 1970 = negative milliseconds

// dates compare correctly in queries
printjson(db.events.find({ at: { $gte: ISODate("2026-01-01") } }, { name: 1 }).toArray());
// result: [ { _id: 1, name: 'Admission opens' } ]
```

## 11. MinKey and MaxKey
**MinKey** compares **lower** than every other BSON value; **MaxKey** compares **higher** than all. MongoDB uses them internally (for example for shard chunk ranges), and you can use them in sorts and range bounds.

## 12. Regular expression
A stored **regex pattern**, for pattern matching on strings. The same syntax is used to **query** with a regex.

## 13. JavaScript (code)
Stores **JavaScript code** in a document, in mongosh `Code("...")`. Rarely needed today.

## 14. JavaScript with scope
Code **plus** a scope (variables it can use). **Deprecated since MongoDB 4.4**; use aggregation expressions or do the logic in your application instead.

## 15. Timestamp
A **special 64-bit internal type**: 32 bits of seconds + 32 bits of an increment counter. MongoDB uses it in the **oplog** (replication log). Within one `mongod`, each generated timestamp is unique. For your own "created/updated at" fields use **Date**, not Timestamp (my addition).

## 16. Decimal (Decimal128)
A **128-bit decimal** type (added in MongoDB 3.4). It stores decimal fractions **exactly**, so it is right for **money**.

```javascript
db.misc.drop();

db.misc.insertOne({
  _id: 1,
  photo:   BinData(0, "SGVsbG8="),                     // 9. binary (bytes of "Hello")
  low:     MinKey(),                                   // 11.
  high:    MaxKey(),                                   // 11.
  pattern: /^as/i,                                     // 12. regex
  code:    Code("function () { return 'hi'; }"),       // 13. JavaScript
  changed: Timestamp({ t: 1773568800, i: 1 }),         // 15. timestamp
  fee:     NumberDecimal("19.99")                      // 16. decimal
});

printjson(db.misc.aggregate([{ $project: { _id: 0,
  photo: { $type: "$photo" }, low: { $type: "$low" }, high: { $type: "$high" },
  pattern: { $type: "$pattern" }, code: { $type: "$code" },
  changed: { $type: "$changed" }, fee: { $type: "$fee" } } }]).toArray());
// result: [ { photo: 'binData', low: 'minKey', high: 'maxKey', pattern: 'regex', code: 'javascript', changed: 'timestamp', fee: 'decimal' } ]

// why Decimal128 matters for money
print(0.1 + 0.2);
// result: 0.30000000000000004
printjson(db.misc.aggregate([{ $project: { _id: 0, total: { $add: [NumberDecimal("0.1"), NumberDecimal("0.2")] } } }]).toArray());
// result: [ { total: Decimal128('0.3') } ]

// using a regex to query
db.names.drop();
db.names.insertMany([{ _id: 1, n: "Asha" }, { _id: 2, n: "Ravi" }, { _id: 3, n: "ashwin" }]);
printjson(db.names.find({ n: /^as/i }).toArray());
// result: [ { _id: 1, n: 'Asha' }, { _id: 3, n: 'ashwin' } ]

// MinKey / MaxKey sort below / above everything
db.names.insertMany([{ _id: 4, n: MaxKey() }, { _id: 5, n: MinKey() }]);
printjson(db.names.find().sort({ n: 1 }).map(d => d._id));
// result: [ 5, 1, 2, 3, 4 ]     <- MinKey, 'Asha', 'Ravi', 'ashwin', MaxKey
// ('ashwin' comes after 'Ravi' because strings compare by byte value: lowercase letters are bigger)
```

## Summary table (my addition)
| # | Type | `$type` alias | Shell example |
|---|---|---|---|
| 1 | 32-bit / 64-bit integer | `int` / `long` | `NumberInt(5)`, `NumberLong("5")` |
| 2 | Double | `double` | `87.5` |
| 3 | Boolean | `bool` | `true` |
| 4 | Null | `null` | `null` |
| 5 | Array | `array` | `["a", 1]` |
| 6 | Object | `object` | `{ city: "Pune" }` |
| 7 | ObjectId | `objectId` | `ObjectId()` |
| 8 | Undefined | `undefined` (deprecated) | becomes `null` in mongosh |
| 9 | Binary | `binData` | `BinData(0, "SGVsbG8=")` |
| 10 | Date | `date` | `ISODate("2026-03-15")` |
| 11 | MinKey / MaxKey | `minKey` / `maxKey` | `MinKey()`, `MaxKey()` |
| 12 | Regex | `regex` | `/^as/i` |
| 13 | JavaScript | `javascript` | `Code("...")` |
| 14 | JS with scope | `javascriptWithScope` (deprecated) | — |
| 15 | Timestamp | `timestamp` | `Timestamp({ t: ..., i: 1 })` |
| 16 | Decimal128 | `decimal` | `NumberDecimal("19.99")` |
| — | String (my addition — the source skips it!) | `string` | `"Asha"` (UTF-8) |

One line to remember: **pick the real type — int/long/double/Decimal128 for numbers, Date for time, ObjectId for ids — because `5` and `"5"` never match each other.**

---
← [MongoDB Cursor](02-mongodb-cursor.md) | [Section overview](README.md) · [Quick view](notes.md) | [ObjectId in MongoDB](04-objectid-in-mongodb.md) →
