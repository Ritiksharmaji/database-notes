# Field update operators (overview)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**Field update operators** change **only some fields** of a document. The rest of the document stays as it is. The alternative is to **replace** the whole document, which is slower and riskier.

Main features:
- **Efficiency** — only the targeted fields are written.
- **Atomicity** — an update on one document is **all or nothing**.
- **Flexibility** — many fields can change in one update, including **nested** fields (dot notation).

| Operator | What it does |
|---|---|
| `$currentDate` | sets a field to the current date (Date or Timestamp) |
| `$inc` | adds a number (or subtracts, with a negative number) |
| `$max` | sets the value only if the new value is **bigger** |
| `$min` | sets the value only if the new value is **smaller** |
| `$mul` | multiplies the field by a number |
| `$rename` | renames a field |
| `$setOnInsert` | sets fields **only when an upsert inserts** a new document |
| `$set` / `$unset` (my addition) | sets a value / removes a field |

## All operators in one run
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: { first: "Asha", last: "Rao" },  unit: "Sales", personal: { salary: 20000 } },
  { _id: 2, name: { first: "Ravi", last: "Menon" }, unit: "Ops",   personal: { salary: 30000 } }
]);

// $currentDate: set joiningDate to "now"
db.employees.updateOne({ "name.first": "Asha" }, { $currentDate: { joiningDate: true } });
print(db.employees.findOne({ _id: 1 }).joiningDate instanceof Date);   // result: true

// $inc: add 3000
db.employees.updateOne({ "name.first": "Ravi" }, { $inc: { "personal.salary": 3000 } });
print(db.employees.findOne({ _id: 2 }).personal.salary);   // result: 33000

// $max: 40000 is bigger than 33000, so it is set
db.employees.updateOne({ "name.first": "Ravi" }, { $max: { "personal.salary": 40000 } });
print(db.employees.findOne({ _id: 2 }).personal.salary);   // result: 40000

// $min: 5000 is smaller than 40000, so it is set
db.employees.updateOne({ "name.first": "Ravi" }, { $min: { "personal.salary": 5000 } });
print(db.employees.findOne({ _id: 2 }).personal.salary);   // result: 5000

// $mul: double it
db.employees.updateOne({ "name.first": "Ravi" }, { $mul: { "personal.salary": 2 } });
print(db.employees.findOne({ _id: 2 }).personal.salary);   // result: 10000

// $rename: unit -> department
db.employees.updateOne({ "name.first": "Asha" }, { $rename: { unit: "department" } });
printjson(Object.keys(db.employees.findOne({ _id: 1 })));
// result: [ '_id', 'name', 'personal', 'joiningDate', 'department' ]   <- renamed field moves to the end

// $setOnInsert with upsert: no Meera exists, so a new document is inserted
db.employees.updateOne(
  { "name.first": "Meera", age: 24, phone: "98200 33333" },
  { $setOnInsert: { department: "HR", "personal.salary": 30000 } },
  { upsert: true }
);
printjson(db.employees.findOne({ "name.first": "Meera" }, { _id: 0 }));
// result: { phone: '98200 33333', age: 24, name: { first: 'Meera' },
//           department: 'HR', personal: { salary: 30000 } }
// The fields from the filter (phone, age, name) are copied into the new document first.
```

---
← [$floor](23-floor.md) | [Section overview](README.md) · [Quick view](notes.md) | [$currentDate (detail)](25-currentdate.md) →
