# Security — quick view
> Source topics: GeeksforGeeks MongoDB tutorial, section 11. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with config files and mongosh examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [How to secure a MongoDB database](01-how-to-secure-a-mongodb-database.md) | Layers: firewall, `bindIp`, TLS, authentication (SCRAM / X.509), RBAC, logs and updates. |
| 02 | [Enable access control and authentication](02-how-to-enable-access-control-and-authentication.md) | Create users first, set `security.authorization: enabled`, restart, log in with `db.auth()`. |
| 03 | [Enable authentication on MongoDB](03-how-to-enable-authentication-on-mongodb.md) | The same steps plus app connection URL, and the localhost exception for the first user. |
| 04 | [Role-based access control (RBAC)](04-configure-role-based-access-control.md) | Users get roles, roles hold privileges (resource + actions) and can inherit roles. |

## The layers of defence

```
 internet
    │
 1. firewall / IP allow-list        who can reach the port?
 2. bindIp + non-default port       which interfaces does mongod listen on?
 3. TLS                             can anyone read the traffic?
 4. authentication (SCRAM / X.509)  who are you?
 5. authorization (RBAC roles)      what may you do?
 6. logs, auditing, updates         what happened? holes patched?
    │
  data
```

## Syntax cheat sheet

```yaml
# mongod.conf
net:
  port: 27017            # change from the default if you want
  bindIp: 127.0.0.1      # never 0.0.0.0 on an open network
  tls:
    mode: requireTLS
security:
  authorization: enabled # auth is OFF by default
```

```javascript
// no-run  (templates)
use admin
db.createUser({ user: "siteAdmin", pwd: passwordPrompt(),
                roles: [ { role: "userAdminAnyDatabase", db: "admin" } ] })
use college
db.createUser({ user: "collegeApp", pwd: passwordPrompt(),
                roles: [ { role: "readWrite", db: "college" } ] })
db.auth("collegeApp", passwordPrompt())

db.createRole({ role: "marksEntry",
  privileges: [ { resource: { db: "college", collection: "marks" },
                  actions: ["find", "update"] } ],
  roles: [] })                                   // roles to inherit
db.grantRolesToUser("teacher", [ { role: "marksEntry", db: "college" } ])
db.revokeRolesFromUser("ravi", [ { role: "read", db: "college" } ])
db.getUser("teacher")                            // check the roles
```

```bash
mongosh "mongodb://127.0.0.1:27017/college" --username collegeApp --authenticationDatabase college
sudo systemctl restart mongod        # Linux, after editing mongod.conf
```

## Built-in roles

| Role | Allows |
|---|---|
| `read` / `readWrite` | read one db / read + write one db |
| `dbAdmin` | collections, indexes, stats on one db — **not** reading data or users |
| `userAdmin` | manage users and roles on one db |
| `dbOwner` | everything on one db |
| `clusterAdmin` / `clusterMonitor` | manage / read-only monitor the cluster |
| `backup` / `restore` | `mongodump` / `mongorestore` |
| `root` | anything — emergencies only |

| Mechanism | Idea |
|---|---|
| **SCRAM-SHA-256** | default; username + password, challenge–response, salted hash stored |
| **X.509** | certificates for clients, servers and replica-set members |
| **LDAP / Kerberos** | Enterprise or Atlas only |

## Traps to remember

- **Create users before turning auth on**, or rely on the **localhost exception** (no users yet → connect from localhost to create the first admin; it closes after that).
- **Restart `mongod`** after editing the config, or auth is still off.
- **Log in against the right database:** `--authenticationDatabase` is where the user was created.
- **`bindIp: 0.0.0.0`** exposes the server to everyone; default is localhost only.
- **Least privilege:** give apps `readWrite` on one db, not `root`.
- **Normal logs are not an audit log;** the real `auditLog` is Enterprise / Atlas.
- **Do not put passwords in the URI** when you can use `passwordPrompt()`.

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
