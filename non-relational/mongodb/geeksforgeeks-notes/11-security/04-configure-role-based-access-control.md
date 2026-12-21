# Configure Role-Based Access Control (RBAC)
> Part of **Security** (GeeksforGeeks MongoDB tutorial, section 11). Notes are in my own words.

MongoDB protects data with **authentication** (who you are) plus **RBAC** (what you may do).
- **Authentication** checks identity before any access.
- With RBAC, permissions are **not** given directly to users on each collection. Instead, **roles** hold privileges (actions on resources at database or collection level), and users get roles.
- **Default mechanism**: **SCRAM-SHA-256** (username + password).
- **Other mechanisms**: **X.509** certificates, **LDAP** and **Kerberos** (LDAP and Kerberos need MongoDB Enterprise or Atlas — my addition).

## How RBAC fits together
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

## Built-in roles
### Database user roles (my addition — the basic ones every app uses)
| Role | Allows |
|---|---|
| `read` | read all non-system collections in the db |
| `readWrite` | `read` + insert, update, delete, create/drop collections and indexes |

### Database administration roles
| Role | Allows |
|---|---|
| **dbAdmin** | admin tasks on one db: collection/index management, stats — **not** reading data or managing users |
| **userAdmin** | create, drop and manage **users and roles** on one db |
| **dbOwner** | everything on one db (`readWrite` + `dbAdmin` + `userAdmin`) (my addition) |
| **clusterAdmin** | cluster-wide management (shards, replica sets, monitoring, backup/restore operations) — see below |
| **backup** | take backups |

### Cluster administration roles (defined in `admin`)
| Role | Allows |
|---|---|
| **clusterBackup** | back up the whole cluster (as listed on the page — in practice the built-in role is called **`backup`** — my correction) |
| **clusterRestore** | restore to the whole cluster (in practice: **`restore`** — my correction) |
| **clusterAdmin** | full cluster administration: `clusterManager` + `clusterMonitor` + `hostManager` |
| **clusterMonitor** | **read-only** access to cluster metrics and status (replica sets, sharding) — good for monitoring tools |
| `clusterManager`, `hostManager` | manage and monitor the cluster / individual servers (my addition) |

### Backup and restore roles
| Role | Allows |
|---|---|
| **backup** | the minimum privileges to back up data (e.g. with `mongodump`) |
| **restore** | the privileges to restore data (e.g. with `mongorestore`) |

### All-database roles (my addition)
`readAnyDatabase`, `readWriteAnyDatabase`, `userAdminAnyDatabase`, `dbAdminAnyDatabase` — the same as the single-db roles, but for **every** database. Created in `admin`.

### Superuser role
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

## Creating a user-defined role
### Step 1: Define the role
Decide exactly what it must allow, then switch to the database and call `db.createRole()`:
- **role** — the name.
- **privileges** — a list; each item has a **resource** (`{ db, collection }`) and **actions** (e.g. `find`, `insert`, `update`). An **empty collection name** `""` means **all collections** in that db.
- **roles** — other roles to **inherit** (can be empty).

### Step 2: Give the role to a user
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

## Role inheritance (my addition)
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

## Changing an existing user's access
### Step 1: See the current roles
`db.getUser("name")` shows the user's roles.

### Step 2: Change the roles
- `db.grantRolesToUser()` — **add** roles.
- `db.revokeRolesFromUser()` — **remove** roles.

### Step 3: Check the change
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

## Connecting with the right privileges
### Step 1: Start the shell with credentials
`-u` = username, `-p` = password (leave it empty to be asked), `--authenticationDatabase` = the db where the user lives.
```bash
mongosh -u siteAdmin -p --authenticationDatabase admin
```
(The old `mongo` shell is replaced by **`mongosh`**.)

### Step 2: Authenticate inside the shell (if you didn't in step 1)
```javascript
// no-run
use admin
db.auth("siteAdmin", passwordPrompt())
```

### Step 3: Switch to the target database
```javascript
// no-run
use college
```

### Step 4: Check the access
```javascript
// no-run
db.students.find()                       // works if your roles allow "find" here
db.runCommand({ connectionStatus: 1 })   // shows your user and roles (my addition)
```

## SQL ↔ MongoDB (my addition)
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

---
← [How to Enable Authentication on MongoDB](03-how-to-enable-authentication-on-mongodb.md) | [Section overview](README.md) · [Quick view](notes.md)
