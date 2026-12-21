# $out
> Part of **Aggregation** (GeeksforGeeks MongoDB tutorial, section 7). Notes are in my own words.

**`$out`** is a pipeline stage that **writes the pipeline result into a collection**.

- The target can be a **new** collection, or an **existing** one, which is then **replaced**.
- `$out` must be the **last stage** of the pipeline.
- Later you can just read the saved collection, without running the heavy pipeline again.

## Key features
| Feature | Meaning |
|---|---|
| Stores results | the final output is saved for re-use |
| Creates or replaces | creates the collection if it does not exist; otherwise **overwrites** all its data |
| Speeds up repeated reads | run an expensive pipeline once, read the result many times |
| Supports analytics | good for report and data-warehouse style collections |
| Must be last | no stage may come after `$out` |

## Syntax
```javascript
// no-run
{ $out: "<output-collection>" }                                // same database
{ $out: { db: "<output-db>", coll: "<output-collection>" } }   // any database
```

| Part | Meaning |
|---|---|
| `$out` | the stage |
| `db` | the database to write into |
| `coll` | the collection that will hold the results |

## Example: total items sold per store
Steps:
1. **Aggregate** the sales and **write** the result into a new collection `store_totals`.
2. **Check** the new collection exists (in a script: `db.getCollectionNames()`; in the interactive shell: `show collections`).
3. **Read** the new collection with `find()`.
4. **Understand** it: one document per store, with the total.

```javascript
db.sales.drop();
db.store_totals.drop();
db.sales.insertMany([
  { _id: 1, store: "Pune",  item: "pen",      qty: 10 },
  { _id: 2, store: "Delhi", item: "notebook", qty: 4 },
  { _id: 3, store: "Pune",  item: "bag",      qty: 2 },
  { _id: 4, store: "Delhi", item: "pen",      qty: 6 },
  { _id: 5, store: "Goa",   item: "bottle",   qty: 3 }
]);

// Step 1: aggregate and save. $out returns no documents to the shell.
const out = db.sales.aggregate([
  { $group: { _id: "$store", itemsSold: { $sum: "$qty" } } },
  { $out: "store_totals" }                       // must be the LAST stage
]).toArray();
printjson(out);
// result: []

// Step 2: the collection now exists
print(db.getCollectionNames().includes("store_totals"));
// result: true

// Step 3: read it
printjson(db.store_totals.find().sort({ _id: 1 }).toArray());
// result:
// [ { _id: 'Delhi', itemsSold: 10 }, { _id: 'Goa', itemsSold: 3 },
//   { _id: 'Pune', itemsSold: 12 } ]
```

Step 4: `store_totals` holds a ready-made summary, one document per store.

### `$out` replaces everything
```javascript
db.sales.drop();
db.store_totals.drop();
db.sales.insertMany([
  { _id: 1, store: "Pune", qty: 10 },
  { _id: 2, store: "Goa",  qty: 3 }
]);
db.store_totals.insertOne({ _id: "OLD", itemsSold: 999 });   // old data in the target

db.sales.aggregate([
  { $match: { store: "Pune" } },
  { $group: { _id: "$store", itemsSold: { $sum: "$qty" } } },
  { $out: "store_totals" }
]);
printjson(db.store_totals.find().toArray());
// result: [ { _id: 'Pune', itemsSold: 10 } ]    <- the "OLD" document is gone
```

### The `{ db, coll }` form
```javascript
db.sales.drop();
db.sales.insertMany([ { _id: 1, store: "Pune", qty: 10 } ]);

db.sales.aggregate([
  { $group: { _id: "$store", itemsSold: { $sum: "$qty" } } },
  { $out: { db: db.getName(), coll: "store_totals_v2" } }   // current db, by name
]);
printjson(db.store_totals_v2.find().toArray());
// result: [ { _id: 'Pune', itemsSold: 10 } ]
db.store_totals_v2.drop();
```

## Use cases
- **Data warehousing**: keep pre-aggregated data in separate collections.
- **Performance**: build small **summary collections** from huge ones.
- **Pre-computed analytics**: compute once, read many times.
- **Historical snapshots**: save a summary per day/month to follow trends, and keep operational collections small.
- **Periodic reports**: a scheduled job runs the pipeline; the report reads the saved result fast.

## `$out` vs `$merge`
| | `$out` | `$merge` |
|---|---|---|
| Target collection | creates it, or **replaces** it completely | creates it, or **merges** into it |
| Existing data | **lost** (replaced) | **kept**; matching documents are updated, new ones inserted |
| Typical use | a fresh, separate result | **incremental** updates to a summary |

(`$merge` gets a full example in the extra-stages topic, my addition.)

## Best practices
- **No capped collections.** `$out` cannot write into one. Real error from MongoDB 9.0: `namespace '...' is capped so it can't be used for $out`.
- **No sharded output.** The `$out` target cannot be a sharded collection (use `$merge` for that — my addition).
- **Index the output** collection if you will query it.
- **Protect existing data**: `$out` overwrites, so check you are not destroying something important.
- Use **`$merge`** when results should be **combined**, not replaced.

```javascript
// no-run
// Deliberate error: $out not in the last position (run by hand on MongoDB 9.0)
db.sales.aggregate([ { $out: "x" }, { $match: {} } ]);
// MongoServerError: $out can only be the final stage in the pipeline
```

(my addition) `$out` writes into a **temporary** collection first and **renames** it at the end, so readers never see a half-written target. Indexes that existed on the old target are kept.

## One line to remember
`$out` = "save this result as a collection, replacing what was there", and it must be the last stage.

---
← [Aggregation Commands](06-aggregation-commands.md) | [Section overview](README.md) · [Quick view](notes.md) | [count() Method](08-count-method.md) →
