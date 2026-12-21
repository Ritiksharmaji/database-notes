# MongoDB Compass
> Part of **MongoDB Tools and Interfaces** (GeeksforGeeks MongoDB tutorial, section 4). Notes are in my own words.

**MongoDB Compass** is the official **graphical user interface (GUI)** for MongoDB. You work with your data **visually**, which makes management easier and developers faster.

What you can do with it:
- **Explore and manage** databases, schemas, collections and documents.
- **Build and run queries** visually, without writing all the code by hand.
- **Visualise data patterns** with charts and graphs.
- **Monitor** database performance in real time.
- **Apply validation rules** to keep data correct.
- Good for **beginners** and **experienced** developers alike.

## Features of Compass
1. **Visual representation** — see schemas, collections and documents as forms/tables instead of raw text.
2. **Query builder** — make complex queries by **point-and-click** (and see the generated query).
3. **Data exploration** — **filter**, **sort**, **project** and **aggregate** data.
4. **Index management** — **create**, **view** and **analyse** indexes (size, how often used) to improve performance.
5. **Data visualisation** — charts, graphs and histograms of field values (the **Schema** tab).
6. **Real-time performance monitoring** — live view of operations, to find and fix slow spots.
7. **Document validation** — define and enforce **validation rules** for a collection.

Modern Compass also has (my addition): an **aggregation pipeline builder** with a preview after every stage, **Explain Plan** for queries, **import/export** of JSON/CSV, a built-in **mongosh** tab at the bottom, and optional **natural-language** query help.

## System requirements
**1. Operating system**
- **Windows 7 (64-bit)** or newer (current versions need Windows 10+ — my addition)
- **macOS 10.12 (Sierra)** or newer (current versions need a much newer macOS — my addition)
- A **modern Linux** distribution (Ubuntu, Debian, RHEL, Fedora...)

**2. Hardware**
- **RAM:** at least **4 GB**
- **Disk:** at least **1 GB** free
- **Screen:** at least **1280 × 800**

## Installing Compass
1. **Visit the MongoDB website** — open the **Compass download** page.
2. **Choose your platform** — Windows, macOS or Linux.
3. **Download** — click the download button for your platform's installer.
4. **Run the installer** — open the file and follow the on-screen steps.
5. **Launch Compass** — from the applications menu, Start menu or desktop shortcut.
6. **Connect to MongoDB** — enter the host name, port and credentials (if needed), or a connection string, then click **Connect**.
7. **Start using it** — explore databases, collections and documents; query, manage indexes, visualise data.

(Platform-specific notes, for example Windows, are in section 2 of these notes. On a Mac with Homebrew: `brew install --cask mongodb-compass` — my addition, not run here because Compass is not installed on my Mac.)

## Getting started with Compass
1. **Launch Compass** — from the applications menu or desktop shortcut.
2. **Choose the connection type** — **MongoDB Atlas**, a **local** MongoDB, or paste a **connection string**.
3. **Connect** — fill in host, port and credentials (or the string) and click **Connect**.
4. **Check the connection** — your databases and collections appear in the **left sidebar**.
5. **Explore** — click a database, then a collection, to browse its documents.
6. **Query data** — use the query bar (**Filter**, **Project**, **Sort**, **Limit**) to find documents.
7. **Manage indexes** — the **Indexes** tab: create, drop and inspect indexes.
8. **Visualise data** — the **Schema** tab (older versions: "Charts") shows field types and value distributions.
9. **Document validation** (optional) — the **Validation** tab: write rules that new documents must follow.
10. **Customise preferences** (optional) — theme, behaviour and connection settings.

```
 +---------------------------- MongoDB Compass ----------------------------------+
 | localhost:27017              | college.students                                |
 | ▾ college                    | [Documents] [Aggregations] [Schema] [Indexes]   |
 |     students    <- selected  | [Validation]                                    |
 |     courses                  | Filter  { marks: { $gte: 80 } }                 |
 | ▸ admin                      | Project { name: 1, _id: 0 }  Sort { marks: -1 } |
 | ▸ config                     | ----------------------------------------------- |
 | ▸ local                      |  name: "Neha"                                    |
 |                              |  name: "Asha"                                    |
 | >_ MONGOSH  (shell tab)      |                                                 |
 +-------------------------------------------------------------------------------+
```

What you type in Compass's query bar is the **same filter object** that `find()` takes in mongosh. This script does exactly what the picture shows (my addition):

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  marks: 82 },
  { _id: 2, name: "Ravi",  marks: 74 },
  { _id: 3, name: "Neha",  marks: 91 }
]);

// Compass: Filter { marks: { $gte: 80 } }  Project { name: 1, _id: 0 }  Sort { marks: -1 }
printjson(db.students.find({ marks: { $gte: 80 } }, { name: 1, _id: 0 }).sort({ marks: -1 }).toArray());
// result: [ { name: 'Neha' }, { name: 'Asha' } ]
```

The **Validation** tab writes a `$jsonSchema` validator; the same rule in mongosh (my addition):

```javascript
db.students.drop();
db.createCollection("students");
db.runCommand({ collMod: "students", validator: { $jsonSchema: {
  required: ["name", "marks"],
  properties: { marks: { bsonType: ["int", "double"], minimum: 0, maximum: 100 } }
} } });

try {
  db.students.insertOne({ name: "Karan", marks: 120 });
} catch (e) {
  print(e.code, e.errmsg);
}
// result: 121 Document failed validation
```

## Advantages of Compass
- **Easy to use** — people of every skill level can manage a database.
- **More productive** — common tasks are a few clicks.
- **Insights** — the built-in visual tools help you understand the data and decide.
- **Performance tuning** — live monitoring, explain plans and index management.
- **Data integrity** — collection-level **validation rules** keep data clean.

## Compass vs mongosh (my addition)
| | Compass (GUI) | mongosh (CLI) |
|---|---|---|
| Best for | exploring, learning, one-off checks, building pipelines visually | scripting, automation, repeatable tasks, servers without a screen |
| Learning curve | low | medium (JavaScript syntax) |
| Repeatable? | no (clicks) | yes (save `.js` files) |
| Works over SSH on a server | no | yes |

One line to remember: **Compass = see and click your data (documents, schema, indexes, validation, pipelines); its query bar takes the same filter objects as `find()`.**

---
← [MongoDB Atlas](01-mongodb-atlas.md) | [Section overview](README.md) · [Quick view](notes.md) | [MongoDB Shell (mongosh)](03-mongodb-shell.md) →
