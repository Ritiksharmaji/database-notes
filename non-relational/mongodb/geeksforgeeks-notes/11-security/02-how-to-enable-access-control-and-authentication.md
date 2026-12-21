# How to Enable Access Control and Authentication
> Part of **Security** (GeeksforGeeks MongoDB tutorial, section 11). Notes are in my own words.

Access control makes MongoDB **check who you are** and **what you may do** for every operation.

- With authentication on, only **verified** users and apps get in.
- **RBAC** gives each user the **least** privilege needed.
- Permissions can be limited to particular **databases, collections and actions**.
- This protects sensitive data and reduces accidental or malicious changes.

The steps must be done **in order** (create users **before** turning auth on, or you lock yourself out — unless you use the localhost exception).

## Step 1: Start MongoDB
Start the server and connect with **mongosh**:
```bash
mongod --dbpath /data/college-db        # or start the installed service
mongosh                                 # connects to mongodb://127.0.0.1:27017
```

## Step 2: Create a database and add documents
A database is created **automatically** when you first store data in it.
```javascript
// no-run
use college                       // switch to (and later create) the "college" database
db.createCollection("students");
db.students.insertOne({ name: "Asha", age: 21 });
```
The runnable version on the current test database:
```javascript
db.students.drop();
db.createCollection("students");
db.students.insertOne({ _id: 1, name: "Asha", age: 21 });
printjson(db.students.find().toArray());
// result: [ { _id: 1, name: 'Asha', age: 21 } ]
```
**MongoDB Compass** (the GUI) can do the same with buttons instead of commands.

## Step 3: Create users with roles
Give each user the roles that match their **job**, and no more. Apps should **not** get admin rights.

Two kinds of users:
| User | Where to create | Typical role | Can do |
|---|---|---|---|
| **Admin user** (a person managing users) | `admin` database | `userAdminAnyDatabase` (all dbs) or `userAdmin` (one db) | create/drop users, grant roles |
| **Application user** | the app's database (e.g. `college`) | `readWrite` on that db | read and write data in that db only |

```javascript
// no-run
// the real-world version (creates users in "admin" and "college")
use admin
db.createUser({
  user: "collegeAdmin",
  pwd: passwordPrompt(),            // mongosh asks for the password instead of saving it in history
  roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
});

use college
db.createUser({
  user: "collegeApp",
  pwd: passwordPrompt(),
  roles: [ { role: "readWrite", db: "college" } ]
});
```
Note: `userAdmin` / `userAdminAnyDatabase` can **manage users** but cannot **read data** by itself. Data access comes from roles like `read` / `readWrite`. (my addition — though a user admin could grant itself more roles, so protect that account well.)

Runnable version on the current test database (users dropped at the end):
```javascript
// clean up from any earlier run
["nosqlnotes_user_admin", "nosqlnotes_user_app"].forEach(u => { if (db.getUser(u)) db.dropUser(u); });

db.createUser({
  user: "nosqlnotes_user_admin",
  pwd: "test-only-Admin-123",
  roles: [{ role: "userAdmin", db: db.getName() }]
});
db.createUser({
  user: "nosqlnotes_user_app",
  pwd: "test-only-App-123",
  roles: [{ role: "readWrite", db: db.getName() }]
});

const admin = db.getUser("nosqlnotes_user_admin");
printjson({ user: admin.user, roles: admin.roles.map(r => r.role), mechanisms: admin.mechanisms });
// result: { user: 'nosqlnotes_user_admin', roles: [ 'userAdmin' ], mechanisms: [ 'SCRAM-SHA-1', 'SCRAM-SHA-256' ] }

printjson(db.getUsers().users.map(u => u.user).sort());
// result: [ 'nosqlnotes_user_admin', 'nosqlnotes_user_app' ]

db.dropUser("nosqlnotes_user_admin");
db.dropUser("nosqlnotes_user_app");
print(db.getUsers().users.length);
// result: 0
```
`getUser()` never shows the password — only the role list and the **mechanisms** (hash types) that were stored.

## Step 4: Turn on authentication in the config file
Authentication is **off** by default. Edit `mongod.conf` and add:
```yaml
security:
  authorization: enabled
```
Where the file lives:
| System | Usual path |
|---|---|
| Linux (package) | `/etc/mongod.conf` |
| macOS (Homebrew, Apple Silicon) | `/opt/homebrew/etc/mongod.conf` (my addition) |
| Windows | `C:\Program Files\MongoDB\Server\<version>\bin\mongod.cfg` |

Then **restart** MongoDB so the change takes effect:
- Windows: **Services** app → *MongoDB Server* → **Restart**.
- Linux: `sudo systemctl restart mongod`.
- macOS: `brew services restart mongodb-community`.

Or start it by hand with auth (my addition):
```bash
mongod --auth --dbpath /data/college-db
```

## Step 5: Test and log in
**Before** logging in, reading data is refused:
```javascript
// no-run
// on a server WITH authorization enabled, not logged in:
use college
db.students.find()
// MongoServerError[Unauthorized]: Command find requires authentication
```
**Log in** with `db.auth()` and try again:
```javascript
// no-run
use college
db.auth("collegeApp", passwordPrompt())     // { ok: 1 }
db.students.find()                          // now returns the documents
```
Or log in straight from the command line (my addition):
```bash
mongosh "mongodb://127.0.0.1:27017/college" --username collegeApp --authenticationDatabase college
```

You can always check **who you are logged in as** (read-only, runnable) (my addition):
```javascript
printjson(db.runCommand({ connectionStatus: 1 }).authInfo);
// result: { authenticatedUsers: [], authenticatedUserRoles: [] }   <- my server has auth off, nobody logged in
```

## Summary
After logging in, the user can work with the documents their roles allow. That proves authentication and access control are working.

## One line to remember
**Create users first → `security.authorization: enabled` → restart → `db.auth()`**; without login every command fails with *requires authentication*.

---
← [How to Secure a MongoDB Database](01-how-to-secure-a-mongodb-database.md) | [Section overview](README.md) · [Quick view](notes.md) | [How to Enable Authentication on MongoDB](03-how-to-enable-authentication-on-mongodb.md) →
