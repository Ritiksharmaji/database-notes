# How MongoDB Works
> Part of **Introduction to NoSQL and MongoDB** (GeeksforGeeks MongoDB tutorial, section 1). Notes are in my own words.

MongoDB is a **document-oriented NoSQL** database. It stores data as **BSON** documents with a **flexible schema**.
- It uses a **document model** instead of tables.
- The schema can change with the data (**dynamic** data).
- It can handle **large volumes** of data and **scale** well.

## 1. Components of MongoDB
Several parts work together to store, manage and fetch data, even across many machines.

### 1.1 Drivers
**Drivers** are **client libraries**. Your application uses a driver to **connect** to MongoDB and talk to it through an API in your own language.
- They give you classes and methods to send queries and receive results.
- There are drivers for many languages, and they are easy to plug into an application.
- Popular drivers: **C, C++, C#, .NET, Go, Java, Node.js, PHP, Python, Ruby, Scala, Swift**, and **Mongoid** (a Ruby ODM built on the Ruby driver).

Example: the same query from a Node.js app (my addition; app code, not a mongosh script):

```javascript
// no-run
// Node.js app code using the official "mongodb" driver
const { MongoClient } = require("mongodb");

async function main() {
  const client = new MongoClient("mongodb://127.0.0.1:27017");
  await client.connect();
  const students = client.db("school").collection("students");
  const asha = await students.findOne({ name: "Asha" });
  console.log(asha);
  await client.close();
}
main();
```

### 1.2 MongoDB Shell
The **MongoDB Shell (`mongosh`)** is an **interactive command-line tool** that understands **JavaScript**.
- You type queries and updates and see the answer immediately.
- You also do **admin work** with it: check server status, create users, manage indexes. Backups and restores are done with companion tools such as `mongodump` / `mongorestore` that you run from the terminal. (my addition — clarifies which tool does what)
- A shell is a **CLI** (command-line interface); **Compass** is the **GUI** (graphical) alternative.

### 1.3 Storage engine
The **storage engine** is the part that decides **how data is written to and read from memory and disk**.
- It does the **low-level reads and writes**. It does **not** parse queries or run business logic. That is the server's job.
- The **default** storage engine is **WiredTiger**.
- MongoDB mainly uses WiredTiger. Other engines exist only for special cases.

| Storage engine | What it does | Use it for |
|---|---|---|
| **WiredTiger** | default engine; **document-level concurrency** (two writers can change different documents at the same time) and **compression** | almost every application, including high-performance and write-heavy ones |
| **In-Memory** | keeps all data **in RAM** for very fast access; data is **lost on restart** | caching, real-time low-latency apps (Enterprise edition — my addition) |

Check which engine your server uses (my addition):

```javascript
print(db.serverStatus().storageEngine.name);
// result: wiredTiger
```

## 2. Working of MongoDB: two layers
MongoDB work happens in two layers: the **application layer** and the **data layer**.

```
 +------------------------- APPLICATION LAYER (abstraction layer) ---------------+
 |                                                                               |
 |   Frontend (web page / mobile app)  ---request--->  Backend (server code)     |
 |   what the user sees and clicks      <--response---  business logic + driver  |
 |                                                                               |
 +---------------------------------------------|---------------------------------+
                                               | driver / mongosh sends query
 +------------------------------ DATA LAYER ---v---------------------------------+
 |                                                                               |
 |    MongoDB server (mongod)  --->  Storage engine (WiredTiger)                 |
 |    understands the query          reads/writes:  RAM (cache, fast)           |
 |                                                  Disk (data files, durable)   |
 +-------------------------------------------------------------------------------+
```

### 2.1 Application layer
Also called the **abstraction layer**. It sits between the **user** and MongoDB.
- **Frontend** — the web or mobile app that users see and use.
- **Backend** — the server that runs the **business logic** and talks to MongoDB using **drivers** or the **shell**.
- The frontend sends a request to the backend; the backend processes it and talks to the MongoDB server.

### 2.2 Data layer
This layer **stores and processes** the data.
- **MongoDB server** — receives queries from the application layer and passes the work to the storage engine.
- **Storage engine** — does the actual **reading and writing** in **memory** and on **disk**.
- **Note:** reading from **RAM is much faster** than reading from disk. So MongoDB keeps **frequently used data in memory** (the WiredTiger cache) and uses the disk for **long-term** storage.

## 3. MongoDB data flow
1. **User interaction** — the user does something in the frontend (for example clicks "My orders").
2. **Backend processing** — the backend receives the request and sends a query to MongoDB through a driver (or the shell).
3. **MongoDB server** — the server analyses the query and decides what data operations are needed (which index, which documents).
4. **Storage engine** — the engine reads or writes the data in memory or on disk.
5. **Response** — the result goes back: MongoDB → backend → frontend → user.

```
 User --1--> Frontend --2--> Backend --(driver)--> mongod --3--> Storage engine
  ^                                                                  | 4
  +-----------5---- Frontend <------- Backend <------- mongod <------+
```

One line to remember: **app → driver → mongod (query) → WiredTiger (RAM + disk) → back the same way.**

---
← [MongoDB: An Introduction](04-mongodb-an-introduction.md) | [Section overview](README.md) · [Quick view](notes.md) | [Difference between RDBMS and MongoDB](06-difference-between-rdbms-and-mongodb.md) →
