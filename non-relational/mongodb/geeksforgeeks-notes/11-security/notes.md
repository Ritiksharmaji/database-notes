# Security
> Source topics: GeeksforGeeks MongoDB tutorial, section 11. Notes are in my own words.

This section is about keeping a MongoDB server safe:

| Topic | Question it answers |
|---|---|
| Securing MongoDB | What are all the layers of protection (network, auth, encryption, updates, logs)? |
| Enabling access control / authentication | How do I turn on login and create the first users? |
| Role-based access control (RBAC) | How do I give each user **only** the permissions they need? |

Important words:
- **Authentication** = *who are you?* (proving identity, e.g. username + password).
- **Authorization** = *what may you do?* (permissions, given through **roles**).
- **Access control** = MongoDB's switch that turns **both** on (`security.authorization: enabled`).

Setup used in these notes (my addition):
- My local server does **not** have auth turned on, and I do **not** turn it on here. Turning it on changes the server config, so those steps are `// no-run` or `bash` blocks.
- `db.createUser()`, `db.createRole()`, `db.grantRolesToUser()`, `db.getUser()` etc. work even without auth enabled, so I **run** them on the current test database, with names starting `nosqlnotes_user_` / `nosqlnotes_role_`, and **drop them in the same block**.
- All passwords in these notes are **fake test values**. Never put real passwords in notes or code.

## ===== How to Secure a MongoDB Database =====
Securing MongoDB means combining **access control**, **encryption** and **network limits**, so that nobody can read or change data without permission.

The three core habits:
1. **Turn on authentication** — only verified users can connect and work.
2. **Use role-based access control (RBAC)** — each user gets only the actions they need.
3. **Use strong passwords** for every database user.

### Why securing MongoDB matters
- Stops **unauthorized logins** and break-in attempts.
- Protects **confidential** data of users and the organization.
- Lowers the risk of attacks such as **ransomware** (attackers have wiped open MongoDB servers and left a ransom note).
- Helps meet **laws and standards** such as **GDPR** (EU data privacy) and **HIPAA** (US health data).
- Keeps data **accurate** by blocking tampering and unauthorized changes.

### The layers of defence (my addition)
```
   internet
      │
 ┌────▼─────────────────────────────┐
 │ 1. Firewall / IP allow-list      │  who can even reach the port?
 ├──────────────────────────────────┤
 │ 2. bindIp + non-default port     │  which interfaces does mongod listen on?
 ├──────────────────────────────────┤
 │ 3. TLS encryption                │  can anyone read the traffic?
 ├──────────────────────────────────┤
 │ 4. Authentication (SCRAM / X.509)│  who are you?
 ├──────────────────────────────────┤
 │ 5. Authorization (RBAC roles)    │  what may you do?
 ├──────────────────────────────────┤
 │ 6. Auditing / logs, updates      │  what happened? are known holes patched?
 └──────────────────────────────────┘
          data
```

### Approaches for securing MongoDB

#### 1. Change the default port
- MongoDB listens on **27017** by default, and automated attack bots scan that port all the time.
- Using another port makes the server a little **harder to find**.

Steps:
1. Open `mongod.conf`.
2. In the `net` section, change `port`.
3. Save, and restart the service.

```yaml
# mongod.conf
net:
  port: 28555        # any free port, instead of 27017
```
```bash
sudo service mongod restart          # Linux (older init)
# sudo systemctl restart mongod      # Linux with systemd (my addition)
# brew services restart mongodb-community   # macOS Homebrew (my addition)
```
This is only a **small** extra layer ("security by obscurity"). A port scan still finds it, so **never rely on it alone**.

#### 2. Limit network exposure (bindIp)
- If `mongod` listens on **all** network interfaces, anyone who can reach the machine can try to connect.
- Since MongoDB 3.6, the default is already **localhost only**; it is often opened up by mistake with `bindIp: 0.0.0.0`. (my addition)
- Bind to localhost unless other machines really need access:

```yaml
# mongod.conf
net:
  bindIp: 127.0.0.1
```
Or on the command line:
```bash
mongod --bind_ip localhost
# allow localhost AND one private app-server address
mongod --bind_ip localhost,10.0.0.25
```

You can check what your running server uses (read-only) (my addition):
```javascript
const net = db.serverCmdLineOpts().parsed.net || {};
print("bindIp: " + (net.bindIp || "default (localhost)"));
// result: the server's bindIp setting, e.g. bindIp: 127.0.0.1, ::1  (my Homebrew server)
```

#### 3. Turn on authentication and RBAC
- MongoDB does **not** enable authentication by default.

Steps:
1. Create an **admin user** with `db.createUser()` (while auth is still off, or via the localhost exception).
2. In `mongod.conf`, set `security.authorization` to `enabled`.
3. Restart `mongod`.
4. Give every user roles with the **least privilege** they need.

(Full walk-through in the next topic.)

#### 4. Use TLS/SSL encryption
- By default, data **travelling** between app and server is **not encrypted**; anyone on the network path could read it.

Steps:
1. Get or generate **TLS certificates** (from a CA, or self-signed for tests).
2. Put the certificate paths in `mongod.conf`.
3. Restart.

```yaml
# mongod.conf (modern option names; old names were net.ssl.* — my addition)
net:
  tls:
    mode: requireTLS
    certificateKeyFile: /etc/ssl/mongodb/server.pem     # server certificate + private key
    CAFile: /etc/ssl/mongodb/ca.pem                     # CA that signed client/server certs
```
```bash
# client connects with TLS
mongosh "mongodb://db1.college.test:27017/?tls=true" --tlsCAFile /etc/ssl/mongodb/ca.pem
```
Encryption **at rest** (on disk) is a separate feature: MongoDB Enterprise/Atlas encrypted storage engine, or disk-level encryption. (my addition)

#### 5. Firewalls and IP allow-listing
Let only **trusted IP addresses** reach the MongoDB port.
- **UFW** (Ubuntu's simple firewall) — allow the port only from trusted IPs.
- **iptables** — write your own detailed rules.
- **Cloud / Atlas IP access list** — MongoDB-side list of allowed networks.

```bash
# UFW: allow only the app server, deny the rest (my own example)
sudo ufw allow from 10.0.0.25 to any port 27017 proto tcp
sudo ufw deny 27017/tcp

# iptables equivalent
sudo iptables -A INPUT -p tcp -s 10.0.0.25 --dport 27017 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 27017 -j DROP
```

#### 6. Keep MongoDB updated
- New releases **patch known security holes**.
- Check the official site for the latest **stable** release.
- Update with your package manager, then **restart**.

```bash
# Ubuntu / Debian (the package is "mongodb-org" for official MongoDB packages — my addition)
sudo apt update && sudo apt install --only-upgrade mongodb-org
# CentOS / RHEL
sudo yum update mongodb-org
# macOS Homebrew (my addition)
brew upgrade mongodb-community
# then restart the service
```

#### 7. Turn on audit logging
- Logs show **who did what and when** → helps spot unauthorized access and investigate incidents.

Steps:
1. In `mongod.conf`, set where logs go (`destination`) and the file `path`.
2. Set `logAppend: true`, so a restart **adds** to the file instead of replacing it.
3. **Review** the logs regularly for anything unusual.

```yaml
# mongod.conf — the normal server log
systemLog:
  destination: file
  path: /var/log/mongodb/mongod.log
  logAppend: true
```
Note (my addition): this is the **diagnostic log**. A true **audit log** (a record of every auth event, user change, schema change, ...) is the `auditLog` section, available in **MongoDB Enterprise** and **Atlas** (and in Percona Server for MongoDB):
```yaml
# Enterprise only
auditLog:
  destination: file
  format: JSON
  path: /var/log/mongodb/audit.json
```

### Authentication methods
MongoDB supports **SCRAM-SHA-256**, **X.509 certificates**, and works with **RBAC** for permissions. (LDAP and Kerberos exist in Enterprise — covered in the RBAC topic.)

#### SCRAM-SHA-256
- **Password-based**, using a **challenge–response** exchange (the password itself is never sent over the wire).
- The server stores only **salted, hashed** credentials, not the plain password.
- You create users with a **username and password**.
- It is used once authorization is **enabled** in the config (it is the default mechanism).
- The client gives the credentials in the **connection string** (or mongosh options).

```bash
# user in the "college" db, password asked interactively (safer than putting it in the URI)
mongosh "mongodb://127.0.0.1:27017/college?authSource=college&authMechanism=SCRAM-SHA-256" \
        --username nosqlnotes_user_app
```

#### X.509 certificate authentication
- Uses **TLS digital certificates** to prove identity, for **clients** and **servers**.
- Needs TLS on in `mongod.conf` with the **server certificate** and **private key** paths.
- A client must show a **valid certificate** to connect.

```bash
# the user name is the certificate's subject; it is created in the special $external database
mongosh "mongodb://db1.college.test:27017/?tls=true&authMechanism=MONGODB-X509" \
        --tlsCertificateKeyFile /etc/ssl/clients/reportApp.pem \
        --tlsCAFile /etc/ssl/mongodb/ca.pem
```
```javascript
// no-run
// creating an X.509 user (needs a real certificate subject)
db.getSiblingDB("$external").createUser({
  user: "CN=reportApp,OU=Apps,O=College,C=IN",
  roles: [{ role: "read", db: "college" }]
});
```

#### X.509 server authentication
- The **client checks the server's certificate**, which must be signed by a **trusted CA**.
- This prevents **man-in-the-middle** attacks and connecting to a **fake server**.

#### X.509 client authentication
- The **client presents a certificate** when connecting.
- The server **checks it** before allowing access.
- Only **trusted clients** (that hold a valid certificate) get in.

#### X.509 member authentication
- Secures traffic **inside** a cluster: replica set members, shards, config servers and `mongos` routers **prove themselves to each other** with certificates.
- Builds **mutual trust**: only verified cluster members can talk to each other.

```yaml
# mongod.conf on every member (my addition)
security:
  clusterAuthMode: x509
net:
  tls:
    mode: requireTLS
    certificateKeyFile: /etc/ssl/mongodb/member.pem
    CAFile: /etc/ssl/mongodb/ca.pem
```
(The simpler alternative for internal auth is a shared **keyFile**: `security.keyFile: /etc/mongodb/keyfile`. — my addition)

#### Restrict member source IPs
- Allow-list the IPs of each cluster member (network config and firewall).
- Use **firewall rules or network ACLs** that allow only approved IP ranges.
- Cluster members should only talk to **trusted** sources.
- Block unknown devices from reaching the nodes.

MongoDB can also restrict **where a user may log in from** with `authenticationRestrictions` (my addition):
```javascript
if (db.getUser("nosqlnotes_user_report")) db.dropUser("nosqlnotes_user_report");
db.createUser({
  user: "nosqlnotes_user_report",
  pwd: "test-only-Pass-111",
  roles: [{ role: "read", db: db.getName() }],
  authenticationRestrictions: [{ clientSource: ["10.0.0.0/24"] }]   // may log in only from this subnet
});
printjson(db.getUser("nosqlnotes_user_report", { showAuthenticationRestrictions: true }).authenticationRestrictions);
// result: [ { clientSource: [ '10.0.0.0/24' ] } ]
db.dropUser("nosqlnotes_user_report");
```

#### Role-based access control
- Enforces **least privilege**.
- Define roles such as **read-only**, **read-write** and **admin** with exact permissions.
- Give roles according to the person's **job**.
- Limit access to specific **databases, collections and actions**.
- Fewer extra privileges = less damage if an account is stolen.

### SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `listen_addresses` in `postgresql.conf` | `net.bindIp` |
| `pg_hba.conf` (who may connect from where, how) | firewall + `bindIp` + `authenticationRestrictions` |
| `password_encryption = scram-sha-256` | SCRAM-SHA-256 (default) |
| `ssl = on`, `ssl_cert_file` | `net.tls.*` |
| `pgaudit` extension | `auditLog` (Enterprise/Atlas) |

### One line to remember
Security is **layers**: firewall + `bindIp` → **TLS** → **authentication** → **least-privilege roles** → **logs and updates**; changing the port alone is not security.

## ===== How to Enable Access Control and Authentication =====
Access control makes MongoDB **check who you are** and **what you may do** for every operation.

- With authentication on, only **verified** users and apps get in.
- **RBAC** gives each user the **least** privilege needed.
- Permissions can be limited to particular **databases, collections and actions**.
- This protects sensitive data and reduces accidental or malicious changes.

The steps must be done **in order** (create users **before** turning auth on, or you lock yourself out — unless you use the localhost exception).

### Step 1: Start MongoDB
Start the server and connect with **mongosh**:
```bash
mongod --dbpath /data/college-db        # or start the installed service
mongosh                                 # connects to mongodb://127.0.0.1:27017
```

### Step 2: Create a database and add documents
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

### Step 3: Create users with roles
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

### Step 4: Turn on authentication in the config file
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

### Step 5: Test and log in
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

### Summary
After logging in, the user can work with the documents their roles allow. That proves authentication and access control are working.

### One line to remember
**Create users first → `security.authorization: enabled` → restart → `db.auth()`**; without login every command fails with *requires authentication*.

## ===== How to Enable Authentication on MongoDB =====
This topic is the same task with **seven** steps: the five above, plus connecting your **application**. The benefits are the same: only verified users, least privilege, access limited to databases/collections/actions, and protection from unauthorized changes.

### Step 1: Start MongoDB
Start `mongod` and make sure it is running:
```bash
mongod --dbpath /data/college-db
```

### Step 2: Create a database and add documents
```javascript
// no-run
use college
db.createCollection("courses");
db.courses.insertOne({ title: "DBMS", credits: 4 });
```
(Compass can do this too.)

### Step 3: Create users with roles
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

### Step 4: Enable authentication in the config file
Add the `security` section to `mongod.conf` (on Windows, `mongod.cfg` in the server's `bin` folder), save, and restart the service (Windows: Services panel).
```yaml
security:
  authorization: enabled
```

### Step 5: Log in with the new user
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

### Step 6: Put the connection URL in the app's config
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

### Step 7: Restart the application
Restart the app so it reads the new configuration and connects with the credentials.

### The localhost exception
- If access control is **on** but **no users exist yet**, MongoDB lets you connect **from localhost without a password**.
- This exists so you can create the **first admin user** in the `admin` database.
- As soon as the first user is created, the exception **turns off**.
- After that, all user management needs you to log in as a **user administrator**.

```
 auth enabled, 0 users ──▶ connect from localhost (no password)
                         ──▶ create first user in "admin"
                         ──▶ exception closes ──▶ everyone must log in
```

### One line to remember
Auth on = users in `mongod`, **credentials in the app's URI** (with `authSource`, percent-encoded), and a **restart** of both.

## ===== Configure Role-Based Access Control (RBAC) =====
MongoDB protects data with **authentication** (who you are) plus **RBAC** (what you may do).
- **Authentication** checks identity before any access.
- With RBAC, permissions are **not** given directly to users on each collection. Instead, **roles** hold privileges (actions on resources at database or collection level), and users get roles.
- **Default mechanism**: **SCRAM-SHA-256** (username + password).
- **Other mechanisms**: **X.509** certificates, **LDAP** and **Kerberos** (LDAP and Kerberos need MongoDB Enterprise or Atlas — my addition).

### How RBAC fits together
```
   USER ──has──▶ ROLE(S) ──contain──▶ PRIVILEGES
                   │                   = resource + actions
                   │                     { db: "college", collection: "marks" } + ["find","update"]
                   └──can inherit──▶ other ROLES
```
- Authorization in MongoDB is based on **RBAC**.
- A user's permissions come **only from the roles** they have.
- A role says **which actions** are allowed on **which resources**.
- **Built-in roles** cover common admin and app needs.
- **Custom (user-defined) roles** give fine-grained permissions.
- Roles can apply at **database** or **collection** level.
- **Role inheritance**: a role can include other roles.
- A user can have **many roles**, across many databases.
- **Separation of privileges**: keep admin tasks apart from app data access.

### Built-in roles
#### Database user roles (my addition — the basic ones every app uses)
| Role | Allows |
|---|---|
| `read` | read all non-system collections in the db |
| `readWrite` | `read` + insert, update, delete, create/drop collections and indexes |

#### Database administration roles
| Role | Allows |
|---|---|
| **dbAdmin** | admin tasks on one db: collection/index management, stats — **not** reading data or managing users |
| **userAdmin** | create, drop and manage **users and roles** on one db |
| **dbOwner** | everything on one db (`readWrite` + `dbAdmin` + `userAdmin`) (my addition) |
| **clusterAdmin** | cluster-wide management (shards, replica sets, monitoring, backup/restore operations) — see below |
| **backup** | take backups |

#### Cluster administration roles (defined in `admin`)
| Role | Allows |
|---|---|
| **clusterBackup** | back up the whole cluster (as listed on the page — in practice the built-in role is called **`backup`** — my correction) |
| **clusterRestore** | restore to the whole cluster (in practice: **`restore`** — my correction) |
| **clusterAdmin** | full cluster administration: `clusterManager` + `clusterMonitor` + `hostManager` |
| **clusterMonitor** | **read-only** access to cluster metrics and status (replica sets, sharding) — good for monitoring tools |
| `clusterManager`, `hostManager` | manage and monitor the cluster / individual servers (my addition) |

#### Backup and restore roles
| Role | Allows |
|---|---|
| **backup** | the minimum privileges to back up data (e.g. with `mongodump`) |
| **restore** | the privileges to restore data (e.g. with `mongorestore`) |

#### All-database roles (my addition)
`readAnyDatabase`, `readWriteAnyDatabase`, `userAdminAnyDatabase`, `dbAdminAnyDatabase` — the same as the single-db roles, but for **every** database. Created in `admin`.

#### Superuser role
| Role | Allows |
|---|---|
| **root** | **any action on any resource** — use only for emergencies |

Listing the built-in roles available on a normal database (read-only, runnable) (my addition):
```javascript
printjson(db.runCommand({ rolesInfo: 1, showBuiltinRoles: true }).roles.map(r => r.role).sort());
// result: [ 'dbAdmin', 'dbOwner', 'enableSharding', 'read', 'readWrite', 'userAdmin' ]
```
The cluster and "AnyDatabase" roles only exist in the `admin` database:
```javascript
// no-run
db.getSiblingDB("admin").runCommand({ rolesInfo: 1, showBuiltinRoles: true }).roles.map(r => r.role)
// [ '__queryableBackup', '__system', 'backup', 'clusterAdmin', 'clusterManager', 'clusterMonitor',
//   'dbAdmin', 'dbAdminAnyDatabase', 'dbOwner', 'directShardOperations', 'enableSharding', 'hostManager',
//   'read', 'readAnyDatabase', 'readWrite', 'readWriteAnyDatabase', 'restore', 'root', 'searchCoordinator',
//   'userAdmin', 'userAdminAnyDatabase' ]   (exact list varies by version)
```

### Creating a user-defined role
#### Step 1: Define the role
Decide exactly what it must allow, then switch to the database and call `db.createRole()`:
- **role** — the name.
- **privileges** — a list; each item has a **resource** (`{ db, collection }`) and **actions** (e.g. `find`, `insert`, `update`). An **empty collection name** `""` means **all collections** in that db.
- **roles** — other roles to **inherit** (can be empty).

#### Step 2: Give the role to a user
`db.grantRolesToUser(user, [ ... ])`.

```javascript
// clean up from any earlier run
if (db.getUser("nosqlnotes_user_teacher")) db.dropUser("nosqlnotes_user_teacher");
if (db.getRole("nosqlnotes_role_marks_entry")) db.dropRole("nosqlnotes_role_marks_entry");

// Step 1: a role that may read all collections, and add/change marks only
db.createRole({
  role: "nosqlnotes_role_marks_entry",
  privileges: [
    { resource: { db: db.getName(), collection: "" },      actions: ["find"] },             // all collections
    { resource: { db: db.getName(), collection: "marks" }, actions: ["insert", "update"] }  // one collection
  ],
  roles: []
});

// a user that starts with no roles
db.createUser({ user: "nosqlnotes_user_teacher", pwd: "test-only-Teach-123", roles: [] });

// Step 2: give the role
db.grantRolesToUser("nosqlnotes_user_teacher", [{ role: "nosqlnotes_role_marks_entry", db: db.getName() }]);

printjson(db.getUser("nosqlnotes_user_teacher").roles.map(r => r.role));
// result: [ 'nosqlnotes_role_marks_entry' ]

// see the privileges inside the role
const role = db.getRole("nosqlnotes_role_marks_entry", { showPrivileges: true });
role.privileges.forEach(p => print((p.resource.collection || "(all)") + " -> " + p.actions.join(",")));
// result:
// (all) -> find
// marks -> insert,update

db.dropUser("nosqlnotes_user_teacher");
db.dropRole("nosqlnotes_role_marks_entry");
print(db.getUser("nosqlnotes_user_teacher"));
// result: null
```

### Role inheritance (my addition)
A role can **contain** other roles. Here a "senior" role = the built-in `read` + its own extra privilege.
```javascript
if (db.getRole("nosqlnotes_role_senior")) db.dropRole("nosqlnotes_role_senior");

db.createRole({
  role: "nosqlnotes_role_senior",
  privileges: [{ resource: { db: db.getName(), collection: "notices" }, actions: ["insert", "remove"] }],
  roles: [{ role: "read", db: db.getName() }]               // inherits "read"
});

const r = db.getRole("nosqlnotes_role_senior", { showPrivileges: true });
printjson(r.inheritedRoles.map(x => x.role));
// result: [ 'read' ]
print(r.inheritedPrivileges.some(p => p.actions.includes("find")));   // "find" came from read
// result: true

db.dropRole("nosqlnotes_role_senior");
```

### Changing an existing user's access
#### Step 1: See the current roles
`db.getUser("name")` shows the user's roles.

#### Step 2: Change the roles
- `db.grantRolesToUser()` — **add** roles.
- `db.revokeRolesFromUser()` — **remove** roles.

#### Step 3: Check the change
Run `db.getUser()` again and confirm the role list.

```javascript
if (db.getUser("nosqlnotes_user_ravi")) db.dropUser("nosqlnotes_user_ravi");
db.createUser({ user: "nosqlnotes_user_ravi", pwd: "test-only-Ravi-123", roles: [{ role: "read", db: db.getName() }] });

// Step 1: current roles
printjson(db.getUser("nosqlnotes_user_ravi").roles.map(r => r.role));
// result: [ 'read' ]

// Step 2a: promote Ravi: add readWrite
db.grantRolesToUser("nosqlnotes_user_ravi", [{ role: "readWrite", db: db.getName() }]);
printjson(db.getUser("nosqlnotes_user_ravi").roles.map(r => r.role).sort());
// result: [ 'read', 'readWrite' ]

// Step 2b: read is now redundant: remove it
db.revokeRolesFromUser("nosqlnotes_user_ravi", [{ role: "read", db: db.getName() }]);

// Step 3: verify
printjson(db.getUser("nosqlnotes_user_ravi").roles.map(r => r.role));
// result: [ 'readWrite' ]

db.dropUser("nosqlnotes_user_ravi");
```

Other user/role helpers (my addition):
| Helper | Does |
|---|---|
| `db.updateUser(name, { roles: [...] })` | **replace** the whole role list |
| `db.changeUserPassword(name, pwd)` | set a new password |
| `db.grantPrivilegesToRole()` / `db.revokePrivilegesFromRole()` | change what a custom role allows |
| `db.getUsers()` / `db.getRoles()` | list users / custom roles of the db |
| `db.dropUser()` / `db.dropRole()` | delete them |

```javascript
if (db.getUser("nosqlnotes_user_neha")) db.dropUser("nosqlnotes_user_neha");
db.createUser({ user: "nosqlnotes_user_neha", pwd: "test-only-Neha-123", roles: [{ role: "readWrite", db: db.getName() }] });

db.updateUser("nosqlnotes_user_neha", { roles: [{ role: "read", db: db.getName() }] });   // replace list
db.changeUserPassword("nosqlnotes_user_neha", "test-only-Neha-456");
printjson(db.getUser("nosqlnotes_user_neha").roles.map(r => r.role));
// result: [ 'read' ]

db.dropUser("nosqlnotes_user_neha");
```

### Connecting with the right privileges
#### Step 1: Start the shell with credentials
`-u` = username, `-p` = password (leave it empty to be asked), `--authenticationDatabase` = the db where the user lives.
```bash
mongosh -u siteAdmin -p --authenticationDatabase admin
```
(The old `mongo` shell is replaced by **`mongosh`**.)

#### Step 2: Authenticate inside the shell (if you didn't in step 1)
```javascript
// no-run
use admin
db.auth("siteAdmin", passwordPrompt())
```

#### Step 3: Switch to the target database
```javascript
// no-run
use college
```

#### Step 4: Check the access
```javascript
// no-run
db.students.find()                       // works if your roles allow "find" here
db.runCommand({ connectionStatus: 1 })   // shows your user and roles (my addition)
```

### SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `CREATE USER app WITH PASSWORD '...'` | `db.createUser({ user, pwd, roles })` |
| `CREATE ROLE marks_entry` | `db.createRole({ role, privileges, roles })` |
| `GRANT SELECT ON ALL TABLES IN SCHEMA s TO r` | privilege `{ resource: { db, collection: "" }, actions: ["find"] }` |
| `GRANT INSERT, UPDATE ON marks TO r` | privilege on `{ collection: "marks" }` with `["insert","update"]` |
| `GRANT r TO app` | `db.grantRolesToUser("app", [r])` |
| `REVOKE r FROM app` | `db.revokeRolesFromUser("app", [r])` |
| `\du` | `db.getUsers()` |
| superuser | `root` |
| `pg_read_all_data` | `readAnyDatabase` |

### One line to remember
Users get **roles**, roles hold **privileges** (resource + actions) and can **inherit** other roles; give each user the **smallest** set that does the job.

### One line to remember
Lock the **network** (firewall, `bindIp`, TLS), turn on **authentication** (`security.authorization: enabled`), and give every user **least-privilege roles** — and keep the server **updated** and **logged**.

**Practice question 1:** You turned on `security.authorization: enabled` and restarted, but you forgot to create any user. Are you locked out?
<details><summary>Answer</summary>

No. The **localhost exception** lets you connect from the same machine without a password **while no users exist**. Create the first admin user in the `admin` database (for example with `userAdminAnyDatabase` or `root`); after that the exception closes and everyone must log in.
</details>

**Practice question 2:** A reporting tool must read the `marks` collection only, and nothing else. Create a role and a user for it (on the current test database) and show the user's roles.
<details><summary>Answer</summary>

```javascript
if (db.getUser("nosqlnotes_user_reports")) db.dropUser("nosqlnotes_user_reports");
if (db.getRole("nosqlnotes_role_marks_read")) db.dropRole("nosqlnotes_role_marks_read");

db.createRole({
  role: "nosqlnotes_role_marks_read",
  privileges: [{ resource: { db: db.getName(), collection: "marks" }, actions: ["find"] }],
  roles: []
});
db.createUser({
  user: "nosqlnotes_user_reports",
  pwd: "test-only-Rep-123",
  roles: [{ role: "nosqlnotes_role_marks_read", db: db.getName() }]
});
printjson(db.getUser("nosqlnotes_user_reports").roles.map(r => r.role));
// result: [ 'nosqlnotes_role_marks_read' ]

db.dropUser("nosqlnotes_user_reports");
db.dropRole("nosqlnotes_role_marks_read");
```
The built-in `read` role would be too wide — it allows reading **every** collection in the database.
</details>

**Practice question 3:** Your app's password is `Karan@db#1`. The connection fails with a parse error. Why, and what is the fix?
<details><summary>Answer</summary>

`@` and `#` have special meanings in a URI (`@` separates credentials from the host, `#` starts a fragment). **Percent-encode** the password: `Karan%40db%231`, e.g. `mongodb://collegeApp:Karan%40db%231@127.0.0.1:27017/college?authSource=college`. (Better: keep the URI in an environment variable, not in code.)
</details>

**Practice question 4:** What is the difference between `userAdmin` and `readWrite`? Can a `userAdmin` user read the students' data?
<details><summary>Answer</summary>

`readWrite` lets a user **read and change data** in a database. `userAdmin` lets a user **create and manage users and roles** in that database, but **not** read data directly. However, a `userAdmin` can grant **itself** `read`, so in practice it is a powerful account and must be protected.
</details>
