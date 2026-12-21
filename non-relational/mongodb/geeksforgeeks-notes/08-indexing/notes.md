# Indexing — quick view
> Source topics: GeeksforGeeks MongoDB tutorial, section 8. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable mongosh examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [What an index is](01-what-an-index-is.md) | A sorted structure of field values + pointers: `IXSCAN` instead of a full `COLLSCAN`. |
| 02 | [Seeing it with explain()](02-seeing-the-difference-with-explain.md) | `explain("executionStats")` shows the plan and keys/docs examined; covered queries read no documents. |
| 03 | [createIndex()](03-createindex-method.md) | Creates one index from a keys document plus options (unique, name, collation...). |
| 04 | [getIndexes()](04-getindexes-method.md) | Lists every index with its keys and options, hidden ones too. |
| 05 | [dropIndex()](05-dropindex-method.md) | Drops one index by name or keys; `_id` can never be dropped; `dropIndexes()` for many. |
| 06 | [Types of indexes](06-types-of-indexes.md) | Single, compound, multikey, geospatial, text, hashed and wildcard. |
| 07 | [Single field indexes](07-single-field-indexes.md) | One field or embedded field; an index on a whole embedded object only helps whole-object matches. |
| 08 | [Compound indexes](08-compound-indexes.md) | Several fields in one index; field order and prefixes decide what it can serve. |
| 09 | [Multikey indexes](09-multikey-indexes.md) | Automatic on array fields: one entry per element; no parallel arrays. |
| 10 | [Text indexes](10-text-indexes.md) | Word search with stemming and stop words; one text index per collection. |
| 11 | [Index rules and special indexes](11-index-rules-and-special-indexes.md) | ESR rule, plus unique, sparse, partial, TTL, wildcard and hidden indexes. |

## How an index helps

```
 no index:   find({name:"Asha"})  ->  COLLSCAN: read every document
 with index: find({name:"Asha"})  ->  IXSCAN on name_1 -> FETCH only the matches
 covered:    filter + projection use only indexed fields (and _id: 0)
             -> IXSCAN only, totalDocsExamined = 0
```

## Syntax cheat sheet (mongosh)

```javascript
// no-run  (templates)
db.c.createIndex({ name: 1 })                          // ascending single field
db.c.createIndex({ status: 1, date: -1, amount: 1 })   // compound (ESR order)
db.c.createIndex({ email: 1 }, { unique: true })
db.c.createIndex({ phone: 1 }, { unique: true, partialFilterExpression: { phone: { $exists: true } } })
db.c.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 })   // TTL
db.c.createIndex({ title: "text", body: "text" }, { weights: { title: 5 } })
db.c.createIndex({ location: "2dsphere" })
db.c.createIndex({ userId: "hashed" })
db.c.createIndex({ "attributes.$**": 1 })              // wildcard
db.c.hideIndex("name_1");  db.c.unhideIndex("name_1")

db.c.getIndexes()
db.c.dropIndex("name_1")   // or dropIndex({ name: 1 })
db.c.dropIndexes()         // all except _id

db.c.find({ name: "Asha" }).explain("executionStats")
db.c.find({ $text: { $search: "mongodb index" } })
```

## Which index when

| Need | Index |
|---|---|
| filter or sort on one field | single field |
| filter/sort on several fields | compound, **E**quality → **S**ort → **R**ange |
| query values inside an array | multikey (automatic) |
| word search in text | `"text"` + `$text` |
| near a location / inside a shape | `"2dsphere"` + `$near` / `$geoWithin` |
| even spread for sharding | `"hashed"` |
| unknown or dynamic field names | wildcard `"$**"` |
| no duplicates | `unique` |
| index only some documents | `partialFilterExpression` (or older `sparse`) |
| auto-delete old docs | TTL: `expireAfterSeconds` on a Date field |
| test removing an index safely | `hidden` |

## Traps to remember

- **Prefixes:** an index `{ a, b, c }` serves `a`, `a+b`, `a+b+c` — not `b` or `c` alone.
- **Sort direction:** a sort must match an index prefix in the same directions or **all** reversed.
- **ESR:** put the range field after the sort field, or MongoDB needs an in-memory `SORT`.
- **Parallel arrays:** a compound index may have at most one array field per document; such inserts fail.
- **Text index:** only **one** per collection, and `hint()` cannot be used with `$text`.
- **TTL is not instant:** a background task runs about every 60 seconds; single Date field only, not `_id`.
- **Same keys, different name or options → error** in `createIndex()`.
- **Indexes cost** disk space and slower writes: keep only those your queries use.

### One line to remember
Order compound keys Equality → Sort → Range, and use options (unique, partial, sparse, TTL, wildcard, hidden) to make an index do exactly the job you need.

## ===== Summary =====
| Task | Command |
|---|---|
| Create | `db.c.createIndex({ f: 1 }, { options })` |
| List | `db.c.getIndexes()` |
| Drop one / many | `db.c.dropIndex("name")` / `db.c.dropIndexes()` |
| Check a query | `.explain("executionStats")` → `COLLSCAN` vs `IXSCAN`, `totalDocsExamined` |
| Array field | multikey (automatic) |
| Word search | `"text"` index + `$text` |
| Location | `"2dsphere"` + `$near` / `$geoWithin` |
| Sharding spread | `"hashed"` |
| Unknown fields | `"$**"` wildcard |

### One line to remember
Indexes trade disk space and write speed for fast reads; create them for the queries you really run, check them with `explain()`, and remove the ones nobody uses.

### Practice questions
1. A query `find({ city: "Pune" }).sort({ joined: -1 })` shows `["FETCH","SORT","IXSCAN"]` with an index on `{ joined: -1, city: 1 }`. Which index would remove the `SORT` stage, and why?

<details><summary>Answer</summary>

`{ city: 1, joined: -1 }`. By the **ESR** rule the equality field (`city`) must come first. Inside one city, the index entries are then already ordered by `joined`, so no in-memory sort is needed. With `{ joined: -1, city: 1 }` MongoDB must either scan in `joined` order and filter by city, or find the city entries and sort them.
</details>

2. Why does `db.c.createIndex({ tags: 1, sizes: 1 })` succeed, but inserting `{ tags: ["a"], sizes: ["S", "M"] }` fail?

<details><summary>Answer</summary>

A compound multikey index may have **only one array field per document**. Creating the index is fine, but a document where **both** `tags` and `sizes` are arrays would create "parallel arrays", so MongoDB rejects it with `cannot index parallel arrays`.
</details>

3. You want usernames to be unique, but many old accounts have no username at all. A plain unique index fails. What are two fixes?

<details><summary>Answer</summary>

A plain unique index treats a missing field as `null`, so only one document without a username is allowed. Fixes: (1) `createIndex({ username: 1 }, { unique: true, sparse: true })`, or better (2) `createIndex({ username: 1 }, { unique: true, partialFilterExpression: { username: { $exists: true } } })`. Both leave documents without the field out of the index.
</details>

4. What do `totalKeysExamined: 20, totalDocsExamined: 0, nReturned: 20` tell you about a query?

<details><summary>Answer</summary>

The query was **covered**: MongoDB read 20 index entries and answered **from the index alone**, without reading any document. The plan shows `PROJECTION_COVERED` over `IXSCAN`. This happens when the filter and the returned fields are all in the index and `_id` is excluded from the projection.
</details>
