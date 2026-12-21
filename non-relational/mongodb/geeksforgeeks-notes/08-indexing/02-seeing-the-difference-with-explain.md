# Seeing the Difference with explain()
> Part of **Indexing** (GeeksforGeeks MongoDB tutorial, section 8). Notes are in my own words.

`explain("executionStats")` shows **how** MongoDB ran a query. The fields we care about (they do not change between runs):

| Field | Meaning |
|---|---|
| `winningPlan.stage` (and its `inputStage`) | the plan: `COLLSCAN`, or `FETCH` ← `IXSCAN`, or `PROJECTION_COVERED` ← `IXSCAN`, plus `SORT` if an in-memory sort was needed |
| `nReturned` | how many documents the query returned |
| `totalKeysExamined` | how many **index entries** were read |
| `totalDocsExamined` | how many **documents** were read |

The ideal is `totalDocsExamined` close to `nReturned`. (Timing fields like `executionTimeMillis` change every run, so I don't print them.)

The helper `stages()` below walks from the top stage down through `inputStage`, so we can print the plan as a short list.

```javascript
db.orders.drop();
const docs = [];
for (let i = 1; i <= 10000; i++) {
  docs.push({ _id: i, customer: "cust" + (i % 500), city: ["Pune", "Delhi", "Goa", "Agra"][i % 4], amount: i % 1000 });
}
db.orders.insertMany(docs);

function stages(plan) {                  // e.g. [ 'FETCH', 'IXSCAN' ]
  const out = [];
  let p = plan.queryPlan || plan;
  while (p) { out.push(p.stage); p = p.inputStage || (p.inputStages && p.inputStages[0]); }
  return out;
}
function show(label, exp) {
  const s = exp.executionStats;
  print(label, JSON.stringify(stages(exp.queryPlanner.winningPlan)),
        "nReturned=" + s.nReturned, "keys=" + s.totalKeysExamined, "docs=" + s.totalDocsExamined);
}

// 1. no index on "customer" -> COLLSCAN reads all 10000 documents
show("before:", db.orders.find({ customer: "cust42" }).explain("executionStats"));
// result: before: ["COLLSCAN"] nReturned=20 keys=0 docs=10000

// 2. create an index -> IXSCAN reads 20 index keys and 20 documents
db.orders.createIndex({ customer: 1 });
show("after: ", db.orders.find({ customer: "cust42" }).explain("executionStats"));
// result: after:  ["FETCH","IXSCAN"] nReturned=20 keys=20 docs=20
```

From 10 000 documents read down to 20. `FETCH` still reads each of the 20 matching documents. You get `docs=0` only with a **covered query** (next block).

## Covered query
If the query **filters** and **returns** only fields that are **in the index** (and hides `_id`), MongoDB answers from the index alone. The plan shows `PROJECTION_COVERED` and **no documents are read**.

```javascript
db.orders.drop();
const docs = [];
for (let i = 1; i <= 10000; i++) {
  docs.push({ _id: i, customer: "cust" + (i % 500), city: ["Pune", "Delhi", "Goa", "Agra"][i % 4], amount: i % 1000 });
}
db.orders.insertMany(docs);
db.orders.createIndex({ customer: 1 });

function stages(plan) {
  const out = [];
  let p = plan.queryPlan || plan;
  while (p) { out.push(p.stage); p = p.inputStage || (p.inputStages && p.inputStages[0]); }
  return out;
}
const exp = db.orders.find({ customer: "cust42" }, { _id: 0, customer: 1 }).explain("executionStats");
print(JSON.stringify(stages(exp.queryPlanner.winningPlan)),
      exp.executionStats.nReturned, exp.executionStats.totalKeysExamined, exp.executionStats.totalDocsExamined);
// result: ["PROJECTION_COVERED","IXSCAN"] 20 20 0
```

## SQL ↔ MongoDB (my addition)
| SQL (PostgreSQL) | MongoDB |
|---|---|
| `EXPLAIN ANALYZE SELECT ...` | `.explain("executionStats")` |
| `Seq Scan` | `COLLSCAN` |
| `Index Scan` | `FETCH` + `IXSCAN` |
| `Index Only Scan` | `PROJECTION_COVERED` + `IXSCAN` |
| `CREATE INDEX ON t (col)` | `db.t.createIndex({ col: 1 })` |

## One line to remember
`COLLSCAN` with `totalDocsExamined` = whole collection means "no useful index"; `IXSCAN` with `totalDocsExamined` ≈ `nReturned` means the index is doing its job.

---
← [What an Index Is](01-what-an-index-is.md) | [Section overview](README.md) · [Quick view](notes.md) | [createIndex() Method](03-createindex-method.md) →
