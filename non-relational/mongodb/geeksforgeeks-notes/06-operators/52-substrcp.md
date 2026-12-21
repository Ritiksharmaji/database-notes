# $substrCP
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$substrCP`** takes a **part of a string** (a substring), counting by **Unicode code points** (characters), not by **bytes**.

Key points:
- Start and length are counted in **code points**.
- It handles **non-ASCII** text correctly — Hindi, Chinese, Arabic, emoji — where one character can be **several bytes**.
- Used in `$project` and `$addFields`.
- It avoids the problem of **cutting a character in half**, which can happen with byte-based substring functions.

## Syntax
```javascript
// no-run
{ $substrCP: [ <string expression>, <code point index>, <code point count> ] }
```

| Part | Meaning |
|---|---|
| `<string expression>` | the input string (letters, digits, symbols, any language) |
| `<code point index>` | where to start; a **non-negative** whole number (0 = first character) |
| `<code point count>` | how many characters to take; a **non-negative** whole number |

## Why it matters
- Works with **non-ASCII** text (Chinese, Arabic, emoji, Indian scripts).
- Counts **characters, not bytes** — more accurate.
- Supports **multi-byte** character sets.
- Needed in **multilingual** apps.
- Useful for **extracting parts** of text for analysis, filtering and transformation.

## Examples: parts of a date string, short preview, multi-byte text
```javascript
db.articles.drop();
db.articles.insertMany([
  { _id: 1, title: "Learning MongoDB operators step by step", publishedOn: "032026" },
  { _id: 2, title: "डेटाबेस नोट्स हिंदी में",                       publishedOn: "112025" },
  { _id: 3, title: "数据库入门指南",                               publishedOn: "012026" }
]);

// 1) split "MMYYYY" into month and year
printjson(db.articles.aggregate([
  { $project: { _id: 1, month: { $substrCP: ["$publishedOn", 0, 2] }, year: { $substrCP: ["$publishedOn", 2, 4] } } }
]).toArray());
// result: [ { _id: 1, month: '03', year: '2026' }, { _id: 2, month: '11', year: '2025' },
//           { _id: 3, month: '01', year: '2026' } ]

// 2) short preview: the first 10 characters (single-byte English text)
printjson(db.articles.aggregate([
  { $match: { _id: 1 } },
  { $project: { _id: 0, shortTitle: { $substrCP: ["$title", 0, 10] } } }
]).toArray());
// result: [ { shortTitle: 'Learning M' } ]

// 3) multi-byte text: still counted by characters, nothing is broken
printjson(db.articles.aggregate([
  { $match: { _id: { $in: [2, 3] } } },
  { $project: { _id: 0, shortTitle: { $substrCP: ["$title", 0, 4] } } }
]).toArray());
// result: [ { shortTitle: 'डेटा' }, { shortTitle: '数据库入' } ]
```

(Note on the Hindi line: in Unicode, the vowel signs are separate code points, so "डेटा" is 4 code points: ड, े, ट, ा.)

## $substrCP vs $substrBytes (my addition)
| | `$substrCP` | `$substrBytes` |
|---|---|---|
| counts | characters (code points) | bytes (UTF-8) |
| safe for non-English text | yes | only if you never cut inside a character |
| cutting inside a character | not possible | **error** |

```javascript
db.t.drop();
db.t.insertOne({ _id: 1, w: "héllo" });      // é is 2 bytes in UTF-8
printjson(db.t.aggregate([{ $project: { _id: 0,
  cp: { $substrCP: ["$w", 0, 2] }, bytes: { $substrBytes: ["$w", 0, 3] }, len: { $strLenCP: "$w" }, bytesLen: { $strLenBytes: "$w" } } }]).toArray());
// result: [ { cp: 'hé', bytes: 'hé', len: 5, bytesLen: 6 } ]
// $substrBytes: ["$w", 0, 2] would fail: "ending index is in the middle of a UTF-8 character"
```

Deliberate error (my addition):
```javascript
// no-run
db.articles.aggregate([{ $project: { x: { $substrCP: ["$title", -1, 2] } } }])
// MongoServerError: ... :: caused by :: $substrCP: the starting index must be nonnegative integer.
```

## Important points
- `$substrCP` takes a substring by **code point index and count**.
- It is **safe** for non-ASCII and multi-byte characters.
- It gives **Unicode-aware** string handling in aggregation.

One line to remember: **string expressions build new strings in a pipeline — `$concat` returns null if any part is null, `$toUpper`/`$toLower` return "" for null, and `$substrCP` counts characters, not bytes.**

---

# Part 9 — Mini project: a class gradebook (my own)

A small gradebook for one class. It uses operators from every part of this section. Each step is explained in comments; the whole block runs as one script.

```
students collection (one document per student)
{
  _id, name, section,
  scores: [ { subject, marks } ... ],     <- array of embedded documents
  attendance: [ "P", "A", ... ],          <- array of values
  badges: [ ... ], fees: { due, paid }
}
```

```javascript
db.gradebook.drop();
db.gradebook.insertMany([
  { _id: 1, name: "asha rao",   section: "A", scores: [{ subject: "maths", marks: 92 }, { subject: "science", marks: 38 }],
    attendance: ["P", "P", "A", "P"], badges: ["topper"], fees: { due: 12000, paid: 12000 } },
  { _id: 2, name: "ravi menon", section: "B", scores: [{ subject: "maths", marks: 35 }, { subject: "science", marks: 61 }],
    attendance: ["P", "A", "A", "P"], badges: [], fees: { due: 12000, paid: 9000 } },
  { _id: 3, name: "neha shah",  section: "A", scores: [{ subject: "maths", marks: 74 }, { subject: "science", marks: 88 }],
    attendance: ["P", "P", "P", "P"], badges: [], fees: { due: 12000, paid: 12500 } },
  { _id: 4, name: "karan gill", section: "B", scores: [{ subject: "maths", marks: 58 }, { subject: "science", marks: 39 }],
    attendance: ["A", "P", "P", "P"], fees: { due: 12000, paid: 0 } }               // no badges field
]);

// ---- 1. QUERY operators: who needs attention? ----
// failed (< 40) in some subject - $elemMatch keeps subject+marks on the same element
printjson(db.gradebook.find({ scores: { $elemMatch: { marks: { $lt: 40 } } } }).toArray().map(s => s.name));
// result: [ 'asha rao', 'ravi menon', 'karan gill' ]
// section A or fees fully paid, but NOT in section B with zero payment
printjson(db.gradebook.find({
  $or: [{ section: "A" }, { "fees.paid": { $gte: 12000 } }],
  $nor: [{ section: "B", "fees.paid": 0 }]
}).toArray().map(s => s.name));
// result: [ 'asha rao', 'neha shah' ]
// students with no badges field at all, or an empty badges list
printjson(db.gradebook.find({ $or: [{ badges: { $exists: false } }, { badges: { $size: 0 } }] }).toArray().map(s => s.name));
// result: [ 'ravi menon', 'neha shah', 'karan gill' ]

// ---- 2. ARRAY UPDATE with arrayFilters: +5 grace marks for every score from 35 to 39 ----
db.gradebook.updateMany({},
  { $inc: { "scores.$[g].marks": 5 } },
  { arrayFilters: [{ "g.marks": { $gte: 35, $lte: 39 } }] }
);
printjson(db.gradebook.find({}, { _id: 0, name: 1, "scores.marks": 1 }).sort({ _id: 1 }).toArray());
// result: [ { name: 'asha rao', scores: [ { marks: 92 }, { marks: 43 } ] },
//           { name: 'ravi menon', scores: [ { marks: 40 }, { marks: 61 } ] },
//           { name: 'neha shah', scores: [ { marks: 74 }, { marks: 88 } ] },
//           { name: 'karan gill', scores: [ { marks: 58 }, { marks: 44 } ] } ]

// ---- 3. FIELD and ARRAY UPDATE operators ----
// a new test: $push one score with $each + $sort (highest first)
db.gradebook.updateOne({ _id: 3 }, { $push: { scores: { $each: [{ subject: "english", marks: 81 }], $sort: { marks: -1 } } } });
// badges: $addToSet does not duplicate, and creates the array for Karan
db.gradebook.updateMany({ "fees.paid": { $gte: 12000 } }, { $addToSet: { badges: "fees-clear" } });
db.gradebook.updateOne({ _id: 4 }, { $addToSet: { badges: "improver" } });
// Ravi pays 3000 more ($inc), keep his best maths mark so far ($max), and stamp the payment time ($currentDate)
db.gradebook.updateOne({ _id: 2 }, { $inc: { "fees.paid": 3000 }, $max: { bestMaths: 40 }, $currentDate: { lastPayment: true } });
// drop the oldest attendance entry for everyone ($pop) and rename a field ($rename)
db.gradebook.updateMany({}, { $pop: { attendance: -1 }, $rename: { section: "classSection" } });
// remove the "topper" badge from anyone who has it, then give it to the new topper
db.gradebook.updateMany({}, { $pull: { badges: "topper" } });
db.gradebook.updateOne({ _id: 3 }, { $push: { badges: { $each: ["topper"], $position: 0 } } });
printjson(db.gradebook.find({}, { _id: 0, name: 1, classSection: 1, badges: 1, attendance: 1, "fees.paid": 1 }).sort({ _id: 1 }).toArray());
// result: [ { name: 'asha rao',   attendance: [ 'P', 'A', 'P' ], badges: [ 'fees-clear' ], fees: { paid: 12000 }, classSection: 'A' },
//           { name: 'ravi menon', attendance: [ 'A', 'A', 'P' ], badges: [], fees: { paid: 12000 }, classSection: 'B' },
//           { name: 'neha shah',  attendance: [ 'P', 'P', 'P' ], badges: [ 'topper', 'fees-clear' ], fees: { paid: 12500 }, classSection: 'A' },
//           { name: 'karan gill', attendance: [ 'P', 'P', 'P' ], fees: { paid: 0 }, badges: [ 'improver' ], classSection: 'B' } ]
// classSection is last because $rename moves the field to the end; Karan's badges came after fees because $addToSet created it.

// a new admission arrives through an upsert: $setOnInsert gives defaults only on insert
db.gradebook.updateOne({ _id: 5 }, { $set: { name: "meera iyer" },
  $setOnInsert: { classSection: "A", scores: [], attendance: [], badges: [], fees: { due: 12000, paid: 0 } } }, { upsert: true });
print(db.gradebook.countDocuments());   // result: 5

// ---- 4. REPORT CARD with expression operators (nothing stored changes) ----
printjson(db.gradebook.aggregate([
  { $match: { $expr: { $gt: [{ $size: "$scores" }, 0] } } },               // skip students with no scores
  { $project: {
      _id: 0,
      student: { $concat: [{ $toUpper: { $substrCP: ["$name", 0, 1] } },   // capitalise first letter
                           { $substrCP: ["$name", 1, 50] }] },
      code: { $concat: [{ $toUpper: "$classSection" }, "-", { $toString: "$_id" }] },
      subjects: { $size: "$scores" },
      total: { $sum: "$scores.marks" },
      average: { $floor: { $divide: [{ $sum: "$scores.marks" }, { $size: "$scores" }] } },
      best: { $arrayElemAt: [{ $sortArray: { input: "$scores.marks", sortBy: -1 } }, 0] },
      attendancePct: { $multiply: [{ $divide: [
          { $size: { $filter: { input: "$attendance", cond: { $eq: ["$$this", "P"] } } } },
          { $size: "$attendance" }] }, 100] },
      feeBalance: { $abs: { $subtract: ["$fees.due", "$fees.paid"] } },
      feeStatus: { $switch: { branches: [
          { case: { $gt: ["$fees.paid", "$fees.due"] }, then: "advance" },
          { case: { $eq: [{ $cmp: ["$fees.paid", "$fees.due"] }, 0] }, then: "clear" } ], default: "due" } },
      isSectionA: { $eq: [{ $strcasecmp: ["$classSection", "a"] }, 0] },
      latestFirst: { $reverseArray: "$attendance" },
      hasBadgeList: { $isArray: "$badges" }
  } },
  { $sort: { average: -1 } }
]).toArray());
// result:
// [ { student: 'Neha shah',  code: 'A-3', subjects: 3, total: 243, average: 81, best: 88, attendancePct: 100,
//     feeBalance: 500, feeStatus: 'advance', isSectionA: true, latestFirst: [ 'P', 'P', 'P' ], hasBadgeList: true },
//   { student: 'Asha rao',   code: 'A-1', subjects: 2, total: 135, average: 67, best: 92, attendancePct: 66.66666666666666,
//     feeBalance: 0, feeStatus: 'clear', isSectionA: true, latestFirst: [ 'P', 'A', 'P' ], hasBadgeList: true },
//   { student: 'Karan gill', code: 'B-4', subjects: 2, total: 102, average: 51, best: 58, attendancePct: 100,
//     feeBalance: 12000, feeStatus: 'due', isSectionA: false, latestFirst: [ 'P', 'P', 'P' ], hasBadgeList: true },
//   { student: 'Ravi menon', code: 'B-2', subjects: 2, total: 101, average: 50, best: 61, attendancePct: 33.33333333333333,
//     feeBalance: 0, feeStatus: 'clear', isSectionA: false, latestFirst: [ 'P', 'A', 'A' ], hasBadgeList: true } ]
```

Operators used, by kind:
| Kind | Operators in the project |
|---|---|
| Query | `$elemMatch`, `$lt`, `$or`, `$nor`, `$gte`, `$exists`, `$size` (query form), `$expr` |
| Update | `$inc`, `$max`, `$currentDate`, `$rename`, `$setOnInsert`, `$set`, `$push` (+ `$each`, `$sort`, `$position`), `$addToSet`, `$pop`, `$pull`, `$[g]` + `arrayFilters` |
| Expression | `$concat`, `$toUpper`, `$substrCP`, `$toString`, `$size`, `$sum`, `$floor`, `$divide`, `$multiply`, `$arrayElemAt`, `$sortArray`, `$filter`, `$eq`, `$gt`, `$abs`, `$subtract`, `$cmp`, `$switch`, `$strcasecmp`, `$reverseArray`, `$isArray` |

Ideas to extend it yourself: add `$pullAll` to remove several badges at once, `$min` to keep the lowest rank, and `$toLower` to search names without caring about case.

---

---
← [$toLower](51-tolower.md) | [Section overview](README.md) · [Quick view](notes.md)
