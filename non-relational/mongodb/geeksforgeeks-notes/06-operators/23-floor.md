# $floor
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$floor`** rounds a number **down** to the nearest whole number (the biggest integer that is less than or equal to it).

Key points:
- It always rounds **down**: `7.9 → 7`, `-2.1 → -3`.
- Used in **`$project`, `$addFields`** (and `$group`, etc.).
- Accepts **fields, constants or numeric expressions**.
- Good for **reports, formatting and analytics** — clean whole numbers.

## Syntax
```javascript
// no-run
{ $floor: <number> }
```
- `<number>` is a field, constant or expression.
- Returns the largest integer `≤` the input.
- Works on computed values, not only fixed numbers.

## Use cases
- **Normalisation** — round money or scores down to a standard form.
- **Formatting** — clean integers for dashboards.
- **Transformation** — combine with `$add`, `$subtract`, `$multiply` (e.g. `floor(price * 0.9)`).
- **Consistency** — keep numeric values uniform during aggregation.
- **In-database work** — round on the server, not in the app.

## Examples: top-level field, embedded field
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha", department: "Development", perfPoint: 7.8 },
  { _id: 2, name: "Ravi", department: "Development", perfPoint: -2.1 },
  { _id: 3, name: "Neha", department: "HR", details: { perfPoint: 9.99 } }
]);

// 1) round a top-level field down
printjson(db.employees.aggregate([
  { $match: { department: "Development" } },
  { $project: { _id: 0, name: 1, perfPoint: 1, floorPoint: { $floor: "$perfPoint" } } }
]).toArray());
// result: [ { name: 'Asha', perfPoint: 7.8, floorPoint: 7 },
//           { name: 'Ravi', perfPoint: -2.1, floorPoint: -3 } ]   <- down means towards minus infinity

// 2) round an embedded field down
printjson(db.employees.aggregate([
  { $match: { department: "HR" } },
  { $project: { _id: 0, name: 1, "details.perfPoint": 1, floorPoint: { $floor: "$details.perfPoint" } } }
]).toArray());
// result: [ { name: 'Neha', details: { perfPoint: 9.99 }, floorPoint: 9 } ]
```

## Related rounding operators (my addition)
| Operator | Does | `7.5` | `-7.5` |
|---|---|---|---|
| `$floor` | round down | 7 | -8 |
| `$ceil` | round up | 8 | -7 |
| `$round` (with places) | round to nearest (half to even) | 8 | -8 |
| `$trunc` | cut the decimals | 7 | -7 |

```javascript
db.nums.drop();
db.nums.insertMany([{ _id: 1, v: 7.5 }, { _id: 2, v: -7.5 }]);
printjson(db.nums.aggregate([
  { $project: { _id: 0, v: 1, floor: { $floor: "$v" }, ceil: { $ceil: "$v" },
                round: { $round: ["$v", 0] }, trunc: { $trunc: "$v" }, mod3: { $mod: ["$v", 3] } } }
]).toArray());
// result: [ { v: 7.5,  floor: 7,  ceil: 8,  round: 8,  trunc: 7,  mod3: 1.5 },
//           { v: -7.5, floor: -8, ceil: -7, round: -8, trunc: -7, mod3: -1.5 } ]
```

One line to remember: **arithmetic expressions calculate in the pipeline — `$add`/`$subtract` also work with dates in milliseconds, and `$divide` by zero is an error.**

---

# Part 4 — Field update operators

---
← [$abs](22-abs.md) | [Section overview](README.md) · [Quick view](notes.md) | [Field update operators (overview)](24-field-update-operators.md) →
