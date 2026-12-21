# Text Indexes
> Part of **Indexing** (GeeksforGeeks MongoDB tutorial, section 8). Notes are in my own words.

A **text index** makes **full-text search** on string content fast.
- Built for **word search** in text fields.
- Finds **words and phrases** inside strings.
- Faster search on **large** amounts of text.
- Good for **unstructured** or semi-structured text (posts, descriptions, reviews).

How it works (my addition): the text is split into **words**, common **stop words** ("the", "is", "a") are removed, and words are reduced to their **stem** ("learning" → "learn"), using the index language. So a search for "learn" also finds "learning".

## Create a text index
Mark one or more string fields as `"text"`. A text index can cover **several fields**, and can be **compound** with normal fields.

```javascript
// no-run
db.collectionName.createIndex({ field: "text" })
```

## Example: create and search
```javascript
db.posts.drop();
db.posts.insertMany([
  { _id: 1, title: "Learning MongoDB step by step", tags: ["database", "nosql"] },
  { _id: 2, title: "Why I like PostgreSQL",         tags: ["database", "sql"] },
  { _id: 3, title: "MongoDB indexes explained",     tags: ["mongodb", "performance"] }
]);

print(db.posts.createIndex({ title: "text" }));
// result: title_text

printjson(db.posts.find({ $text: { $search: "mongodb" } }, { _id: 1 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 3 } ]

// several words = OR: documents with "mongodb" OR "postgresql"
printjson(db.posts.find({ $text: { $search: "mongodb postgresql" } }, { _id: 1 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 2 }, { _id: 3 } ]

// stemming: "learn" finds "Learning"
printjson(db.posts.find({ $text: { $search: "learn" } }, { _id: 1 }).toArray());
// result: [ { _id: 1 } ]
```

What these show:
- A document matches if the search word appears in **any text-indexed field** (here only `title` is indexed, so `tags` are **not** searched).
- **Variations** of a word match thanks to stemming.
- Several words are combined with **OR**.
- Only documents matched **through the text index** are returned; `$text` needs a text index, otherwise you get an error (my addition).

## Relevance score (my addition)
Each match gets a **score**. Read it with `{ $meta: "textScore" }` and sort by it to get the **best matches first**.

```javascript
db.posts.drop();
db.posts.insertMany([
  { _id: 1, title: "MongoDB tips" },
  { _id: 2, title: "MongoDB MongoDB everywhere" },
  { _id: 3, title: "Cooking tips" }
]);
db.posts.createIndex({ title: "text" });

printjson(db.posts.find(
  { $text: { $search: "mongodb" } },
  { _id: 1, score: { $meta: "textScore" } }
).sort({ score: { $meta: "textScore" } }).toArray().map(d => d._id));
// result: [ 2, 1 ]
```

Document 2 uses the word twice, so it scores higher.

## Drop a text index
Drop it like any index, by **name**. Find the name first with `getIndexes()`.

```javascript
// no-run
db.collection.dropIndex("<text index name>")
```

```javascript
db.posts.drop();
db.posts.insertMany([ { _id: 1, title: "Learning MongoDB" } ]);
db.posts.createIndex({ title: "text" });

// Step 1: find the name
printjson(db.posts.getIndexes().map(i => i.name));
// result: [ '_id_', 'title_text' ]
// Step 2: drop it
printjson(db.posts.dropIndex("title_text"));
// result: { nIndexesWas: 2, ok: 1 }
```

You **must** drop it by name: the key pattern stored for a text index is the internal `{ _fts: "text", _ftsx: 1 }`, not `{ title: "text" }`. (my addition)

## Field weights
**Weights** decide how much each field adds to the score. A match in a field with a **bigger weight** counts **more**.
- Weights change the **relevance score**.
- MongoDB multiplies the matches in a field by that field's weight.
- The default weight is **1**. Set weights in `createIndex()`.

Example: `title` weight 10, `tags` weight 5 → a match in the title counts **twice** as much as a match in the tags.

```javascript
db.posts.drop();
db.posts.insertMany([
  { _id: 1, title: "Intro to databases", tags: ["mongodb"] },     // word only in tags
  { _id: 2, title: "MongoDB for beginners", tags: ["basics"] }    // word in title
]);

db.posts.createIndex(
  { title: "text", tags: "text" },
  { weights: { title: 10, tags: 5 }, name: "TextIndex" }
);
printjson(db.posts.find(
  { $text: { $search: "mongodb" } },
  { _id: 1, score: { $meta: "textScore" } }
).sort({ score: { $meta: "textScore" } }).toArray().map(d => d._id));
// result: [ 2, 1 ]
printjson(db.posts.getIndexes().find(i => i.name === "TextIndex").weights);
// result: { tags: 5, title: 10 }
```

## Wildcard text index
`{ "$**": "text" }` puts **every string field** of every document into the text index.
- All string fields are indexed, including ones you add later.
- Good when the fields are **unknown** or change often.
- Useful for **ad-hoc** search over unstructured data.
- Can be part of a **compound** index.

```javascript
db.posts.drop();
db.posts.insertMany([
  { _id: 1, title: "Hello",  body: "Notes about replication" },
  { _id: 2, title: "Shards", extra: { note: "replication and sharding" } },
  { _id: 3, title: "Misc",   body: "Nothing here" }
]);

print(db.posts.createIndex({ "$**": "text" }));
// result: $**_text
printjson(db.posts.find({ $text: { $search: "replication" } }, { _id: 1 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 2 } ]
printjson(db.posts.getIndexes().map(i => i.name));
// result: [ '_id_', '$**_text' ]
```

The word was found in `body` and in the nested `extra.note` without naming either field.

## Limitations
| Limitation | Detail |
|---|---|
| **One text index per collection** | a second one is rejected (put all fields in one index instead) |
| **`hint()` cannot be used** | a `$text` query always uses the text index; combining with `hint()` is an error |
| **Sorting** | results are usually sorted by **`textScore`**, not by normal fields |
| **Compound restrictions** | a compound text index can **not** include multikey or geospatial keys |

The real errors on MongoDB 9.0:

```javascript
db.posts.drop();
db.posts.insertMany([ { _id: 1, title: "x", body: "y" } ]);
db.posts.createIndex({ title: "text" });

try { db.posts.createIndex({ body: "text" }); }          // a second text index
catch (e) { print(e.codeName); }
// result: IndexOptionsConflict

try { db.posts.find({ $text: { $search: "x" } }).hint({ _id: 1 }).toArray(); }
catch (e) { print(e.message); }
// result: text and hint not allowed in same query
```

## Important points
- Text indexes give **fast full-text search** on stored text.
- Create them with `createIndex()` and the value `"text"`.
- **Weights** control relevance.
- Can cover **several fields** and be combined with other keys.
- Remove them with `dropIndex()` and the **index name**.
- (my addition) For advanced search (fuzzy matching, autocomplete, facets), MongoDB **Atlas Search** / `$search` is the modern option; `$text` is the built-in, simpler one.

## SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `CREATE INDEX ON posts USING GIN (to_tsvector('english', title));` | `db.posts.createIndex({ title: "text" })` |
| `WHERE to_tsvector(title) @@ to_tsquery('mongodb')` | `find({ $text: { $search: "mongodb" } })` |
| `ts_rank(...)` | `{ $meta: "textScore" }` |
| `setweight(..., 'A')` | `weights: { title: 10 }` |

## One line to remember
One text index per collection, created with `"text"` (or `"$**": "text"`), searched with `$text`, ranked with `textScore`, dropped by name.

---
← [Multikey Indexes](09-multikey-indexes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Index Rules and Special Indexes (my addition)](11-index-rules-and-special-indexes.md) →
