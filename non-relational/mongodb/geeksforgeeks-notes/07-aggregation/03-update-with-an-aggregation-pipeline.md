# Update with an Aggregation Pipeline
> Part of **Aggregation** (GeeksforGeeks MongoDB tutorial, section 7). Notes are in my own words.

Normally an update uses operators like `$set: { field: value }` with a **fixed** value. Since **MongoDB 4.2**, the second argument of an update can also be an **array of pipeline stages**. Then the new value can be **calculated from the document's own fields**.

Why this is useful:
- The document is changed **in place**, using pipeline expressions.
- You do not need to read documents into your app, calculate, and write them back. Less code on the application side.
- More flexible updates, done in one round trip.

**Allowed stages inside an update pipeline** (only a small set):

| Stage | Use in an update |
|---|---|
| `$set` / `$addFields` | add or overwrite fields (these two are aliases) |
| `$project` | keep / drop fields |
| `$unset` | remove fields |
| `$replaceRoot` / `$replaceWith` | replace the whole document (`$replaceWith` is my addition) |

Stages that **change the number of documents** or need other documents are **not allowed**: `$group`, `$sort`, `$lookup`, `$match`, and so on.

```javascript
// no-run
// Deliberate error, run by hand on MongoDB 9.0:
db.employees.updateOne({}, [ { $group: { _id: null } } ]);
// MongoServerError: $group is not allowed to be used within an update
```

## Syntax
```javascript
// no-run
db.collection.updateMany(
  <filter>,
  [
    { $set: { <field>: <expression> } },
    ...more stages
  ]
);
```

| Part | Meaning |
|---|---|
| `<filter>` | which documents to update (`{}` = all) |
| `[ ... ]` | the **square brackets** make it a pipeline. Without them it is a normal update |
| `$set` | the stage that writes fields |
| `<field>` | the field to write |
| `<expression>` | an aggregation expression; it can read other fields with `"$field"` |

## Example: give everyone a 10% raise
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  salary: 60000, department: "HR",    status: "Senior" },
  { _id: 2, name: "Ravi",  salary: 45000, department: "Sales", status: "Junior" },
  { _id: 3, name: "Karan", salary: 75000, department: "IT",    status: "Senior" }
]);

const r = db.employees.updateMany(
  {},                                                        // all employees
  [ { $set: { salary: { $multiply: ["$salary", 1.1] } } } ]  // new = old * 1.1
);
print(r.modifiedCount);
// result: 3
printjson(db.employees.find({}, { _id: 0, name: 1, salary: 1 }).toArray());
// result:
// [ { name: 'Asha', salary: 66000 },
//   { name: 'Ravi', salary: 49500.00000000001 },
//   { name: 'Karan', salary: 82500 } ]
```

Look at Ravi: `45000 * 1.1` gives `49500.00000000001`. This is normal **floating-point rounding** for `double` numbers. (my addition) For money, round with `$round`, or store amounts as `Decimal128` (`NumberDecimal("...")`).

```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  salary: 60000 },
  { _id: 2, name: "Ravi",  salary: 45000 },
  { _id: 3, name: "Karan", salary: 75000 }
]);

// (my addition) same raise, rounded to 2 decimal places
db.employees.updateMany({}, [
  { $set: { salary: { $round: [ { $multiply: ["$salary", 1.1] }, 2 ] } } }
]);
printjson(db.employees.find({}, { _id: 0, name: 1, salary: 1 }).toArray());
// result:
// [ { name: 'Asha', salary: 66000 },
//   { name: 'Ravi', salary: 49500 },
//   { name: 'Karan', salary: 82500 } ]
```

## Using aggregation operators in updates
Any aggregation expression can be used inside the update pipeline: maths, strings, dates, and conditions.

### Example with `$cond`
`$cond` is the **if / then / else** of aggregation. Here: salary **≥ 50000** → `"Senior"`, else `"Junior"`.

```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  salary: 60000 },
  { _id: 2, name: "Ravi",  salary: 45000 },
  { _id: 3, name: "Karan", salary: 75000 }
]);

db.employees.updateMany({}, [
  { $set: {
      status: {
        $cond: {
          if:   { $gte: ["$salary", 50000] },  // condition
          then: "Senior",                      // value when true
          else: "Junior"                       // value when false
        }
      }
  } }
]);
printjson(db.employees.find({}, { _id: 0, name: 1, status: 1 }).toArray());
// result:
// [ { name: 'Asha', status: 'Senior' },
//   { name: 'Ravi', status: 'Junior' },
//   { name: 'Karan', status: 'Senior' } ]
```

Note the form: inside an expression, `$gte` takes an **array** `["$salary", 50000]`. This is different from the query form `{ salary: { $gte: 50000 } }`.

## Combining several stages
One update can have **several stages**. They run in order, and a later stage sees the result of the earlier one.

### Example: change two fields in one update
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  salary: 60000, department: "HR" },
  { _id: 2, name: "Ravi",  salary: 45000, department: "Sales" },
  { _id: 3, name: "Karan", salary: 75000, department: "IT" }
]);

db.employees.updateMany({}, [
  { $set: { salary: { $round: [ { $multiply: ["$salary", 1.1] }, 2 ] } } }, // stage 1
  { $set: { department: "Engineering" } }                                  // stage 2
]);
printjson(db.employees.find({}, { _id: 0 }).toArray());
// result:
// [ { name: 'Asha', salary: 66000, department: 'Engineering' },
//   { name: 'Ravi', salary: 49500, department: 'Engineering' },
//   { name: 'Karan', salary: 82500, department: 'Engineering' } ]
```

### (my addition) A later stage using a field from an earlier stage
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, first: "Asha", last: "Rao",   salary: 60000 },
  { _id: 2, first: "Ravi", last: "Kumar", salary: 45000 }
]);

db.employees.updateMany({}, [
  { $set: { fullName: { $concat: ["$first", " ", "$last"] } } },
  { $set: { label: { $concat: ["$fullName", " (", { $toString: "$salary" }, ")"] } } },
  { $unset: ["first", "last"] }
]);
printjson(db.employees.find().toArray());
// result:
// [ { _id: 1, salary: 60000, fullName: 'Asha Rao', label: 'Asha Rao (60000)' },
//   { _id: 2, salary: 45000, fullName: 'Ravi Kumar', label: 'Ravi Kumar (45000)' } ]
```

## SQL ↔ MongoDB (my addition)
| SQL | MongoDB |
|---|---|
| `UPDATE emp SET salary = salary * 1.1;` | `updateMany({}, [ { $set: { salary: { $multiply: ["$salary", 1.1] } } } ])` |
| `UPDATE emp SET status = CASE WHEN salary >= 50000 THEN 'Senior' ELSE 'Junior' END;` | `updateMany({}, [ { $set: { status: { $cond: [...] } } } ])` |

## One line to remember
Put the update in **square brackets** and it becomes a pipeline, so new values can be computed from the document's own fields.

---
← [Aggregation in MongoDB](02-aggregation-in-mongodb.md) | [Section overview](README.md) · [Quick view](notes.md) | [Aggregation Pipeline Stages](04-aggregation-pipeline-stages.md) →
