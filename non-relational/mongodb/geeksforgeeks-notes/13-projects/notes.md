# MongoDB Projects — quick view
> Source topics: GeeksforGeeks MongoDB tutorial, section 13. Notes are in my own words.

A one-page summary of this section for revision. The full project code, real output and career notes are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Project: signup and login API](01-project-signup-and-login-api.md) | Node.js + Express + official driver: unique email index, scrypt password hashes, clear HTTP codes. |
| 02 | [Same user model with Mongoose](02-same-user-model-with-mongoose.md) | The same users collection with a Mongoose schema, validation, defaults and hooks. |
| 03 | [Connecting from Python with pymongo](03-connecting-from-python-with-pymongo.md) | The login lookup in pymongo, and the ways to use MongoDB from Django. |
| 04 | [MongoDB engineer: roles and skills](04-mongodb-engineer-roles-and-skills.md) | Developer, DBA, data engineer, architect, consultant — and the skills each needs. |
| 05 | [Career skills summary](05-career-skills-summary.md) | A checklist of what the whole course should leave you able to do. |
| 06 | [Six project ideas](06-six-project-ideas.md) | Practice apps: results portal, URL shortener, food ordering, expenses, nearby places, blog. |

## The project at a glance

```
              HTTP (JSON)                      MongoDB driver
  client  ───────────────────►  server.js  ─────────────────────►  MongoDB
                                   │                               users: { name, email,
                                   ├── db.js        one client,           passwordHash, ... }
                                   │                unique index      index: email_unique
                                   └── password.js  scrypt hash / verify
```

| Endpoint | Body | Success | Errors |
|---|---|---|---|
| `POST /signup` | `name`, `email`, `password` | `201` | `400` bad input, `409` email already used |
| `POST /login` | `email`, `password` | `200` | `404` no account, `401` wrong password |

## Code cheat sheet

```javascript
// no-run  (templates)
const { MongoClient } = require("mongodb");
const client = new MongoClient(process.env.MONGO_URL);   // ONE client = one pool
await client.connect();
const users = client.db(process.env.DB_NAME).collection("users");
await users.createIndex({ email: 1 }, { unique: true, name: "email_unique" }); // idempotent

// signup
try { await users.insertOne({ name, email, passwordHash }); }   // 201
catch (e) { if (e.code === 11000) /* 409: email already used */ ; }

// password: store "<salt hex>:<scrypt key hex>"
const key = await scrypt(plain, salt, KEY_LENGTH);
crypto.timingSafeEqual(storedKey, typedKey);             // compare at login
```

```python
# pymongo (illustration)
from pymongo import MongoClient
users = MongoClient(os.environ["MONGO_URL"])["app"]["users"]
user = users.find_one({"email": email})
```

## Skills map

| Area | You should be able to |
|---|---|
| Modeling | design from read patterns; embed vs reference; no unbounded arrays |
| Querying | any `find` with operators, projection, sort and pagination |
| Aggregation | `$match`, `$group`, `$lookup`, `$unwind`, `$facet`, window functions |
| Performance | right index (ESR), read `explain`, use the profiler |
| Integrity | unique indexes, `$jsonSchema`, transactions where needed |
| Operations | replica sets, read/write concerns, sharding basics, backups |
| Security | auth + roles, TLS, secrets in env vars, hashed passwords |
| App code | connect from Node and Python, handle error 11000, close connections |

## Key points to remember

- **Create the `MongoClient` once** for the whole app; it holds a connection pool.
- **The unique index is the real guard** against duplicate emails; a `findOne` check first is not safe under concurrent signups.
- **Error 11000** = duplicate key → reply **409**.
- **Never store plain passwords:** store salt + scrypt hash; compare with `timingSafeEqual`. A hash is never "decrypted".
- **Secrets live in environment variables**, not in code or git.
- **Mongoose** adds schemas, validation, defaults and hooks on top of the driver.
- **Pick a project idea** that forces one new feature: `$bucket`, TTL, `2dsphere`, transactions, change streams, the subset pattern.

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
