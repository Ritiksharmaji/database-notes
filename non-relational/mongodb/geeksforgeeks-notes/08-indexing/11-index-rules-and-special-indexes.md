# Index Rules and Special Indexes (my addition)
> Part of **Indexing** (GeeksforGeeks MongoDB tutorial, section 8). Notes are in my own words.

Everything in this topic is (my addition): the ESR rule for compound indexes, and the index options **partial**, **unique**, **TTL**, **sparse**, **wildcard** and **hidden** with full examples.

## The ESR rule (my addition)
When you design a **compound** index for a query, order the fields like this:
1. **E**quality fields first (`status: "paid"`),
2. then **S**ort fields (`sort({ date: -1 })`),
3. then **R**ange fields (`amount: { $gt: 100 }`).

Why: after the equality fields, the index entries are already in **sort order**, so no in-memory `SORT` is needed. If the range field came before the sort field, the matching entries would be ordered by the **range** field, and MongoDB would have to sort them again.

```javascript
db.orders.drop();
const docs = [];
for (let i = 1; i <= 5000; i++) {
  docs.push({ _id: i, status: ["paid", "pending", "failed"][i % 3], amount: i % 500, date: new Date(Date.UTC(2026, 0, 1) + i * 60000) });
}
db.orders.insertMany(docs);

function stages(plan) {
  const out = []; let p = plan.queryPlan || plan;
  while (p) { out.push(p.stage); p = p.inputStage || (p.inputStages && p.inputStages[0]); }
  return out;
}
const query = { status: "paid", amount: { $gt: 400 } };   // E = status, R = amount
const sortSpec = { date: -1 };                             // S = date

// Wrong order: E, R, S  -> needs an in-memory SORT
db.orders.createIndex({ status: 1, amount: 1, date: -1 }, { name: "ERS" });
let e = db.orders.find(query).sort(sortSpec).hint("ERS").explain("executionStats");
print("ERS:", JSON.stringify(stages(e.queryPlanner.winningPlan)), e.executionStats.nReturned);
// result: ERS: ["FETCH","SORT","IXSCAN"] 330

// Right order: E, S, R  -> no SORT stage
db.orders.createIndex({ status: 1, date: -1, amount: 1 }, { name: "ESR" });
e = db.orders.find(query).sort(sortSpec).hint("ESR").explain("executionStats");
print("ESR:", JSON.stringify(stages(e.queryPlanner.winningPlan)), e.executionStats.nReturned);
// result: ESR: ["FETCH","IXSCAN"] 330
```

(`hint()` forces each index so we can compare them; normally the planner picks one itself.) The ESR plan may read a few more index keys, but it avoids a blocking sort and can stream results — great with `limit()`.

## Unique index (my addition)
`unique: true` rejects a second document with the same value. On a **compound** index, the **combination** must be unique. Documents **missing** the field count as `null`, so only **one** such document is allowed — unless you combine `unique` with `sparse` or a `partialFilterExpression`.

```javascript
db.users.drop();
db.users.createIndex({ email: 1 }, { unique: true });
db.users.insertOne({ _id: 1, email: "asha@example.com" });
try { db.users.insertOne({ _id: 2, email: "asha@example.com" }); } catch (e) { print(e.code); }
// result: 11000

// missing field counts as null: only one such document allowed
db.users.insertOne({ _id: 3 });
try { db.users.insertOne({ _id: 4 }); } catch (e) { print(e.message.includes("dup key: { email: null }")); }
// result: true

// compound unique: the pair must be unique
db.enrol.drop();
db.enrol.createIndex({ student: 1, course: 1 }, { unique: true });
db.enrol.insertMany([ { student: "Asha", course: "DBMS" }, { student: "Asha", course: "OS" } ]);  // OK
try { db.enrol.insertOne({ student: "Asha", course: "DBMS" }); } catch (e) { print(e.code); }
// result: 11000
```

## Sparse index (my addition)
`sparse: true` indexes **only documents that have the field** (even if its value is `null`). It is smaller, and with `unique` it allows **many** documents without the field.

```javascript
db.users.drop();
db.users.insertMany([ { _id: 1, phone: "98000" }, { _id: 2 }, { _id: 3 } ]);  // 2 and 3 have no phone

db.users.createIndex({ phone: 1 }, { unique: true, sparse: true });
db.users.insertOne({ _id: 4 });                     // fine: no phone -> not in the index
try { db.users.insertOne({ _id: 5, phone: "98000" }); } catch (e) { print(e.code); }
// result: 11000

// careful: a sparse index is NOT used when it would miss documents, e.g. a sort over everything
const w = db.users.find().sort({ phone: 1 }).explain().queryPlanner.winningPlan;
print(w.stage);
// result: SORT
```

## Partial index (my addition)
`partialFilterExpression` indexes only documents that match a filter. It is the **more flexible** form of sparse (MongoDB recommends partial over sparse). A query uses it only if its filter is **inside** the partial filter.

```javascript
db.orders.drop();
const docs = [];
for (let i = 1; i <= 3000; i++) docs.push({ _id: i, status: i % 100 === 0 ? "failed" : "paid", customer: "c" + (i % 300) });
db.orders.insertMany(docs);

// only the few "failed" orders are indexed: a tiny index
db.orders.createIndex({ customer: 1 }, { partialFilterExpression: { status: "failed" } });

function topStages(c) {
  const out = []; let p = c.explain().queryPlanner.winningPlan;
  p = p.queryPlan || p;
  while (p) { out.push(p.stage); p = p.inputStage; }
  return JSON.stringify(out);
}
print(topStages(db.orders.find({ customer: "c0", status: "failed" })));   // filter is covered by the partial filter
// result: ["FETCH","IXSCAN"]
print(topStages(db.orders.find({ customer: "c0" })));                     // could match "paid" docs too
// result: ["COLLSCAN"]
printjson(db.orders.find({ customer: "c0", status: "failed" }, { _id: 1 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 300 }, { _id: 600 }, { _id: 900 }, { _id: 1200 }, { _id: 1500 }, { _id: 1800 }, { _id: 2100 }, { _id: 2400 }, { _id: 2700 }, { _id: 3000 } ]
```

Unique + partial: "an email must be unique **among active users** only":

```javascript
db.users.drop();
db.users.createIndex({ email: 1 }, { unique: true, partialFilterExpression: { active: true } });
db.users.insertMany([
  { _id: 1, email: "asha@example.com", active: false },
  { _id: 2, email: "asha@example.com", active: false },   // OK: inactive users are not indexed
  { _id: 3, email: "asha@example.com", active: true }     // OK: first active one
]);
try { db.users.insertOne({ _id: 4, email: "asha@example.com", active: true }); } catch (e) { print(e.code); }
// result: 11000
```

## TTL index (my addition)
A **TTL** (time to live) index deletes documents **automatically** after `expireAfterSeconds`, counted from a **date** field. A background task checks about **every 60 seconds**, so deletion is not instant. Rules: single field only, the field must hold a **Date** (or an array of dates), and it cannot be on `_id`.

```javascript
db.sessions.drop();
db.sessions.insertMany([
  { _id: "s1", user: "Asha", createdAt: ISODate("2026-03-15T10:00:00Z") },
  { _id: "s2", user: "Ravi", createdAt: ISODate("2026-03-15T10:05:00Z") }
]);

print(db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 }));   // 1 hour
// result: createdAt_1
printjson(db.sessions.getIndexes().find(i => i.name === "createdAt_1"));
// result: { v: 2, key: { createdAt: 1 }, name: 'createdAt_1', expireAfterSeconds: 3600 }

// change the time later without rebuilding: collMod
printjson(db.runCommand({ collMod: "sessions", index: { name: "createdAt_1", expireAfterSeconds: 7200 } }).expireAfterSeconds_new);
// result: Long('7200')
```

Both sessions have old dates, so the TTL monitor will delete them on one of its next passes (within about a minute) — that is why I don't print the count afterwards. Another pattern: `expireAfterSeconds: 0` with an `expireAt` date field → each document expires **at its own** time.

## Wildcard index, more options (my addition)
`{ "$**": 1 }` with **`wildcardProjection`** chooses which paths go in. Wildcard indexes help **one field at a time** queries on unknown fields; they are not a replacement for a well-designed compound index.

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Phone",  attrs: { ram: "8GB", color: "black" }, internal: { cost: 100 } },
  { _id: 2, name: "Laptop", attrs: { ram: "16GB", weight: "1.2kg" }, internal: { cost: 500 } }
]);

// all fields except the "internal" sub-document
print(db.products.createIndex({ "$**": 1 }, { wildcardProjection: { internal: 0 } }));
// result: $**_1

const w1 = db.products.find({ "attrs.weight": "1.2kg" }).explain().queryPlanner.winningPlan;
print(w1.stage, w1.inputStage.stage);        // indexed path
// result: FETCH IXSCAN
const w2 = db.products.find({ "internal.cost": 500 }).explain().queryPlanner.winningPlan;
print(w2.stage);                              // excluded path -> collection scan
// result: COLLSCAN
```

## Hidden index (my addition)
A **hidden** index is **maintained** on every write but **ignored** by the planner. Use it to test the effect of removing an index, **without** the cost of rebuilding it if you change your mind. (Hidden `unique` indexes still **enforce** uniqueness; TTL hidden indexes still **expire** documents.)

```javascript
db.orders.drop();
const docs = [];
for (let i = 1; i <= 2000; i++) docs.push({ _id: i, customer: "c" + (i % 100) });
db.orders.insertMany(docs);
db.orders.createIndex({ customer: 1 });

function firstStage() {
  const p = db.orders.find({ customer: "c7" }).explain().queryPlanner.winningPlan;
  return (p.inputStage || p).stage;
}
print(firstStage());
// result: IXSCAN
db.orders.hideIndex("customer_1");          // planner ignores it now
print(firstStage());
// result: COLLSCAN
print(db.orders.getIndexes().find(i => i.name === "customer_1").hidden);
// result: true
db.orders.unhideIndex("customer_1");        // instantly back, no rebuild
print(firstStage());
// result: IXSCAN
```

## Summary of index options (my addition)
| Option | One-line meaning | Typical use |
|---|---|---|
| `unique` | no duplicate values | emails, usernames, (student, course) pairs |
| `sparse` | skip documents without the field | optional unique fields (older style) |
| `partialFilterExpression` | index only matching documents | "only active", "only failed", unique among a subset |
| `expireAfterSeconds` | auto-delete after N seconds | sessions, OTP codes, logs |
| `wildcardProjection` | choose paths for a `$**` index | dynamic attributes |
| `hidden` | keep the index but don't use it | safe test before dropping |
| ESR order | Equality → Sort → Range | designing compound indexes |

## SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `CREATE UNIQUE INDEX ... WHERE active` | `unique` + `partialFilterExpression` |
| (no built-in TTL; use a cron job / `pg_cron` to `DELETE` old rows) | TTL index |
| (no hidden indexes; drop and recreate) | `hideIndex()` / `unhideIndex()` |

---
← [Text Indexes](10-text-indexes.md) | [Section overview](README.md) · [Quick view](notes.md)
