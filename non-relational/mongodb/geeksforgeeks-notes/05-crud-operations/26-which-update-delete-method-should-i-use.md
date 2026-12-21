# Which update/delete method should I use? (my addition)
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

| You want to... | Method | Returns |
|---|---|---|
| change some fields of one doc | `updateOne()` | counts |
| change some fields of all matches | `updateMany()` | counts |
| swap the whole document | `replaceOne()` | counts |
| change one doc **and** see it | `findOneAndUpdate()` | the document |
| swap one doc **and** see it | `findOneAndReplace()` | the document |
| delete one doc | `deleteOne()` | `deletedCount` |
| delete all matches | `deleteMany()` | `deletedCount` |
| delete one doc **and** keep its data | `findOneAndDelete()` | the document |
| any of the above, old all-in-one | `findAndModify()` | the document |
| remove the collection itself | `drop()` | `true` |
| remove the whole database | `db.dropDatabase()` | `{ ok, dropped }` |

---
← [findOneAndDelete() Method](25-findoneanddelete-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL ↔ MongoDB CRUD mapping (my addition)](27-sql-mongodb-crud-mapping.md) →
