# MongoDB Tools and Interfaces — quick view
> Source topics: GeeksforGeeks MongoDB tutorial, section 4. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with step-by-step guides and runnable mongosh examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [MongoDB Atlas](01-mongodb-atlas.md) | MongoDB run for you in the cloud; you need a cluster, a database user, an allowed IP and the connection string. |
| 02 | [MongoDB Compass](02-mongodb-compass.md) | The official GUI: see documents and schema, build queries, manage indexes and validation by clicking. |
| 03 | [MongoDB Shell (mongosh)](03-mongodb-shell.md) | A JavaScript REPL: connect with a string, move around with `show` / `use`, then CRUD, `aggregate()`, `createIndex()`. |

```
   app (driver) --+
   mongosh (CLI) -+-->  MongoDB server: local (Community) or cloud (Atlas)
   Compass (GUI) -+     same connection string: mongodb://...  or  mongodb+srv://...
```

## Syntax cheat sheet (mongosh)

```javascript
// no-run  (templates)
// connect (terminal):  mongosh
//                      mongosh "mongodb://127.0.0.1:27017/college"
//                      mongosh "mongodb://localhost:27018/?replicaSet=rs0"
//                      mongosh "mongodb+srv://<cluster-host>/" --apiVersion 1 --username <username>
help
show dbs                      // script form: db.adminCommand({ listDatabases: 1 })
use college                   // script form: db = db.getSiblingDB("college")
show collections              // script form: db.getCollectionNames()
db.students.insertOne({ name: "Asha", age: 25 })
db.students.find({ age: { $lt: 25 } }).sort({ age: 1 })   // same as Compass Filter + Sort
db.students.updateOne({ name: "Asha" }, { $set: { age: 26 } })   // first match only
db.students.updateMany({ age: { $lt: 18 } }, { $set: { minor: true } })  // all matches
db.students.deleteOne({ name: "Asha" })
db.students.createIndex({ name: 1 })
db.orders.aggregate([
  { $match: { status: "completed" } },
  { $group: { _id: "$customer_id", total: { $sum: "$amount" } } }
])
db.students.countDocuments(); db.students.stats(); db.getName()
```

| Connection string part | Meaning |
|---|---|
| `mongodb+srv://` | find the cluster's hosts via **DNS SRV** records |
| `<username>:<password>@` | the **database user**; URL-encode special characters |
| `?retryWrites=true` | retry a write once after a failover |
| `&w=majority` | wait until most nodes have the write |
| `--apiVersion 1` | use **Stable API** v1, so commands keep working after upgrades |
| `--username` alone | mongosh **asks** for the password (not saved in shell history) |

## Which tool when

| Need | Tool |
|---|---|
| no servers to install, patch or back up | **Atlas** |
| full control and customisation | self-managed **Community / Enterprise** |
| explore data, learn, one-off checks, build pipelines visually | **Compass** |
| scripts, automation, repeatable tasks, servers over SSH | **mongosh** |
| app code | a **driver** with the same connection string |

| Point | Self-managed | Atlas |
|---|---|---|
| Who does the work | you: install, upgrade, patch | automated setup, scaling, patching, backups |
| Monitoring | extra tools (Ops Manager, third-party) | built-in dashboards and alerts |
| Backups | you set them up | automated, point-in-time recovery (paid tiers) |
| Cost | Community free, Enterprise licensed | pay as you go, **M0 free** |

## Traps to remember

- **Atlas connection times out** with a correct password → your IP is **not in the access list**. Atlas blocks every IP by default.
- **`0.0.0.0/0`** lets anyone on the internet try to log in; avoid it for production.
- **The database user is not your Atlas website login;** keep its password in a password manager, never in Git.
- **`updateOne` / `deleteOne` touch only the first match;** SQL `UPDATE` / `DELETE ... WHERE` touch every match, like `updateMany` / `deleteMany`.
- **`show dbs` / `use` work only interactively;** in a script use `db.adminCommand(...)` and `db.getSiblingDB(...)`.
- **Compass clicks are not repeatable;** save mongosh `.js` scripts for anything you will run again.

### One line to remember
**Atlas runs MongoDB for you in the cloud, Compass lets you see and click your data, and mongosh lets you script it — all three connect with the same connection string and speak the same query language.**

**Practice question 1:** Your app cannot connect to a new Atlas cluster: the connection just times out. The password is correct. What is the most likely cause?
<details><summary>Answer</summary>

Your current IP address is **not in the IP access list** (Network Access). Atlas drops connections from unknown IPs before checking the password. Add your current IP (or your server's IP) and try again.
</details>

**Practice question 2:** In Compass you typed Filter `{ age: { $lt: 25 } }` and Sort `{ age: 1 }`. Write the same query in mongosh.
<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertMany([{ _id: 1, name: "Asha", age: 25 }, { _id: 2, name: "Ravi", age: 23 }, { _id: 3, name: "Neha", age: 21 }]);
printjson(db.students.find({ age: { $lt: 25 } }).sort({ age: 1 }).toArray());
// result: [ { _id: 3, name: 'Neha', age: 21 }, { _id: 2, name: 'Ravi', age: 23 } ]
```
</details>

**Practice question 3:** What is the difference between `updateOne()` and `updateMany()`, and which one matches SQL's `UPDATE ... WHERE` behaviour?
<details><summary>Answer</summary>

`updateOne()` changes only the **first** matching document; `updateMany()` changes **all** matching documents. SQL `UPDATE ... WHERE` changes every matching row, so it matches **`updateMany()`**.
</details>

**Practice question 4:** Name two things Atlas does for you that you must do yourself with a self-managed Community server.
<details><summary>Answer</summary>

Any two of: installing and upgrading/patching the server, setting up **replica sets**, **automated backups** with point-in-time restore, **monitoring** dashboards and alerts, **scaling** (auto-scaling), and configuring **encryption/network security**.
</details>
