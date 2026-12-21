# $first
> Part of **Aggregation** (GeeksforGeeks MongoDB tutorial, section 7). Notes are in my own words.

**`$first`** is an accumulator used inside **`$group`**. It returns the value of a field from the **first document of each group**.

Key points:
- Used inside `$group`.
- Returns **one field's value** from the first document in each group.
- "First" depends on the **order the documents arrive in**. So you almost always put a **`$sort` before `$group`**.
- Useful to pick a **representative** value per group: the oldest, the latest, the cheapest.

## Syntax
```javascript
// no-run
{
  $group: {
    _id: <expression>,
    firstField: { $first: "$fieldName" }
  }
}
```

| Part | Meaning |
|---|---|
| `_id` | the group key |
| `firstField` | your name for the output field |
| `$first: "$fieldName"` | take `fieldName` from the first document of the group |

## Sample data `students`
| _id | name | age | grade |
|---|---|---|---|
| 1 | Asha | 15 | 10 |
| 2 | Ravi | 16 | 10 |
| 3 | Neha | 16 | 11 |
| 4 | Karan | 17 | 11 |
| 5 | Meera | 18 | 12 |
| 6 | Arjun | 17 | 12 |

## Example 1: the oldest student in each grade
Sort by **grade ascending**, then **age descending**. So inside each grade the oldest student comes first, and `$first` picks them.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  age: 15, grade: 10 },
  { _id: 2, name: "Ravi",  age: 16, grade: 10 },
  { _id: 3, name: "Neha",  age: 16, grade: 11 },
  { _id: 4, name: "Karan", age: 17, grade: 11 },
  { _id: 5, name: "Meera", age: 18, grade: 12 },
  { _id: 6, name: "Arjun", age: 17, grade: 12 }
]);

printjson(db.students.aggregate([
  { $sort: { grade: 1, age: -1 } },
  { $group: { _id: "$grade", oldestStudent: { $first: "$name" } } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 10, oldestStudent: 'Ravi' },
//   { _id: 11, oldestStudent: 'Karan' },
//   { _id: 12, oldestStudent: 'Meera' } ]
```

How it works:
1. `$sort` orders by grade, then by age from high to low.
2. `$group` makes one group per grade.
3. `$first` takes the name from the first (= oldest) document of each group.

## Example 2: several fields — `$first` and `$last`
`$last` is the partner of `$first`: the value from the **last** document of the group. With the **same sort**, `$first` gives the oldest and `$last` the youngest.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  age: 15, grade: 10 },
  { _id: 2, name: "Ravi",  age: 16, grade: 10 },
  { _id: 3, name: "Neha",  age: 16, grade: 11 },
  { _id: 4, name: "Karan", age: 17, grade: 11 },
  { _id: 5, name: "Meera", age: 18, grade: 12 },
  { _id: 6, name: "Arjun", age: 17, grade: 12 }
]);

printjson(db.students.aggregate([
  { $sort: { grade: 1, age: -1 } },
  { $group: {
      _id: "$grade",
      oldest:    { $first: "$name" },
      oldestAge: { $first: "$age" },
      youngest:  { $last: "$name" },
      youngestAge: { $last: "$age" }
  } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 10, oldest: 'Ravi',  oldestAge: 16, youngest: 'Asha',  youngestAge: 15 },
//   { _id: 11, oldest: 'Karan', oldestAge: 17, youngest: 'Neha',  youngestAge: 16 },
//   { _id: 12, oldest: 'Meera', oldestAge: 18, youngest: 'Arjun', youngestAge: 17 } ]
```

**Warning:** without the `$sort`, `$first` / `$last` just return whatever document happened to arrive first or last. The result then has **nothing to do with age**. Always sort first if the meaning depends on order.

## (my addition) Other ways to get "first per group"
- `$first: "$$ROOT"` keeps the **whole first document**, not just one field.
- `$top` / `$bottom` (5.2+) take their own `sortBy`, so no separate `$sort` stage is needed. `$topN` / `$firstN` return the first **N** values.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  age: 15, grade: 10 },
  { _id: 2, name: "Ravi",  age: 16, grade: 10 },
  { _id: 3, name: "Neha",  age: 16, grade: 11 },
  { _id: 4, name: "Karan", age: 17, grade: 11 }
]);

printjson(db.students.aggregate([
  { $group: {
      _id: "$grade",
      oldest: { $top: { sortBy: { age: -1 }, output: "$name" } },
      twoYoungest: { $bottomN: { n: 2, sortBy: { age: -1 }, output: "$name" } }
  } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 10, oldest: 'Ravi', twoYoungest: [ 'Ravi', 'Asha' ] },
//   { _id: 11, oldest: 'Karan', twoYoungest: [ 'Karan', 'Neha' ] } ]
```

## SQL ↔ MongoDB (my addition)
In SQL, "first row per group" usually needs a window function:

```sql
-- no-run
SELECT grade, name AS oldest_student
FROM (
  SELECT grade, name, ROW_NUMBER() OVER (PARTITION BY grade ORDER BY age DESC) AS rn
  FROM students
) t
WHERE rn = 1;
```

In MongoDB it is `$sort` + `$group` with `$first`.

## One line to remember
`$first` takes the value from the first document of each group, so sort before you group.

---
← [$lookup](10-lookup.md) | [Section overview](README.md) · [Quick view](notes.md) | [Map-Reduce](12-map-reduce.md) →
