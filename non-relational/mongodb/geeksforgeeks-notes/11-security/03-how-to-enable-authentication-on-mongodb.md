# How to Enable Authentication on MongoDB
> Part of **Security** (GeeksforGeeks MongoDB tutorial, section 11). Notes are in my own words.

This topic is the same task with **seven** steps: the five above, plus connecting your **application**. The benefits are the same: only verified users, least privilege, access limited to databases/collections/actions, and protection from unauthorized changes.

## Step 1: Start MongoDB
Start `mongod` and make sure it is running:
```bash
mongod --dbpath /data/college-db
```

## Step 2: Create a database and add documents
```javascript
// no-run
use college
db.createCollection("courses");
db.courses.insertOne({ title: "DBMS", credits: 4 });
```
(Compass can do this too.)

## Step 3: Create users with roles
- **Admin**: switch to the **`admin`** database and create a user with **`userAdminAnyDatabase`** — it can manage users on **every** database.
- **App user**: switch to `college` and create a user with **`readWrite`** on `college`.
- Rule: **don't** give the app user more than it needs.

```javascript
// no-run
use admin
db.createUser({ user: "siteAdmin", pwd: passwordPrompt(),
                roles: [{ role: "userAdminAnyDatabase", db: "admin" }] });

use college
db.createUser({ user: "collegeApp", pwd: passwordPrompt(),
                roles: [{ role: "readWrite", db: "college" }] });
```

## Step 4: Enable authentication in the config file
Add the `security` section to `mongod.conf` (on Windows, `mongod.cfg` in the server's `bin` folder), save, and restart the service (Windows: Services panel).
```yaml
security:
  authorization: enabled
```

## Step 5: Log in with the new user
```javascript
// no-run
use college
db.courses.find()
// MongoServerError[Unauthorized]: Command find requires authentication

db.auth("collegeApp", passwordPrompt())
// { ok: 1 }
db.courses.find()
// [ { _id: ObjectId('...'), title: 'DBMS', credits: 4 } ]
```

## Step 6: Put the connection URL in the app's config
Once auth is on, the app must send its username and password. Put a **connection URI** in the app's configuration (for example an `.env` file — never commit it to Git):

```bash
# .env  (fake example values)
MONGODB_URI=mongodb://collegeApp:test-only-App-123@127.0.0.1:27017/college?authSource=college
```
Parts of the URI:
| Part | Example | Meaning |
|---|---|---|
| user | `collegeApp` | the app user |
| password | `test-only-App-123` | its password |
| host:port | `127.0.0.1:27017` | the server |
| database | `college` | default database for the app |
| `authSource` | `college` | the database where the user was **created** (my addition) |

Note (my addition): special characters in the username or password (`@ : / ? # %`) must be **percent-encoded** in a URI. For example `p@ss` becomes `p%40ss`. Otherwise the driver splits the URI in the wrong place.

```javascript
// percent-encoding a password for a URI (my addition)
print(encodeURIComponent("Asha@2026#db"));
// result: Asha%402026%23db
```

## Step 7: Restart the application
Restart the app so it reads the new configuration and connects with the credentials.

## The localhost exception
- If access control is **on** but **no users exist yet**, MongoDB lets you connect **from localhost without a password**.
- This exists so you can create the **first admin user** in the `admin` database.
- As soon as the first user is created, the exception **turns off**.
- After that, all user management needs you to log in as a **user administrator**.

```
 auth enabled, 0 users ──▶ connect from localhost (no password)
                         ──▶ create first user in "admin"
                         ──▶ exception closes ──▶ everyone must log in
```

## One line to remember
Auth on = users in `mongod`, **credentials in the app's URI** (with `authSource`, percent-encoded), and a **restart** of both.

---
← [How to Enable Access Control and Authentication](02-how-to-enable-access-control-and-authentication.md) | [Section overview](README.md) · [Quick view](notes.md) | [Configure Role-Based Access Control (RBAC)](04-configure-role-based-access-control.md) →
