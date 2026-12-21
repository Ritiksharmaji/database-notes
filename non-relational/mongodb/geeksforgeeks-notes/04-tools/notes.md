# MongoDB Tools and Interfaces
> Source topics: GeeksforGeeks MongoDB tutorial, section 4. Notes are in my own words.

You can talk to MongoDB in three main ways: a **cloud service** that runs it for you (**Atlas**), a **graphical tool** (**Compass**), and a **command-line shell** (**mongosh**). This section covers all three.

| Topic | What you learn |
|---|---|
| MongoDB Atlas | what it is, features, account + cluster, database user, IP access list, connecting, MongoDB vs Atlas |
| MongoDB Compass | features, system requirements, install, getting started (10 steps), advantages |
| MongoDB Shell (mongosh) | features, getting started, connecting, basic and advanced commands |

```
                         +----------------------+
   Your app (driver) --> |                      |
   mongosh (CLI)  -----> |  MongoDB server      |   running on your laptop (Community)
   Compass (GUI)  -----> |  (mongod / cluster)  |   or in the cloud (Atlas)
                         +----------------------+
       all three use the same connection string: mongodb://...  or  mongodb+srv://...
```

**How to read the examples.** Every ```javascript block is a mongosh script: it drops its own collections, inserts its own data and prints results with `printjson()` / `print()`. The `// result:` lines show what mongosh printed; I write documents on one line, while `printjson()` spreads them over several lines (same values). Atlas steps are descriptive; I did not create an Atlas account for these notes. (my addition)

## ===== MongoDB Atlas =====
**MongoDB Atlas** is MongoDB as a **fully managed cloud database service**. It **automates** deployment, scaling, backups and security, and runs on **AWS**, **Google Cloud** and **Azure**. It gives **high availability** (every cluster is a replica set) and **low latency** (you pick a region near your users).

Key features:
- **Global clusters** — deploy in many regions; data can live close to users (and in a required country).
- **Advanced security** — **encryption** (at rest and in transit), **access control** (database users, roles), network isolation.
- **Automated backups and recovery** — scheduled snapshots and restore.
- **Real-time performance monitoring** — charts of operations, connections, slow queries, plus index suggestions.
- **Easy integration** — connect from **Compass**, the **Shell** and every **driver** with one connection string.

```
              MongoDB Atlas (managed by MongoDB)
  +----------------------------------------------------------+
  | Organization                                             |
  |  └── Project  (Database Access, Network Access, alerts)  |
  |        └── Cluster0  (M0 free / M10+ paid)               |
  |              replica set on AWS / GCP / Azure            |
  |              +---------+  +-----------+  +-----------+   |
  |              | PRIMARY |->| SECONDARY |->| SECONDARY |   |
  |              +---------+  +-----------+  +-----------+   |
  +----------------------------------------------------------+
        ^ allowed IPs only (IP access list) + database user/password
        |
   mongosh / Compass / your app
```

### 1. Getting started
#### Step 1: Create an Atlas account
1. Open the **MongoDB Atlas** website.
2. Register with an **email**, a **Google** account or a **GitHub** account.

#### Step 2: Create a new cluster
1. Choose a **cloud provider**: **AWS**, **Google Cloud** or **Azure**, and a region.
2. Choose the tier:
   - **M0 (free)** — for learning and practice (512 MB storage, shared resources).
   - **Paid tiers** (Flex / M10 and above) — for production. (tier names are my addition)

### 2. Set up a database user
The **database user** is the username/password your apps and tools log in with. (It is **not** the same as your Atlas website login. — my addition)

#### Step 1: Open Database Access
1. In the left menu, under **Security**, click **Database Access**.
2. Click **Add New Database User** (top right).

#### Step 2: Configure the user
1. Enter a **username** and a **password** (Atlas can auto-generate a strong one).
2. Scroll to **Database User Privileges**.
3. Pick a **role**: for example **Read and write to any database**, or **Only read any database**. You can also make the user **temporary** (deleted automatically after 6 hours, 1 day or 1 week).
4. Click **Add User**.

**Note:** keep the username and password somewhere safe (a password manager). You need them to connect **Compass**, **mongosh** or your **application**. Never commit them to Git (my addition).

### 3. Configure the IP access list (whitelisting)
Atlas blocks every connection by default. You must allow the IP addresses that may connect.

#### Step 1: Open Network Access
1. In the left menu, under **Security**, click **Network Access**.
2. Click **Add IP Address**.

#### Step 2: Add an entry
1. Click **Add Current IP Address** to allow **your own** IP.
2. Or choose **Allow Access from Anywhere** (`0.0.0.0/0`). This is **not recommended for production** — anyone on the internet can try to log in.
3. Optionally make the entry **temporary** (expires after a few hours, a day or a week) — handy for a café or a friend's network.
4. Click **Confirm**. The entry is added to the access list.

```
  Request from 49.36.x.x  ──>  [ IP access list ]  ──yes──>  [ user + password ]  ──ok──>  cluster
                                     │ no                            │ wrong
                                     v                               v
                                 timeout / refused              auth failed
```

### 4. Connect to Atlas
#### Step 1: Open your cluster
1. In the left menu, under **Database**, click **Clusters**.
2. Click **Connect** on your cluster. Atlas shows all connection methods.

#### Step 2: Choose a connection method
- **Drivers** ("Connect your application") — copy a connection string for **Node.js, Python, Java**, etc.
- **Compass** — copy the string into the GUI.
- **Shell** — Atlas gives you a ready `mongosh` command.

The shapes of what Atlas gives you (placeholders, not real values):

```bash
# no-run (shell command shape from the Connect dialog)
mongosh "mongodb+srv://cluster0.abcde.mongodb.net/" --apiVersion 1 --username <username>
```

```javascript
// no-run
// Node.js application — keep the URI in an environment variable (my addition)
const { MongoClient } = require("mongodb");
const client = new MongoClient(process.env.MONGODB_URI);
// MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.abcde.mongodb.net/?retryWrites=true&w=majority
```

What the `mongodb+srv://` string means (my addition):

| Part | Meaning |
|---|---|
| `mongodb+srv://` | look up the cluster's hosts through **DNS SRV** records, so you do not list every node |
| `<username>:<password>@` | the **database user** (special characters in the password must be URL-encoded) |
| `cluster0.abcde.mongodb.net` | your cluster's host name |
| `?retryWrites=true` | retry a write once if a failover happens |
| `&w=majority` | default **write concern**: wait until most nodes have the write |

### 5. MongoDB (self-managed) vs MongoDB Atlas
| Point | MongoDB Community / Enterprise | MongoDB Atlas |
|---|---|---|
| What it is | database software you **run yourself** | a **fully managed** cloud database **service** |
| Where it runs | your laptop, your servers, or cloud VMs you manage | on **AWS, GCP or Azure**, managed by MongoDB |
| Who does the work | **you**: install, configure, upgrade, patch, maintain | **automated** setup, scaling, patching, backups |
| Scaling | by hand (add servers, configure shards) | a few clicks or **auto-scaling**, depending on tier |
| Monitoring | needs extra tools (Ops Manager or third-party) | **built-in** dashboards and alerts |
| Backups | you set them up | automated, continuous, with **point-in-time recovery** (paid tiers) |
| Security | you configure auth, TLS, encryption, firewall | built in: encryption, network isolation, access control |
| Cost | Community **free**; Enterprise needs a **licence** | **pay as you go** (M0 free tier) |
| Best for | people who need **full control** and customisation | teams who want a **scalable managed** cloud database |

The same queries work on both. Only the **connection string** changes. (my addition)

One line to remember: **Atlas = MongoDB run for you in the cloud; to connect you need a cluster, a database user, an allowed IP and the connection string.**

## ===== MongoDB Compass =====
**MongoDB Compass** is the official **graphical user interface (GUI)** for MongoDB. You work with your data **visually**, which makes management easier and developers faster.

What you can do with it:
- **Explore and manage** databases, schemas, collections and documents.
- **Build and run queries** visually, without writing all the code by hand.
- **Visualise data patterns** with charts and graphs.
- **Monitor** database performance in real time.
- **Apply validation rules** to keep data correct.
- Good for **beginners** and **experienced** developers alike.

### Features of Compass
1. **Visual representation** — see schemas, collections and documents as forms/tables instead of raw text.
2. **Query builder** — make complex queries by **point-and-click** (and see the generated query).
3. **Data exploration** — **filter**, **sort**, **project** and **aggregate** data.
4. **Index management** — **create**, **view** and **analyse** indexes (size, how often used) to improve performance.
5. **Data visualisation** — charts, graphs and histograms of field values (the **Schema** tab).
6. **Real-time performance monitoring** — live view of operations, to find and fix slow spots.
7. **Document validation** — define and enforce **validation rules** for a collection.

Modern Compass also has (my addition): an **aggregation pipeline builder** with a preview after every stage, **Explain Plan** for queries, **import/export** of JSON/CSV, a built-in **mongosh** tab at the bottom, and optional **natural-language** query help.

### System requirements
**1. Operating system**
- **Windows 7 (64-bit)** or newer (current versions need Windows 10+ — my addition)
- **macOS 10.12 (Sierra)** or newer (current versions need a much newer macOS — my addition)
- A **modern Linux** distribution (Ubuntu, Debian, RHEL, Fedora...)

**2. Hardware**
- **RAM:** at least **4 GB**
- **Disk:** at least **1 GB** free
- **Screen:** at least **1280 × 800**

### Installing Compass
1. **Visit the MongoDB website** — open the **Compass download** page.
2. **Choose your platform** — Windows, macOS or Linux.
3. **Download** — click the download button for your platform's installer.
4. **Run the installer** — open the file and follow the on-screen steps.
5. **Launch Compass** — from the applications menu, Start menu or desktop shortcut.
6. **Connect to MongoDB** — enter the host name, port and credentials (if needed), or a connection string, then click **Connect**.
7. **Start using it** — explore databases, collections and documents; query, manage indexes, visualise data.

(Platform-specific notes, for example Windows, are in section 2 of these notes. On a Mac with Homebrew: `brew install --cask mongodb-compass` — my addition, not run here because Compass is not installed on my Mac.)

### Getting started with Compass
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

### Advantages of Compass
- **Easy to use** — people of every skill level can manage a database.
- **More productive** — common tasks are a few clicks.
- **Insights** — the built-in visual tools help you understand the data and decide.
- **Performance tuning** — live monitoring, explain plans and index management.
- **Data integrity** — collection-level **validation rules** keep data clean.

### Compass vs mongosh (my addition)
| | Compass (GUI) | mongosh (CLI) |
|---|---|---|
| Best for | exploring, learning, one-off checks, building pipelines visually | scripting, automation, repeatable tasks, servers without a screen |
| Learning curve | low | medium (JavaScript syntax) |
| Repeatable? | no (clicks) | yes (save `.js` files) |
| Works over SSH on a server | no | yes |

One line to remember: **Compass = see and click your data (documents, schema, indexes, validation, pipelines); its query bar takes the same filter objects as `find()`.**

## ===== MongoDB Shell (mongosh) =====
**mongosh** is MongoDB's **interactive, JavaScript-based command-line tool**. You use it to:
- do **CRUD** operations (create, read, update, delete),
- run **queries** written in JavaScript syntax,
- run **aggregation** queries to analyse data,
- work with **large data sets**,
- talk to the database **in real time** and see answers at once.

### 1. The shell as an interface
- mongosh is a **direct line** between you and the database.
- It makes it easy to **create and drop databases**, **insert and change documents**, run **complex queries** and **manage collections**.
- Because it uses **JavaScript**, you can use variables, loops and functions.
- You get **immediate feedback** and a **command history** (arrow keys), which helps both beginners and advanced users.

### 2. Features of mongosh
- **Interactive environment** — every command runs immediately; great for learning and testing.
- **JavaScript-based** — the full power of JavaScript to process data and build queries.
- **CRUD support** — `insertOne/Many`, `find`, `updateOne/Many`, `deleteOne/Many`, and more.
- **Aggregation framework** — run pipelines for advanced data processing.
- **Cross-platform** — Windows, macOS and Linux.
- Extras over the old `mongo` shell (my addition): **syntax highlighting**, **autocomplete** (Tab), clearer errors, `.mongoshrc.js` startup file, and it can `load()` script files and `require()` npm packages.

### 3. Getting started
1. **Install** — download the **MongoDB Shell** from the official website and follow the guide for your OS (Homebrew: `brew install mongosh`).
2. **Launch** — open a terminal (or Command Prompt) and type `mongosh`. With no arguments it connects to `mongodb://127.0.0.1:27017`.
3. **Get help** — type `help` to list the commands with a short description of each.

```javascript
// no-run
// interactive shell
help                  // general help
db.help()             // methods on the database object
db.students.help()    // methods on a collection
exit                  // leave the shell (or Ctrl+D)
```

Two ways to run mongosh without typing interactively (my addition) — this is how every example in these notes was tested:

```bash
mongosh --quiet "mongodb://127.0.0.1:27017/nosqlnotes_tmp_demo" --eval 'print(db.getName())'
# nosqlnotes_tmp_demo

mongosh --quiet "mongodb://127.0.0.1:27017/nosqlnotes_tmp_demo" myscript.js   # run a script file
```

### 4. Connecting with a connection string
To connect to anything other than the local default, give mongosh a **connection string**: the server's **address** plus **login details**.

```bash
# no-run (connection templates; placeholders)
mongosh                                                     # local server, port 27017
mongosh "mongodb://127.0.0.1:27017/college"                 # local, open database "college"
mongosh "mongodb://localhost:27018/?replicaSet=rs0"         # a replica set
mongosh "mongodb+srv://cluster0.abcde.mongodb.net/" --apiVersion 1 --username <username>   # Atlas
```

- `--apiVersion 1` asks the server to use **Stable API** version 1, so your commands keep working after server upgrades.
- `--username` makes mongosh **ask for the password** (safer than writing it in the string, where it lands in your shell history).

After connecting you can query the database.

### 5. Basic commands
| # | Task | Command | Runnable equivalent in a script (my addition) |
|---|---|---|---|
| 1 | show databases | `show dbs` | `db.adminCommand({ listDatabases: 1 })` |
| 2 | switch database | `use college` | `db = db.getSiblingDB("college")` |
| 3 | show collections | `show collections` | `db.getCollectionNames()` |
| 4 | insert documents | `db.students.insertOne({...})`, `insertMany([...])` | same |
| 5 | find documents | `db.students.find()` | `db.students.find().toArray()` |

```javascript
// no-run
// interactive shell versions
show dbs
use college
show collections
```

```javascript
db.students.drop();

// 4. insert one, then many
db.students.insertOne({ _id: 1, name: "Asha", age: 25 });
printjson(db.students.insertMany([
  { _id: 2, name: "Ravi", age: 23 },
  { _id: 3, name: "Neha", age: 24 }
]));
// result: { acknowledged: true, insertedIds: { '0': 2, '1': 3 } }

// 3. show collections (script form)
printjson(db.getCollectionNames().filter(n => n === "students"));
// result: [ 'students' ]

// 5. find
printjson(db.students.find().toArray());
// result: [ { _id: 1, name: 'Asha', age: 25 }, { _id: 2, name: 'Ravi', age: 23 }, { _id: 3, name: 'Neha', age: 24 } ]
```

### 6. Advanced operations
1. **Aggregation** — a pipeline of stages. Example: keep only `completed` orders (`$match`), then **total the amount per customer** (`$group` with `$sum`).
2. **Indexing** — `createIndex({ name: 1 })` builds an index so queries on `name` get faster.
3. **Updating** — `updateOne()` (first match) or `updateMany()` (all matches) with an operator such as `$set`.
4. **Deleting** — `deleteOne()` (first match) or `deleteMany()` (all matches).

```javascript
db.orders.drop();
db.students.drop();

// 1. Aggregation: total of completed orders per customer
db.orders.insertMany([
  { _id: 1, customer_id: "C1", status: "completed", amount: 500 },
  { _id: 2, customer_id: "C2", status: "completed", amount: 300 },
  { _id: 3, customer_id: "C1", status: "completed", amount: 250 },
  { _id: 4, customer_id: "C2", status: "cancelled", amount: 900 }
]);
printjson(db.orders.aggregate([
  { $match: { status: "completed" } },
  { $group: { _id: "$customer_id", total: { $sum: "$amount" } } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 'C1', total: 750 }, { _id: 'C2', total: 300 } ]

// 2. Indexing
db.students.insertMany([{ _id: 1, name: "Asha", age: 25 }, { _id: 2, name: "Ravi", age: 23 }]);
print(db.students.createIndex({ name: 1 }));
// result: name_1

// 3. Updating
printjson(db.students.updateOne({ name: "Asha" }, { $set: { age: 26 } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }
printjson(db.students.updateMany({}, { $inc: { age: 1 } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 2, modifiedCount: 2, upsertedCount: 0 }

// 4. Deleting
printjson(db.students.deleteOne({ name: "Asha" }));
// result: { acknowledged: true, deletedCount: 1 }
printjson(db.students.find().toArray());
// result: [ { _id: 2, name: 'Ravi', age: 24 } ]
```

SQL for the same operations (my addition):

| mongosh | SQL |
|---|---|
| `aggregate([{ $match: { status: "completed" } }, { $group: { _id: "$customer_id", total: { $sum: "$amount" } } }])` | `SELECT customer_id, SUM(amount) FROM orders WHERE status = 'completed' GROUP BY customer_id;` |
| `createIndex({ name: 1 })` | `CREATE INDEX ON students (name);` |
| `updateOne({ name: "Asha" }, { $set: { age: 26 } })` | `UPDATE students SET age = 26 WHERE name = 'Asha';` (but SQL updates **all** matches) |
| `deleteOne({ name: "Asha" })` | `DELETE FROM students WHERE name = 'Asha';` (again, all matches) |

### Handy mongosh helpers (my addition)
```javascript
db.staff.drop();
db.staff.insertMany([{ _id: 1, name: "Karan" }, { _id: 2, name: "Meera" }]);

print(typeof db.getName());                          // name of the current database
// result: string
print(db.staff.countDocuments());                    // how many documents
// result: 2
printjson(db.staff.stats().count);                   // collection statistics
// result: 2
const other = db.getSiblingDB(db.getName());          // another database handle without "use"
print(other.staff.findOne({ _id: 2 }).name);
// result: Meera
```

One line to remember: **mongosh = a JavaScript REPL for MongoDB: connect with a connection string, `show dbs` / `use` / `show collections` to move around, and CRUD + `aggregate()` + `createIndex()` to work.**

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
