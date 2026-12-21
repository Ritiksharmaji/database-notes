# Enabling Authentication in MongoDB
> Part of **NoSQL Security and Reliability** (GeeksforGeeks NoSQL tutorial, section 6). Notes are in my own words.

**Access control** makes MongoDB check each user's **identity** (authentication) and then allow only what that user's **roles** permit (authorization). Benefits:

- Only **verified** users and applications can connect and work.
- **Role-based access control (RBAC)** gives each user only the permissions they need (**least privilege**).
- Actions can be limited to specific **databases**, **collections** and **operations**.
- Sensitive data is protected, and **unauthorized or harmful changes** become much less likely.

Important default: a fresh MongoDB install has authentication **turned off**. Anyone who can reach the port can read and change everything. (Since 3.6 MongoDB binds to `localhost` only by default, which limits the damage, but you must still enable auth before opening it to a network. (my addition))

Follow the steps **in order**.

## Step 1: Start MongoDB
Start the server (`mongod`). On Windows you can run it from the command prompt or as a service; on macOS with Homebrew it usually runs as a service (my addition).

```bash
# no-run
mongod --dbpath /data/db                  # start by hand (foreground)
brew services start mongodb-community     # macOS Homebrew service (my addition)
```

## Step 2: Create a database and add documents
You can use **mongosh** or the GUI **MongoDB Compass**. A database is **created automatically** when you first create a collection (or insert a document) in it.

```javascript
// no-run
use school
db.createCollection("students")
db.students.insertOne({ name: "Asha", age: 21 })
```

The same without `use`, runnable on the current test database:

```javascript
db.students.drop();
db.createCollection("students");
printjson(db.students.insertOne({ _id: 1, name: "Asha", age: 21 }));
// result: { acknowledged: true, insertedId: 1 }
printjson(db.getCollectionNames().includes("students"));
// result: true
```

## Step 3: Create users with proper roles
Create users according to their **job**. Do not give an application more power than it needs.

### An administrator user (in the `admin` database)
The first user is normally a **user administrator** in the `admin` database. The role **`userAdminAnyDatabase`** lets it create and manage users and roles on **every** database. (It does not by itself let you read data. (my addition))

```javascript
// no-run
use admin
db.createUser({
  user: "siteAdmin",
  pwd: passwordPrompt(),              // asks for the password instead of putting it in the script (my addition)
  roles: [ { role: "userAdminAnyDatabase", db: "admin" }, { role: "readWriteAnyDatabase", db: "admin" } ]
})
```

### An application user (in the app's database)
The application gets **`readWrite`** on **its own** database only: it can read and write data there, and nothing else.

```javascript
// no-run
use school
db.createUser({
  user: "schoolApp",
  pwd: passwordPrompt(),
  roles: [ { role: "readWrite", db: "school" } ]
})
```

Runnable version on the current test database: create an app user, look at it, change its roles, then drop it.

```javascript
db.createUser({
  user: "nosqlnotes_user_app",
  pwd: "Test-Only-Pass-1",                         // throw-away test password
  roles: [ { role: "readWrite", db: db.getName() } ]
});

const u = db.getUser("nosqlnotes_user_app");
printjson({ user: u.user, roles: u.roles.map(r => r.role), mechanisms: u.mechanisms });
// result: { user: 'nosqlnotes_user_app', roles: [ 'readWrite' ], mechanisms: [ 'SCRAM-SHA-1', 'SCRAM-SHA-256' ] }

// add a role, then take it away again (my addition)
db.grantRolesToUser("nosqlnotes_user_app", [ { role: "dbAdmin", db: db.getName() } ]);
printjson(db.getUser("nosqlnotes_user_app").roles.map(r => r.role).sort());
// result: [ 'dbAdmin', 'readWrite' ]
db.revokeRolesFromUser("nosqlnotes_user_app", [ { role: "dbAdmin", db: db.getName() } ]);
printjson(db.getUser("nosqlnotes_user_app").roles.map(r => r.role));
// result: [ 'readWrite' ]

// clean up
printjson(db.dropUser("nosqlnotes_user_app"));
// result: { ok: 1 }
```

Common built-in roles (my addition):

| Role | Scope | Can do |
|---|---|---|
| `read` | one database | read data |
| `readWrite` | one database | read + insert/update/delete, create indexes |
| `dbAdmin` | one database | admin tasks (indexes, stats, validation), **not** read data |
| `userAdmin` | one database | create/manage users and roles on that database |
| `dbOwner` | one database | `readWrite` + `dbAdmin` + `userAdmin` |
| `readAnyDatabase`, `readWriteAnyDatabase`, `userAdminAnyDatabase`, `dbAdminAnyDatabase` | all databases (granted in `admin`) | same as above, everywhere |
| `clusterAdmin` | cluster | replica set / sharding management |
| `backup`, `restore` | cluster | what `mongodump` / `mongorestore` need |
| `root` | everything | superuser; avoid for daily work |

## Step 4: Turn on authentication in the config file
Authentication is **off by default**. Turn it on in the server config file **`mongod.conf`**, under the **`security`** section:

```yaml
# mongod.conf  (no-run: do not change the practice servers)
security:
  authorization: enabled
```

Where the file usually is (my addition):

| Install | Config file |
|---|---|
| Windows (MSI) | `C:\Program Files\MongoDB\Server\<version>\bin\mongod.cfg` |
| macOS Homebrew (Apple Silicon) | `/opt/homebrew/etc/mongod.conf` |
| Linux packages | `/etc/mongod.conf` |

Save the file and **restart** MongoDB so it reads the new setting:
- Windows: open **Services**, find **MongoDB Server**, click **Restart**.
- macOS / Linux (my addition):

```bash
# no-run
brew services restart mongodb-community   # macOS Homebrew
sudo systemctl restart mongod             # Linux (systemd)
mongod --auth --dbpath /data/db           # or: start by hand with the --auth flag
```

How to check whether auth is on, without changing anything (my addition):

```javascript
const opts = db.adminCommand({ getCmdLineOpts: 1 }).parsed;
print(opts.security?.authorization ?? "authorization not set (auth is off)");
// result: authorization not set (auth is off)
```

## Step 5: Log in with the new user
After the restart, try to read data **without** logging in. With auth enabled MongoDB refuses; the error says the command **requires authentication**, for example `MongoServerError: Command find requires authentication`. That proves access control works.

```javascript
// no-run
use school
db.students.find()                                   // -> error: requires authentication
db.auth("schoolApp", passwordPrompt())               // -> { ok: 1 }
db.students.find()                                   // -> now the documents are returned
```

Better: log in when you **connect** (my addition):

```bash
# no-run
mongosh "mongodb://127.0.0.1:27017/school" --username schoolApp --authenticationDatabase school
# mongosh asks for the password, so it is not saved in your shell history
```

Runnable demo of `db.auth()` and checking who is logged in (auth is off here, but `db.auth` still verifies the password):

```javascript
db.createUser({ user: "nosqlnotes_user_login", pwd: "Test-Only-Pass-2",
                roles: [ { role: "read", db: db.getName() } ] });

printjson(db.auth("nosqlnotes_user_login", "Test-Only-Pass-2"));
// result: { ok: 1 }

printjson(db.runCommand({ connectionStatus: 1 }).authInfo.authenticatedUserRoles);
// result: [ { role: 'read', db: '<current test database>' } ]

printjson(db.dropUser("nosqlnotes_user_login"));
// result: { ok: 1 }
```

A wrong password gives `MongoServerError: Authentication failed.` (my addition)

## Step 6: Put the credentials in the application's connection URI
With auth enabled, the application must log in too. The usual way is the **connection string**:

```bash
# no-run
mongodb://<user>:<password>@<host>:27017/<database>?authSource=<database where the user was created>
```

Two traps (my addition):
1. **Special characters in the password must be percent-encoded.** `@`, `:`, `/`, `?`, `#`, `%` break the URI. For example a password `StrongApp@123` must be written `StrongApp%40123`.
2. **`authSource`** tells MongoDB in which database the user lives. If the user was created in `school`, either put `/school` in the path or add `?authSource=school`; for an admin user use `authSource=admin`.

```javascript
// percent-encode a password for a URI
print(encodeURIComponent("StrongApp@123"));
// result: StrongApp%40123
print("mongodb://schoolApp:" + encodeURIComponent("StrongApp@123") + "@db.example.com:27017/school?authSource=school");
// result: mongodb://schoolApp:StrongApp%40123@db.example.com:27017/school?authSource=school
```

Never put real passwords in source code or Git. Read the URI from an **environment variable** or a secrets manager. (my addition)

## Step 7: Restart the application
Restart the app so it uses the new configuration and connection string.

## The localhost exception
When access control is **on** but **no users exist yet**, MongoDB allows a connection from **localhost** without logging in, so that you can create the **first** user (in the `admin` database). As soon as the **first user exists**, this exception **closes**. After that, all user management needs a logged-in user administrator.

So a safe order is (my addition): (1) start with auth enabled, (2) connect from localhost, (3) create the admin user, (4) log in as admin and create the other users.

## One line to remember
Create an admin user and least-privilege app users, set `security.authorization: enabled`, restart, and connect with `user:password@host/db?authSource=...` (password percent-encoded).

---
[Section overview](README.md) · [Quick view](notes.md) | [Authentication Mechanisms in MongoDB](02-authentication-mechanisms-in-mongodb.md) →
