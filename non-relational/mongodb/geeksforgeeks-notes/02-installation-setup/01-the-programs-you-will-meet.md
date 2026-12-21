# The programs you will meet (my addition)
> Part of **Installation and Setup** (GeeksforGeeks MongoDB tutorial, section 2). Notes are in my own words.

Before installing, know the names. People often mix them up.

| Program | What it is | Do I need it? |
|---|---|---|
| **`mongod`** | the **database server** (daemon). It stores the data and answers queries. | yes |
| **`mongosh`** | the **MongoDB Shell**, a JavaScript command line to talk to the server | yes |
| `mongo` | the **old shell**. Deprecated in 5.0 and **removed in 6.0** | no — use `mongosh` |
| `mongos` | the **router** for sharded clusters | only for sharding |
| **Compass** | the official **GUI** (graphical tool) | nice to have |
| **Database Tools** | `mongodump`, `mongorestore`, `mongoimport`, `mongoexport`, `bsondump`, ... | for backup / import |

```
  You  --types-->  mongosh / Compass / your app (driver)
                          |
                          |  mongodb://127.0.0.1:27017   (default port 27017)
                          v
                     mongod (server)  ---- writes ---->  data folder (dbPath)
                                      ---- logs  ---->  log file
```

Since MongoDB 6.0, `mongosh` and the database tools are **separate downloads** from the server. On Windows the server installer offers to install `mongosh`, and with Homebrew you get them as dependencies. (my addition)

---
[Section overview](README.md) · [Quick view](notes.md) | [Install MongoDB on Windows](02-install-mongodb-on-windows.md) →
