# Indexing

GeeksforGeeks MongoDB tutorial — section 08. Notes are in my own words.

An **index** is a small, **sorted** data structure that stores the values of one or more fields, each with a pointer to its document. With an index, MongoDB can **jump** to the matching documents instead of reading **every** document in the collection.

What this section covers:

| Topic | Main idea |
|---|---|
| How an index helps (explain) | `COLLSCAN` vs `IXSCAN`, `totalDocsExamined` |
| `createIndex()` | create an index, with options |
| `getIndexes()` | list the indexes of a collection |
| `dropIndex()` | remove one index (and `dropIndexes()`) |
| Index types | single field, compound, multikey, geospatial, text, hashed, wildcard |
| Single field indexes | one field, embedded fields, properties |
| Compound indexes | several fields, prefixes, sorting |
| Multikey indexes | indexes on arrays |
| Text indexes | full-text search, weights, wildcard text |
| Index rules and special indexes (my addition) | ESR rule, partial, unique, TTL, sparse, wildcard, hidden |

## Topics

- [x] What an Index Is → [`01-what-an-index-is.md`](01-what-an-index-is.md)
- [x] Seeing the Difference with explain() → [`02-seeing-the-difference-with-explain.md`](02-seeing-the-difference-with-explain.md)
- [x] createIndex() Method → [`03-createindex-method.md`](03-createindex-method.md)
- [x] getIndexes() Method → [`04-getindexes-method.md`](04-getindexes-method.md)
- [x] dropIndex() Method → [`05-dropindex-method.md`](05-dropindex-method.md)
- [x] Types of Indexes → [`06-types-of-indexes.md`](06-types-of-indexes.md)
- [x] Single Field Indexes → [`07-single-field-indexes.md`](07-single-field-indexes.md)
- [x] Compound Indexes → [`08-compound-indexes.md`](08-compound-indexes.md)
- [x] Multikey Indexes → [`09-multikey-indexes.md`](09-multikey-indexes.md)
- [x] Text Indexes → [`10-text-indexes.md`](10-text-indexes.md)
- [x] Index Rules and Special Indexes (my addition) → [`11-index-rules-and-special-indexes.md`](11-index-rules-and-special-indexes.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
