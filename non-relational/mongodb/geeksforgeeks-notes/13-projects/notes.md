# MongoDB Projects
> Source topics: GeeksforGeeks MongoDB tutorial, section 13. Notes are in my own words.

The project pages in this section share one theme: **connect an application to MongoDB and build a real feature on it**. The themes are:

| Theme | What it is about | Where it is covered here |
|---|---|---|
| Connect a Node app with an ODM | install an ODM, connect with a URI, define a schema + model, run CRUD, close the connection | Mongoose version of the User model |
| Signup form with Node + MongoDB | read a form, save the new user in a collection, show success | my signup API (`POST /signup`) |
| Login form with Node + MongoDB | check a user's name/password, keep private pages for logged-in users | my login API (`POST /login`) |
| Connect a Django project to MongoDB | use MongoDB as the backend of a Python web framework | Python (pymongo) connect example |
| MongoDB engineer roles and skills | the jobs and the skills they need | Career skills summary |

Instead of copying those pages, I built **one small original project**: a **signup / login REST API** with Node.js, the official `mongodb` driver and Node's built-in `crypto.scrypt` for password hashing. I ran it against a local MongoDB 9.0 and the output below is real. (my addition — the project is my own)

## ===== Project: Signup and Login API (Node.js + MongoDB) =====

### What we are building
Two HTTP endpoints:

| Endpoint | Body (JSON) | Success | Errors |
|---|---|---|---|
| `POST /signup` | `name`, `email`, `password` | `201 Account created` | `400` bad input, `409` email already used |
| `POST /login` | `email`, `password` | `200 Welcome back, <name>` | `404` no account, `401` wrong password |

```
               HTTP (JSON)                     MongoDB driver
  client  ───────────────────►  server.js  ─────────────────────►  MongoDB
 (curl /                        │  routes      (connection pool)    db: nosqlnotes_app
  test.js)                      │                                   collection: users
                                ├── db.js        connect + unique index on email
                                └── password.js  scrypt hash / verify
```

A stored user looks like this. The **plain password is never saved**, only `passwordHash`:
```
{
  _id:          ObjectId("..."),
  name:         "Asha",
  email:        "asha@example.com",          // lower-case, unique
  passwordHash: "<salt hex>:<scrypt key hex>",
  createdAt:    ISODate("...")
}
```

### Tools used
| Tool | Why |
|---|---|
| **Node.js 18+** (I used 22) | has `fetch`, `crypto.scrypt` and `crypto.timingSafeEqual` built in |
| **`mongodb`** (official driver) | talks to the database |
| **`express`** | small web framework for the two routes |
| Node built-in **`crypto`** | password hashing — no extra package like bcrypt needed |

### Step 1: Create the project
```bash
mkdir auth-api && cd auth-api
npm init -y
npm install mongodb express
```

The `package.json` I used (the two scripts make running easy):
```js
// file: package.json
{
  "name": "nosqlnotes-auth-api",
  "version": "1.0.0",
  "private": true,
  "type": "commonjs",
  "scripts": {
    "start": "node server.js",
    "test": "node test.js"
  }
}
```
(It is JSON; it is shown in a `js` block only so the file-name comment fits. Remove the `// file:` line if you copy it, because JSON has no comments.)

### Step 2: Connect and create the unique index — `db.js`
```js
// file: db.js
const { MongoClient } = require("mongodb");

// Read the connection string from the environment. The default is a local server.
const MONGO_URL = process.env.MONGO_URL || "mongodb://127.0.0.1:27017";
const DB_NAME = process.env.DB_NAME || "nosqlnotes_app";

const client = new MongoClient(MONGO_URL);
let users; // the "users" collection, set by connect()

async function connect() {
  await client.connect();                 // open the connection pool
  const db = client.db(DB_NAME);
  users = db.collection("users");

  // One account per email: the database itself refuses duplicates.
  await users.createIndex({ email: 1 }, { unique: true, name: "email_unique" });
  console.log(`Connected to ${DB_NAME}, unique index on email is ready`);
  return db;
}

function getUsers() {
  if (!users) throw new Error("Call connect() first");
  return users;
}

async function close() {
  await client.close();
}

module.exports = { connect, getUsers, close };
```

Step by step:
1. **`MongoClient`** is the driver's entry point. One client holds a **connection pool**, so create it **once** for the whole app, not per request.
2. The **connection string** comes from the `MONGO_URL` environment variable. In production it would look like `mongodb+srv://<user>:<password>@<cluster-host>/` — keep the real value in an environment variable or a secret manager, **never in the code or in git**.
3. `client.db(DB_NAME)` and `db.collection("users")` do **not** contact the server. The database and collection are created on the first write.
4. **`createIndex({ email: 1 }, { unique: true })`** is the most important line. Checking "does this email exist?" in code is not safe: two signups at the same moment could both pass the check. A **unique index** makes the **database** reject the second one with error code **11000**. `createIndex` is **idempotent**: if the same index already exists, nothing happens, so it is safe to call at every start.
5. `getUsers()` gives the other files access to the collection. `close()` shuts the pool down cleanly.

### Step 3: Hash and check passwords — `password.js`
```js
// file: password.js
const crypto = require("node:crypto");
const { promisify } = require("node:util");

const scrypt = promisify(crypto.scrypt); // callback API -> promise API
const KEY_LENGTH = 64;                   // bytes in the derived key

// Turn a plain password into "salt:hash" (both hex).
async function hashPassword(plain) {
  const salt = crypto.randomBytes(16).toString("hex"); // new random salt per user
  const key = await scrypt(plain, salt, KEY_LENGTH);
  return `${salt}:${key.toString("hex")}`;
}

// Hash the typed password with the SAME salt and compare the two hashes.
async function verifyPassword(plain, stored) {
  const [salt, hashHex] = stored.split(":");
  const storedKey = Buffer.from(hashHex, "hex");
  const typedKey = await scrypt(plain, salt, KEY_LENGTH);
  // timingSafeEqual takes the same time whether the first or last byte differs
  return crypto.timingSafeEqual(storedKey, typedKey);
}

module.exports = { hashPassword, verifyPassword };
```

Step by step:
1. **Never store plain passwords.** If the database leaks, attackers would get every password, and people reuse passwords on other sites.
2. **`scrypt`** is a **slow, memory-hard** key-derivation function. "Slow" is the point: it makes guessing billions of passwords expensive. (A fast hash such as plain SHA-256 is the wrong tool for passwords.)
3. A **salt** is 16 random bytes made **per user**. Two users with the same password get different hashes, and pre-computed "rainbow tables" are useless.
4. We store `salt:hash` in **one string**, so the salt is always next to the hash it belongs to.
5. **Login check:** we cannot "decrypt" a hash. We take the typed password, hash it again with the **stored salt**, and compare the two results.
6. **`timingSafeEqual`** compares in constant time, so an attacker cannot learn how many bytes matched by measuring response time. Both buffers are 64 bytes, which this function requires.

### Step 4: The routes — `server.js`
```js
// file: server.js
const express = require("express");
const { connect, getUsers, close } = require("./db");
const { hashPassword, verifyPassword } = require("./password");

const app = express();
app.use(express.json()); // read JSON request bodies into req.body

// Small helper: clean the email so "Asha@Mail.com " and "asha@mail.com" match.
const normEmail = (e) => String(e || "").trim().toLowerCase();

// POST /signup  { name, email, password }
app.post("/signup", async (req, res) => {
  const name = String(req.body.name || "").trim();
  const email = normEmail(req.body.email);
  const password = String(req.body.password || "");

  if (!name || !email.includes("@") || password.length < 8) {
    return res.status(400).json({ error: "name, a valid email and a password of 8+ characters are required" });
  }

  try {
    const passwordHash = await hashPassword(password);
    const result = await getUsers().insertOne({
      name,
      email,
      passwordHash,                 // never store the plain password
      createdAt: new Date(),
    });
    res.status(201).json({ message: "Account created", userId: result.insertedId });
  } catch (err) {
    if (err.code === 11000) {       // duplicate key from the unique index
      return res.status(409).json({ error: "An account with this email already exists" });
    }
    console.error(err);
    res.status(500).json({ error: "Something went wrong" });
  }
});

// POST /login  { email, password }
app.post("/login", async (req, res) => {
  const email = normEmail(req.body.email);
  const password = String(req.body.password || "");

  const user = await getUsers().findOne({ email });
  if (!user) {
    return res.status(404).json({ error: "No account found for this email" });
  }

  const ok = await verifyPassword(password, user.passwordHash);
  if (!ok) {
    return res.status(401).json({ error: "Wrong password" });
  }

  res.json({ message: `Welcome back, ${user.name}`, userId: user._id });
});

const PORT = process.env.PORT || 3000;

connect()
  .then(() => {
    const server = app.listen(PORT, () => console.log(`API listening on http://localhost:${PORT}`));
    // Close the HTTP server and the MongoDB pool on Ctrl+C
    process.on("SIGINT", () => server.close(() => close().then(() => process.exit(0))));
  })
  .catch((err) => {
    console.error("Could not connect to MongoDB:", err.message);
    process.exit(1);
  });
```

**Signup, step by step**
1. `express.json()` turns the JSON body into `req.body`.
2. **Normalise the email** (trim + lower-case). Otherwise `Asha@Example.com` and `asha@example.com` would be two accounts, because the unique index compares exact strings.
3. **Validate** input: a name, an `@` in the email, and 8+ characters in the password. Bad input → **400**.
4. **Hash** the password with `hashPassword`.
5. **`insertOne`** the new user. The driver creates the `ObjectId` and returns it as `insertedId`.
6. If MongoDB throws error **code 11000**, the unique index found a duplicate email → **409 Conflict**. We do not check "does it exist?" first; we let the index decide (no race condition).
7. Any other error → **500**, and the real error goes only to the server log, not to the client.

**Login, step by step**
1. Normalise the email the same way as in signup.
2. **`findOne({ email })`** — this uses the unique index, so it is an index lookup, not a full scan (MongoDB 9 shows it as `EXPRESS_IXSCAN`, a fast path for equality on a unique index).
3. No document → **404 "No account found for this email"**.
4. Document found → **`verifyPassword`** re-hashes the typed password with the stored salt and compares.
5. Hashes differ → **401 "Wrong password"**. Hashes equal → **200** with a welcome message.

**Start-up**
1. `connect()` runs **before** `app.listen`, so the API never takes requests without a database or index.
2. If the connection fails, the app prints the reason and exits with code 1.
3. On **Ctrl+C** (`SIGINT`) the HTTP server stops and the MongoDB pool is closed.

> Security note (my addition): separate "not found" and "wrong password" messages are friendly and are what this task asked for, but they tell an attacker **which emails are registered** (called *user enumeration*). Many real apps return one message for both, such as "Invalid email or password", and add **rate limiting** and account lock-out. A real app would also return a **session cookie or a JWT** after login, and serve everything over **HTTPS**.

### Step 5: A small test script — `test.js`
```js
// file: test.js
// Run the server first (npm start), then: node test.js
const BASE = "http://localhost:3000";

async function call(path, body) {
  const res = await fetch(BASE + path, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(body),
  });
  const data = await res.json();
  console.log(`${path.padEnd(8)} ${res.status}`, JSON.stringify(data));
}

(async () => {
  await call("/signup", { name: "Asha", email: "asha@example.com", password: "mango-tree-42" });
  await call("/signup", { name: "Asha 2", email: "ASHA@example.com", password: "another-pass" });
  await call("/signup", { name: "Ravi", email: "ravi", password: "123" });
  await call("/login", { email: "asha@example.com", password: "mango-tree-42" });
  await call("/login", { email: "asha@example.com", password: "wrong-guess" });
  await call("/login", { email: "neha@example.com", password: "whatever123" });
})();
```
The six calls test: a good signup, a duplicate email (in different case), bad input, a good login, a wrong password and an unknown email.

### Step 6: Run it — real output
Terminal 1, start the server:
```bash
npm start
```
```text
Connected to nosqlnotes_app, unique index on email is ready
API listening on http://localhost:3000
```

Terminal 2, run the test script:
```bash
node test.js
```
```text
/signup  201 {"message":"Account created","userId":"6b294943d0e45e41d697fe72"}
/signup  409 {"error":"An account with this email already exists"}
/signup  400 {"error":"name, a valid email and a password of 8+ characters are required"}
/login   200 {"message":"Welcome back, Asha","userId":"6b294943d0e45e41d697fe72"}
/login   401 {"error":"Wrong password"}
/login   404 {"error":"No account found for this email"}
```
(The `userId` is an ObjectId, so it is different on every run.)

The same API with `curl`:
```bash
curl -s -X POST http://localhost:3000/signup -H "Content-Type: application/json" \
  -d '{"name":"Ravi","email":"ravi@example.com","password":"blue-river-77"}'
curl -s -X POST http://localhost:3000/login -H "Content-Type: application/json" \
  -d '{"email":"Ravi@Example.com","password":"blue-river-77"}'
curl -s -i -X POST http://localhost:3000/login -H "Content-Type: application/json" \
  -d '{"email":"ravi@example.com","password":"red-river-77"}'
```
```text
{"message":"Account created","userId":"6b294943d0e45e41d697fe74"}
{"message":"Welcome back, Ravi","userId":"6b294943d0e45e41d697fe74"}
HTTP/1.1 401 Unauthorized
{"error":"Wrong password"}
```
The second call logs in with `Ravi@Example.com` — it works because the email is normalised to lower case.

### Step 7: Look inside the database
In mongosh, connected to the app database:
```javascript
// no-run
db.users.find({}, { _id: 0, name: 1, email: 1, passwordHash: 1 })
db.users.getIndexes()
```
```text
[ { name: 'Asha', email: 'asha@example.com', passwordHash: 'df405db33f7ac0c77c02e09cf5cd2bd5:d15093116af729284272eabd85611f5162ac62d1...' },
  { name: 'Ravi', email: 'ravi@example.com', passwordHash: 'c58ff9fc6686fd0f93193198a753995f:319d8725a0c8dfe1aa4acfa38dae44001aec4141...' } ]
[ { v: 2, key: { _id: 1 }, name: '_id_' },
  { v: 2, key: { email: 1 }, name: 'email_unique', unique: true } ]
```
(The hashes are cut with `...` here; the real ones are 32 + 1 + 128 hex characters.) The passwords are not visible anywhere, and every hash starts with a different salt.

Clean up after testing:
```javascript
// no-run
db.dropDatabase()
```

### The database part of the project, as a runnable mongosh demo
This block repeats what the app does to MongoDB (unique index, insert, duplicate error, login lookup), so you can try it without Node. The hash string is a fake placeholder. (my addition)

```javascript
db.users.drop();
db.users.createIndex({ email: 1 }, { unique: true, name: "email_unique" });
db.users.insertOne({ _id: 1, name: "Asha", email: "asha@example.com", passwordHash: "salt123:hashABC" });
try {
  db.users.insertOne({ _id: 2, name: "Asha 2", email: "asha@example.com", passwordHash: "x:y" });
} catch (e) {
  print("signup failed, code", e.code);
}
// result: signup failed, code 11000
const user = db.users.findOne({ email: "asha@example.com" }, { _id: 0, name: 1 });
printjson(user);
// result: { name: 'Asha' }
print(db.users.findOne({ email: "neha@example.com" }));
// result: null
const ex = db.users.find({ email: "asha@example.com" }).explain();
let p = ex.queryPlanner.winningPlan; while (p.inputStage) p = p.inputStage;
print(p.stage, p.indexName);
// result: EXPRESS_IXSCAN email_unique
```

### Ideas to extend the project (my addition)
1. Return a **JWT** or set an **HTTP-only session cookie** after login, and add a protected `GET /me` route.
2. Add **rate limiting** on `/login` (for example a `login_attempts` collection with a **TTL index**).
3. **Password reset**: store a random token hash with `expiresAt` and a TTL index.
4. Add a **`$jsonSchema` validator** on `users` so even other apps cannot insert a user without `email` and `passwordHash`.
5. Write tests with Node's built-in `node:test` runner.

## ===== Same User model with Mongoose (illustration) =====
**Mongoose** is an **ODM** (Object Data Modeling library). It sits on top of the official driver and adds **schemas**, **validation**, **defaults**, **middleware (hooks)** and **models**. This block is only an illustration; it is not part of the tested project.

```js
// file: models/User.js  (no-run illustration, needs: npm install mongoose)
const mongoose = require("mongoose");
const crypto = require("node:crypto");
const { promisify } = require("node:util");
const scrypt = promisify(crypto.scrypt);

const userSchema = new mongoose.Schema(
  {
    name:         { type: String, required: true, trim: true },
    email:        { type: String, required: true, unique: true, lowercase: true, trim: true },
    passwordHash: { type: String, required: true },
  },
  { timestamps: true }                       // adds createdAt and updatedAt
);

// instance methods
userSchema.methods.setPassword = async function (plain) {
  const salt = crypto.randomBytes(16).toString("hex");
  this.passwordHash = `${salt}:${(await scrypt(plain, salt, 64)).toString("hex")}`;
};
userSchema.methods.checkPassword = async function (plain) {
  const [salt, hex] = this.passwordHash.split(":");
  return crypto.timingSafeEqual(Buffer.from(hex, "hex"), await scrypt(plain, salt, 64));
};

module.exports = mongoose.model("User", userSchema);   // collection name: "users"

// usage:
// await mongoose.connect(process.env.MONGO_URL);       // e.g. mongodb://127.0.0.1:27017/myapp
// const u = new User({ name: "Asha", email: "Asha@Example.com" });
// await u.setPassword("mango-tree-42");
// await u.save();                                     // duplicate email -> error code 11000
// const found = await User.findOne({ email: "asha@example.com" });
// await mongoose.disconnect();
```

| | Official driver (my project) | Mongoose |
|---|---|---|
| Schema | none in code (optional `$jsonSchema` in DB) | defined in JS, checked before saving |
| `unique: true` | you call `createIndex` | Mongoose builds the index (it is an index, **not** a validator) |
| `lowercase`, `trim` | you write it yourself | schema options |
| Extra package | no | yes |
| Best for | full control, small services | apps with many models and business rules |

## ===== Connecting from Python with pymongo (illustration) =====
The Django theme is about using MongoDB from a Python web app. Two common ways:

| Way | How it works | Note |
|---|---|---|
| A translator layer (e.g. Djongo) | translates Django ORM queries into MongoDB queries; you change the `ENGINE` in `settings.py` | old projects; not all ORM features map well (my addition) |
| Official **Django MongoDB Backend** (`django-mongodb-backend`) | official MongoDB engine for Django (my addition) | the recommended path for new Django projects |
| Plain **pymongo** | call MongoDB directly from views or services | simplest, full control |

The plain pymongo version of our login lookup (no-run illustration):
```python
# no-run illustration — needs: pip install pymongo
import os
from pymongo import MongoClient, ASCENDING
from pymongo.errors import DuplicateKeyError

client = MongoClient(os.environ.get("MONGO_URL", "mongodb://127.0.0.1:27017"))
users = client["myapp"]["users"]
users.create_index([("email", ASCENDING)], unique=True)

try:
    users.insert_one({"name": "Asha", "email": "asha@example.com", "passwordHash": "<salt>:<hash>"})
except DuplicateKeyError:
    print("An account with this email already exists")

user = users.find_one({"email": "asha@example.com"}, {"_id": 0, "name": 1})
print(user)            # {'name': 'Asha'}
client.close()
```
For hashing in Python, `hashlib.scrypt` is the built-in equivalent of Node's `crypto.scrypt`. (my addition)

A Django `settings.py` using the official backend looks like this (illustration):
```python
# no-run illustration
DATABASES = {
    "default": {
        "ENGINE": "django_mongodb_backend",
        "HOST": os.environ["MONGO_URL"],      # e.g. mongodb+srv://<user>:<password>@<cluster-host>/
        "NAME": "myapp",
    }
}
```

## ===== MongoDB Engineer: Roles and Skills =====

### Roles
| Role | Main work |
|---|---|
| **MongoDB / backend developer** | designs schemas and indexes, writes queries and aggregations, tunes slow queries |
| **Database administrator (DBA)** | installs and upgrades servers, backups and restores, monitoring, uptime, security |
| **Data engineer** | builds data pipelines in and out of MongoDB and connects it to analytics tools |
| **Cloud / solutions architect** | plans scalable deployments (replica sets, sharding, Atlas, multi-region) |
| **Consultant** | reviews other teams' designs and performance, teaches best practice |
| **Tech lead / manager** | leads a team that builds data-driven applications |

### Skills needed
1. **NoSQL and document-model concepts** — when to embed vs reference.
2. **CRUD and query operators**, including arrays and nested documents.
3. **Aggregation pipeline** and **indexing** (compound, multikey, text, TTL), reading `explain()`.
4. **Security**: authentication, users and roles, access control.
5. **Replication, sharding, backup and restore.**
6. **Application integration**: Node.js (driver / Mongoose), Python (pymongo / Django), Java (Spring Data).
7. **Cloud deployment**, especially MongoDB Atlas.

## ===== Career Skills Summary =====
What this whole MongoDB course should leave you able to do (my addition):

| Area | You should be able to |
|---|---|
| Modeling | design collections from the app's **read patterns**; pick embed vs reference; avoid unbounded arrays |
| Querying | write any `find` with operators, projection, sort and pagination |
| Aggregation | build pipelines with `$match`, `$group`, `$lookup`, `$unwind`, `$facet`, window functions |
| Performance | create the right index (ESR), read `explain`, use the profiler |
| Integrity | unique indexes, `$jsonSchema` validation, transactions where needed |
| Operations | replica sets, read/write concerns, sharding basics, backups with `mongodump` / snapshots |
| Security | auth + roles, TLS, secrets in env vars, no plain passwords (hash with scrypt/bcrypt/argon2) |
| App code | connect from Node and Python, handle error 11000, close connections cleanly |
| Certification (optional) | MongoDB Associate Developer / DBA exams |

## ===== Six Project Ideas =====
1. **Student result portal** — `students`, `courses`, `results`; aggregation for toppers per course, grade distribution with `$bucket`, a `$jsonSchema` validator on marks.
2. **URL shortener with analytics** — unique index on the short code, a `clicks` time-series collection, daily click charts with `$dateTrunc` + `$group`.
3. **Food-ordering backend** — menu embedded in restaurants, orders referencing customers, stock decrement + order insert in a **transaction**, order status via **change streams**.
4. **Expense tracker** — monthly totals per category, `Decimal128` for money, a TTL index for temporary import files.
5. **Nearby-places finder** — `2dsphere` index, `$near` / `$geoWithin` to find shops within 2 km, text search on names.
6. **Blog with comments and tags** — subset pattern (latest 5 comments embedded, all comments in a separate collection), tag cloud with `$unwind` + `$sortByCount`, full-text search.

### One line to remember
A real MongoDB app is: **one shared client**, a **unique index** that guards your data, **hashed** passwords (never plain), clear error codes (11000 → 409), and secrets kept in **environment variables**.

**Practice question 1:** Why do we rely on the unique index instead of first checking `findOne({ email })` before inserting?
<details><summary>Answer</summary>

Two signups with the same email can arrive at the same moment. Both `findOne` calls could return `null`, and both inserts would succeed. The **unique index** is checked by the database inside the write itself, so exactly one insert wins and the other gets error **11000**.
</details>

**Practice question 2:** At login, how can the server check a password if it only stores a hash?
<details><summary>Answer</summary>

It reads the **salt** stored with the hash, hashes the typed password again with that salt (`scrypt`), and compares the new hash with the stored one using `timingSafeEqual`. Equal hashes mean the password is right. The hash is never "decrypted".
</details>

**Practice question 3:** Where should the production connection string `mongodb+srv://<user>:<password>@<cluster-host>/` live?
<details><summary>Answer</summary>

In an **environment variable** (or a secret manager / `.env` file that is in `.gitignore`), read with `process.env.MONGO_URL`. Never hard-code it or commit it to git.
</details>
