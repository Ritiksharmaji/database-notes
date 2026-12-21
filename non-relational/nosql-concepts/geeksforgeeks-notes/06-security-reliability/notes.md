# NoSQL Security and Reliability
> Source topics: GeeksforGeeks NoSQL tutorial, section 6. Notes are in my own words.

This section covers how to **protect** a MongoDB database and how to **get data back** after a disaster:

| Topic | Question it answers |
|---|---|
| **Enabling authentication** | How do I make MongoDB ask "who are you?" and limit what each user can do? |
| **Authentication mechanisms** | Which methods can prove a user's identity (SCRAM, x.509, AWS IAM, LDAP, Kerberos)? |
| **Encrypting data** | How do I protect data on disk, on the network, and even from the DBA? |
| **Backup and restoration** | How do I copy data safely and restore it (`mongodump` / `mongorestore`)? |

Three words to keep apart (my addition):

| Word | Question | MongoDB feature |
|---|---|---|
| **Authentication** | *Who* are you? | users + mechanisms (SCRAM, x.509 ...) |
| **Authorization** | *What* may you do? | **roles** (RBAC) |
| **Encryption** | Can someone who steals the bytes read them? | TLS, encrypted storage, client-side field encryption |

Safety note for these notes: the local practice servers run **without** authentication, and these notes do **not** turn it on. The runnable blocks create throw-away users named `nosqlnotes_user_*` on the current test database and drop them again in the same block. Config-file changes are shown as `yaml` / `bash` blocks only.

## ===== Enabling Authentication in MongoDB =====
**Access control** makes MongoDB check each user's **identity** (authentication) and then allow only what that user's **roles** permit (authorization). Benefits:

- Only **verified** users and applications can connect and work.
- **Role-based access control (RBAC)** gives each user only the permissions they need (**least privilege**).
- Actions can be limited to specific **databases**, **collections** and **operations**.
- Sensitive data is protected, and **unauthorized or harmful changes** become much less likely.

Important default: a fresh MongoDB install has authentication **turned off**. Anyone who can reach the port can read and change everything. (Since 3.6 MongoDB binds to `localhost` only by default, which limits the damage, but you must still enable auth before opening it to a network. (my addition))

Follow the steps **in order**.

### Step 1: Start MongoDB
Start the server (`mongod`). On Windows you can run it from the command prompt or as a service; on macOS with Homebrew it usually runs as a service (my addition).

```bash
# no-run
mongod --dbpath /data/db                  # start by hand (foreground)
brew services start mongodb-community     # macOS Homebrew service (my addition)
```

### Step 2: Create a database and add documents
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

### Step 3: Create users with proper roles
Create users according to their **job**. Do not give an application more power than it needs.

#### An administrator user (in the `admin` database)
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

#### An application user (in the app's database)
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

### Step 4: Turn on authentication in the config file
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

### Step 5: Log in with the new user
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

### Step 6: Put the credentials in the application's connection URI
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

### Step 7: Restart the application
Restart the app so it uses the new configuration and connection string.

### The localhost exception
When access control is **on** but **no users exist yet**, MongoDB allows a connection from **localhost** without logging in, so that you can create the **first** user (in the `admin` database). As soon as the **first user exists**, this exception **closes**. After that, all user management needs a logged-in user administrator.

So a safe order is (my addition): (1) start with auth enabled, (2) connect from localhost, (3) create the admin user, (4) log in as admin and create the other users.

### One line to remember
Create an admin user and least-privilege app users, set `security.authorization: enabled`, restart, and connect with `user:password@host/db?authSource=...` (password percent-encoded).

## ===== Authentication Mechanisms in MongoDB =====
**Authentication** proves the identity of a user or application **before** it can use the database. It:
- confirms **who** is connecting,
- stops **unauthorized** reading and changing of data,
- offers **several mechanisms** for different security needs,
- works **together with RBAC** (after you prove who you are, roles decide what you can do).

### The mechanisms

| Mechanism | How identity is proved | Status |
|---|---|---|
| **SCRAM-SHA-256** | password, salted challenge-response with SHA-256 | **default** since MongoDB 4.0 |
| **SCRAM-SHA-1** | same idea with SHA-1 | default **before** 4.0; still supported, not recommended |
| **MONGODB-CR** | old challenge-response | deprecated in 3.6, **removed** in 4.0 |
| **MONGODB-AWS** | AWS IAM credentials (access key / secret / session token, or an IAM role) | 4.4+ |
| **MONGODB-X509** | a TLS **client certificate** signed by a trusted CA | Community + Enterprise |
| **LDAP** (`PLAIN`) and **Kerberos** (`GSSAPI`) | company directory / single sign-on | **Enterprise** (and Atlas) only (my addition: edition) |
| **MONGODB-OIDC** | tokens from an identity provider (OpenID Connect) | 7.0+, Enterprise/Atlas (my addition) |

#### SCRAM (Salted Challenge Response Authentication Mechanism)
SCRAM is the **default**. The password is **never sent** over the network. Instead:

```
 Client                                   Server (stores salt + salted hash only)
   │ 1. "I am schoolApp" + client nonce  ─►│
   │◄─ 2. salt, iteration count, server nonce
   │ 3. proof = HMAC(salted password, all the messages) ─►│
   │                                       │ 4. checks the proof with the stored hash
   │◄─ 5. server signature (client checks the SERVER too) │
```

- The server stores only a **salted, hashed** form of the password.
- Both sides prove they know the secret (**mutual** authentication). (my addition)

**SCRAM-SHA-256** (default since 4.0) uses SHA-256 and is stronger than **SCRAM-SHA-1**. SCRAM-SHA-1 was the default before 4.0; it still works for old systems but should not be chosen for new ones.

How you pick the mechanism in practice (my own examples instead of driver code):

```bash
# no-run
# mongosh / any driver: in the connection string
mongosh "mongodb://schoolApp@db.example.com:27017/school?authSource=school&authMechanism=SCRAM-SHA-256"
```

```javascript
// no-run
// Node.js driver (my addition)
const { MongoClient } = require("mongodb");
const client = new MongoClient("mongodb://db.example.com:27017", {
  auth: { username: "schoolApp", password: process.env.SCHOOL_DB_PASSWORD },
  authSource: "school",
  authMechanism: "SCRAM-SHA-256"
});
```

You can also choose which SCRAM versions a **user** supports. Runnable:

```javascript
db.createUser({
  user: "nosqlnotes_user_sha256",
  pwd: "Test-Only-Pass-3",
  roles: [ { role: "read", db: db.getName() } ],
  mechanisms: [ "SCRAM-SHA-256" ]          // no SHA-1 credentials stored
});
printjson(db.getUser("nosqlnotes_user_sha256").mechanisms);
// result: [ 'SCRAM-SHA-256' ]
printjson(db.dropUser("nosqlnotes_user_sha256"));
// result: { ok: 1 }

// Which mechanisms does this server accept?
printjson(db.adminCommand({ getParameter: 1, authenticationMechanisms: 1 }).authenticationMechanisms);
// result: [ 'MONGODB-X509', 'SCRAM-SHA-1', 'SCRAM-SHA-256' ]
```

#### MONGODB-CR (removed)
An old challenge-response method. It was **deprecated in 3.6** and **removed in 4.0**. If an old app still asks for it, move it to **SCRAM-SHA-256** (or at least SCRAM-SHA-1).

#### MONGODB-AWS
Lets users and apps log in with **AWS IAM** credentials (MongoDB 4.4+). The **access key ID** is used as the user name and the **secret access key** as the password (plus a session token for temporary credentials). Best for apps running **on AWS** (EC2, Lambda, ECS) talking to **MongoDB Atlas**: no database password to store at all. (my addition: the Atlas/no-password point)

```bash
# no-run
# credentials come from the environment / IAM role, not from the URI
mongosh "mongodb+srv://cluster0.example.mongodb.net/?authSource=%24external&authMechanism=MONGODB-AWS"
```

#### X.509 certificate authentication
The client proves its identity with a **TLS client certificate** signed by a **Certificate Authority (CA)** the server trusts. The certificate's **subject** (for example `CN=schoolApp,OU=apps,O=Example`) is the user name. It needs TLS to be set up (see the encryption topic). Common in **enterprise** setups and for **cluster members** proving themselves to each other.

```bash
# no-run
# the user is created in the special $external database, named after the certificate subject:
#   db.getSiblingDB("$external").createUser({ user: "CN=schoolApp,OU=apps,O=Example", roles: [...] })
mongosh "mongodb://db.example.com:27017/?authMechanism=MONGODB-X509&tls=true" \
  --tlsCAFile /etc/ssl/mongo/ca.pem \
  --tlsCertificateKeyFile /etc/ssl/mongo/schoolApp.pem
```

### Setting up authentication
Turn on access control and the mechanism settings in the server config:
1. Open **`mongod.conf`** (in the install/config directory).
2. Add the security settings in **YAML** format.
3. **Save** the file.
4. **Restart** MongoDB.

The page does not list the keys; these are the real ones (my addition):

```yaml
# no-run: example mongod.conf
security:
  authorization: enabled                       # turn on access control
setParameter:
  authenticationMechanisms: SCRAM-SHA-256,MONGODB-X509   # allow only these
net:
  tls:
    mode: requireTLS                           # needed for X.509
    certificateKeyFile: /etc/ssl/mongo/server.pem
    CAFile: /etc/ssl/mongo/ca.pem
```

### Integration with existing systems
- **LDAP**: use the company's central user directory (Active Directory, OpenLDAP).
- **AWS IAM**: cloud identities, no stored database passwords.
- **Kerberos**: **single sign-on (SSO)** inside a company network.
- In general MongoDB fits into **enterprise** security setups.

### Security practices
- Use **strong passwords** (and long random ones for apps).
- Turn on **TLS/SSL** so credentials and data are encrypted on the network.
- **Audit**: watch who accessed what (audit logs; full auditing is an Enterprise feature (my addition)).
- Apply **RBAC** so each user has only the permissions needed.
- Keep MongoDB **patched** with security updates.

### Performance and scalability
- Authentication adds some **processing cost** (SCRAM uses many hash iterations on purpose).
- **Tune** the setup so login does not become a bottleneck (for example, use **connection pooling** so the app logs in once per connection, not per query (my addition)).
- **Load-test** to measure the impact.
- Tune the deployment for **scale** and **efficiency**.

### Real-life use
- Protects **sensitive data** (customer, health, payment data) from unauthorized access.
- Supports **user and role management** in large systems with many teams.
- Strengthens security in **enterprise** and **cloud** deployments.
- More mechanisms and tighter integrations keep being added (OIDC/workload identity is a recent example (my addition)).

### One line to remember
Use **SCRAM-SHA-256** for passwords, **X.509** for certificates, **MONGODB-AWS** on AWS, **LDAP/Kerberos/OIDC** in enterprises; never MONGODB-CR.

## ===== Encrypting MongoDB Data =====
MongoDB can encrypt data in three places:

```
   App (driver)                 network                  mongod server              disk
 +---------------+        +----------------+        +----------------+      +----------------+
 | 3. CLIENT-SIDE|  --->  | 2. IN TRANSIT  |  --->  |                |  --> | 1. AT REST     |
 | field-level   |        | TLS/SSL        |        |  sees only     |      | encrypted      |
 | encryption    |        | encrypts the   |        |  ciphertext    |      | storage engine |
 | (CSFLE / QE)  |        | connection     |        |  for CSFLE     |      | (data files)   |
 +---------------+        +----------------+        +----------------+      +----------------+
```

| Kind | Protects against | Where |
|---|---|---|
| **Encryption at rest** | stolen disks, backups or data files | server, Enterprise (and Atlas) |
| **Encryption in transit** | someone sniffing the network | client ↔ server, all editions |
| **Client-side encryption** | anyone with database access, even DBAs | inside the application/driver |

### Encryption at rest
Data is encrypted **before it is written to disk**. Without the key, the data files are unreadable.
- Provided by the **Encrypted Storage Engine** in **MongoDB Enterprise** (Atlas encrypts at rest by default (my addition)).
- Uses **AES-256**.
- Configured in **`mongod.conf`**.

The page's example puts the encryption options under `storage.wiredTiger.encryption` with `keyId`, `keyFile` and `algorithm: AES256`. Those are **not** the real option names. The real settings live under **`security`** (my correction, from the MongoDB manual):

```yaml
# no-run: MongoDB Enterprise only
storage:
  dbPath: /var/lib/mongodb
security:
  enableEncryption: true
  encryptionCipherMode: AES256-CBC          # or AES256-GCM
  encryptionKeyFile: /etc/mongodb/keyfile   # local key file: OK for testing only
  # production: get the master key from a KMIP key server instead
  # kmip:
  #   serverName: kmip.example.com
  #   serverCAFile: /etc/mongodb/kmip-ca.pem
  #   clientCertificateFile: /etc/mongodb/kmip-client.pem
```

(The journal is always on in modern MongoDB with WiredTiger, so `storage.journal.enabled` is no longer a valid option since 6.1. (my addition))

Community Edition has no encrypted storage engine. Check your edition (runnable):

```javascript
const mods = db.serverBuildInfo().modules;
print(mods.includes("enterprise") ? "Enterprise: encryption at rest available" : "Community: use disk/volume encryption instead");
// result: Community: use disk/volume encryption instead
```

On Community you can still encrypt the **disk** or volume (BitLocker, FileVault, LUKS, encrypted EBS volumes). (my addition)

**Key management:**
- **Rotate** keys regularly.
- Keep keys in an external **Key Management System (KMS)**, not next to the data.
- Cloud KMS options: **AWS KMS**, **Azure Key Vault**, **Google Cloud KMS**.

### Encryption in transit (TLS/SSL)
**TLS** (the modern name for SSL) creates an **encrypted channel** between client and server (and between cluster members), so traffic cannot be read or changed on the way.

Steps:
1. **Create certificates.** Make a CA, a server certificate and (if needed) client certificates, for example with **OpenSSL**. (my addition: a quick self-signed test CA)

```bash
# no-run
openssl req -x509 -newkey rsa:4096 -nodes -days 365 -subj "/CN=Test CA" -keyout ca.key -out ca.pem
openssl req -newkey rsa:4096 -nodes -subj "/CN=db.example.com" -keyout server.key -out server.csr
openssl x509 -req -in server.csr -CA ca.pem -CAkey ca.key -CAcreateserial -days 365 -out server.crt
cat server.key server.crt > server.pem      # mongod wants key + certificate in one PEM file
```

2. **Configure the server** in `mongod.conf`. The page uses the old `net.ssl` options (`mode: requireSSL`, `PEMKeyFile`, `CAFile`). Since MongoDB 4.2 they are **deprecated**; use `net.tls`:

```yaml
# no-run
net:
  port: 27017
  bindIp: 0.0.0.0
  tls:
    mode: requireTLS                       # old: ssl.mode: requireSSL
    certificateKeyFile: /etc/ssl/mongo/server.pem   # old: ssl.PEMKeyFile
    CAFile: /etc/ssl/mongo/ca.pem                   # old: ssl.CAFile
```

3. **Configure the client.** My Node.js version with current option names (the page's `ssl`, `sslValidate`, `sslCA`, `useNewUrlParser`, `useUnifiedTopology` are old or no longer needed):

```javascript
// no-run
const { MongoClient } = require("mongodb");
const client = new MongoClient("mongodb://db.example.com:27017/school", {
  tls: true,
  tlsCAFile: "/etc/ssl/mongo/ca.pem"       // trust our CA
});
client.connect()
  .then(() => console.log("Connected over TLS"))
  .catch(err => console.error("TLS connection failed:", err.message));
```

```bash
# no-run
mongosh "mongodb://db.example.com:27017/school?tls=true" --tlsCAFile /etc/ssl/mongo/ca.pem
```

4. **Distribute the certificates** to every server and client that needs them.
5. **Restart** MongoDB to apply the settings.

### Client-side field level encryption (CSFLE)
**CSFLE** encrypts **chosen fields** (for example a card number or Aadhaar number) **inside the application**, before the data is sent. The server, the backups and even **database administrators** only ever see **ciphertext**. Only applications with access to the keys can decrypt. Good for **highly sensitive** data.

Steps:
1. **Set up a KMS** (AWS KMS, Azure Key Vault, GCP KMS; or a **local** key for testing) to hold the **master key**.
2. **Create a data key** (encrypted by the master key) in a **key vault** collection. (my addition: the page skips creating the data key, which is required)
3. **Decide which fields** to encrypt.
4. **Use the driver's encryption API** to encrypt before insert, decrypt after read.
5. **Store and read** the encrypted values; only authorized clients decrypt.

Two algorithms (my addition):

| Algorithm | Same input → same ciphertext? | Can you query it with `find({ field: value })`? |
|---|---|---|
| `AEAD_AES_256_CBC_HMAC_SHA_512-Deterministic` | yes | **yes** (equality) |
| `AEAD_AES_256_CBC_HMAC_SHA_512-Random` | no | no, but it leaks less |

My example in mongosh, explicit encryption with a **local** test key. It needs the `mongodb-client-encryption` library. The Homebrew build of mongosh on this machine does not include it (`Could not load mongodb-client-encryption package`), so this block is `no-run`; the official mongosh download includes it.

```javascript
// no-run
const localMasterKey = crypto.randomBytes(96);                // test only - real apps use a KMS
const csfle = Mongo("mongodb://127.0.0.1:27017", {
  keyVaultNamespace: "hospital.__keyVault",
  kmsProviders: { local: { key: localMasterKey } },
  bypassAutoEncryption: true                                   // explicit encryption only
});
const keyId = csfle.getKeyVault().createKey("local");          // step 2: data key
const enc = csfle.getClientEncryption();

const secret = enc.encrypt(keyId, "4111-2222-3333-4444",
                           "AEAD_AES_256_CBC_HMAC_SHA_512-Deterministic");
csfle.getDB("hospital").patients.insertOne({ _id: 1, name: "Neha", card: secret });

csfle.getDB("hospital").patients.findOne()        // card: Binary(subtype 6) - unreadable
enc.decrypt(csfle.getDB("hospital").patients.findOne().card)   // '4111-2222-3333-4444'
```

The newer **Queryable Encryption** (MongoDB 7.0+) goes further: fields stay encrypted and still support **equality** and (8.0+) **range** queries. (my addition)

### Putting encryption in place (checklist)
- Turn on **encryption at rest**.
- Configure **TLS/SSL** for data in transit.
- **Manage keys** safely: generate, store in a KMS, rotate.
- **Update keys** regularly and run **security audits**.

### Access security and authorization
- **Authentication**: SCRAM and x.509 certificates prove identity.
- **RBAC**: permissions come from **roles**.
- **Least privilege**: users get only the data and actions they need.

### Backup, disaster recovery and monitoring
- **Backups**: back up the (encrypted) data regularly, and protect the **restore** process and the keys too. A backup of encrypted data is useless without its key. (my addition)
- **Disaster recovery**: have a plan to bring service back after failures or attacks.
- **Monitoring and auditing**: track activity, spot unusual behavior, review audit logs.

### One line to remember
Encrypt **at rest** (Enterprise encrypted storage or disk encryption), **in transit** (`net.tls` with `requireTLS`), and **in the app** for the most sensitive fields (CSFLE / Queryable Encryption), and keep the keys in a KMS.

## ===== Backup and Restoration in MongoDB =====
**Backup** = a copy of the data kept for later. **Restore** = bringing data back from that copy. Together they keep data **available** and **reliable**, and protect against data loss from:
- **hardware failures** (a dead disk),
- **software problems** (bugs, corruption),
- **human error** (a wrong `deleteMany({})`, a dropped collection),
- **accidental deletion** and **cyberattacks** (ransomware).

They also support **disaster recovery** and reduce **downtime**.

Note (my addition): a **replica set is not a backup**. If someone drops a collection, the drop is copied to every member within seconds. You still need real backups.

### Backup methods

| Method | What it copies | Pros | Cons |
|---|---|---|---|
| **Full** | the whole database: all collections and data | simplest restore (one copy) | slowest, biggest |
| **Incremental** | only what changed since the **last backup** (of any kind) | fastest, smallest | restore needs the full + **every** increment in order |
| **Differential** | everything changed since the **last full** backup | restore needs only full + latest differential | grows each day until the next full |

```
 Sun        Mon        Tue        Wed
 FULL       inc(Mon)   inc(Tue)   inc(Wed)      incremental: restore Wed = FULL + Mon + Tue + Wed
 FULL       diff(Mon)  diff(Mon..Tue) diff(Mon..Wed)  differential: restore Wed = FULL + diff(Mon..Wed)
```

Choose by **data size**, how fast you must **recover**, and how much **storage** you have.

In MongoDB terms (my addition): `mongodump` gives **full logical** backups; **incremental/point-in-time** backups come from saving the **oplog** (`mongodump --oplog`, then `mongorestore --oplogReplay`), from **filesystem snapshots**, or from managed tools (Atlas Cloud Backup, Ops Manager).

### Backing up with mongodump
**`mongodump`** reads data from a running MongoDB and writes it as **BSON** files (plus a `.metadata.json` per collection with its indexes and options).
- With **no arguments** it dumps **every database** of the local server on port **27017**.
- **Default output folder:** `dump/` in the current directory.
- `--out <folder>` writes somewhere else.
- `--db` and `--collection` pick one database / one collection.

Note: `mongodump` and `mongorestore` are **command-line tools**, run from the OS terminal, **not inside mongosh**. Exit the shell first. Since 4.4 they are installed separately as the **MongoDB Database Tools** (`brew install mongodb-database-tools`). (my addition: install detail)

```bash
# no-run (templates)
mongodump                                                     # all databases  -> ./dump
mongodump --db <database> --collection <collection>           # one collection -> ./dump
mongodump --db <database> --collection <collection> --out <folder>
```

#### Example 1: back up all databases

```bash
# no-run
mongodump --out ./backup_all          # Windows: mongodump --out C:\backup_all
# creates ./backup_all/<database>/<collection>.bson + .metadata.json for every database
```

#### Example 2: back up one collection
My own test, run by hand on a throw-away database `nosqlnotes_tmp_nc04` with a `students` collection (3 documents and an index on `course`). Real output (timestamps shortened):

```bash
$ mongodump --db nosqlnotes_tmp_nc04 --collection students --out ./bk
...  writing `nosqlnotes_tmp_nc04.students` to `bk/nosqlnotes_tmp_nc04/students.bson`
...  done dumping `nosqlnotes_tmp_nc04.students` (3 documents)

$ find bk
bk
bk/nosqlnotes_tmp_nc04
bk/nosqlnotes_tmp_nc04/prelude.json
bk/nosqlnotes_tmp_nc04/students.metadata.json
bk/nosqlnotes_tmp_nc04/students.bson
```

- `students.bson`: the documents in BSON.
- `students.metadata.json`: indexes and collection options.
- `prelude.json`: information about the server/tool version (written by newer tools versions). (my addition)

### Restoring with mongorestore
**`mongorestore`** loads a `mongodump` backup back into MongoDB.
- It restores a **whole backup** or **one collection**.
- It also **recreates the indexes** stored in the metadata.
- By default it reads from the **`dump/`** folder (the same default `mongodump` writes to).
- It **inserts** documents; it does **not** overwrite existing documents with the same `_id` (they are reported as failures) unless you add **`--drop`**. (my addition)

```bash
# no-run (templates)
mongorestore dump/                                                         # restore everything in dump/
mongorestore --db <database> --collection <collection> <folder>/<database>/<collection>.bson
mongorestore --nsInclude '<database>.<collection>' <folder>               # modern way to pick one (my addition)
```

### Example: back up, drop, restore one collection
1. **Back up** the collection (`mongodump`, shown above).
2. **Drop** it, to simulate an accident:

```javascript
// no-run
db.students.drop()          // run in mongosh on the throw-away database
// true
db.students.countDocuments()
// 0
```

3. **Restore** it. Real output from my test (timestamps shortened):

```bash
$ mongorestore --db nosqlnotes_tmp_nc04 --collection students ./bk/nosqlnotes_tmp_nc04/students.bson
...  checking for collection data in `bk/nosqlnotes_tmp_nc04/students.bson`
...  reading metadata for `nosqlnotes_tmp_nc04.students` from `bk/nosqlnotes_tmp_nc04/students.metadata.json`
...  restoring `nosqlnotes_tmp_nc04.students` from `bk/nosqlnotes_tmp_nc04/students.bson`
...  finished restoring `nosqlnotes_tmp_nc04.students` (3 documents, 0 failures)
...  restoring indexes for collection `nosqlnotes_tmp_nc04.students` from metadata
...  index: &idx.IndexDocument{Options:bson.M{"name":"course_1", "v":2}, Key:bson.D{bson.E{Key:"course", Value:1}}, ...}
...  3 document(s) restored successfully. 0 document(s) failed to restore.
```

Afterwards, in mongosh: `countDocuments()` returned **3** and `getIndexes()` listed **`_id_`** and **`course_1`**, so the index came back too.

More useful options I tested (my addition):

```bash
# restore one collection with --nsInclude, dropping the existing one first
$ mongorestore --nsInclude 'nosqlnotes_tmp_nc04.students' --drop ./bk
...  dropping collection `nosqlnotes_tmp_nc04.students` before restoring
...  3 document(s) restored successfully. 0 document(s) failed to restore.

# one compressed archive file instead of a folder
$ mongodump --db nosqlnotes_tmp_nc04 --archive=./bk.gz --gzip
...  done dumping `nosqlnotes_tmp_nc04.students` (3 documents)

# restore that archive into a DIFFERENT database name (handy for testing a backup)
$ mongorestore --archive=./bk.gz --gzip --nsFrom 'nosqlnotes_tmp_nc04.*' --nsTo 'nosqlnotes_tmp_nc04b.*'
...  restoring `nosqlnotes_tmp_nc04b.students` from "archive `./bk.gz`"
...  3 document(s) restored successfully. 0 document(s) failed to restore.
```

Other options worth knowing (my addition):

| Option | Tool | Use |
|---|---|---|
| `--uri "mongodb://user@host/?authSource=admin"` | both | connect to a remote / secured server |
| `--query '{"course":"DBMS"}'` | mongodump | dump only matching documents |
| `--oplog` / `--oplogReplay` | dump / restore | consistent point-in-time copy of a replica set |
| `--gzip`, `--archive` | both | compress / single file |
| `--drop` | mongorestore | drop each collection before restoring it |
| `--dryRun` | mongorestore | check without writing |

The user that runs them needs the **`backup`** role (mongodump) and **`restore`** role (mongorestore) when auth is on. (my addition)

### Backup and restore workflow

#### Backup process
1. **Start**: by hand or on a **schedule** (cron, Windows Task Scheduler).
2. **Copy data**: the whole database or chosen collections.
3. **Store**: in a **safe place**: another disk, another server, or **cloud storage** (ideally off-site, and encrypted).
4. **Verify**: make sure the backup is **complete** and **can really be restored**.

#### Restore process
1. **Select** the backup that holds the data you need.
2. **Start** the restore with the right tool and options.
3. **Recover**: the tool writes the data back into the database or collection.
4. **Verify**: check the restored data is **correct** (counts, sample documents, indexes) and the app works.

A small verification script you can run after a restore (my addition): it compares document counts and index names with what you expect.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", course: "DBMS" },
  { _id: 2, name: "Ravi", course: "Java" },
  { _id: 3, name: "Neha", course: "DBMS" }
]);
db.students.createIndex({ course: 1 });

// expected values written down at backup time
const expected = { count: 3, indexes: [ "_id_", "course_1" ] };

const actual = {
  count: db.students.countDocuments(),
  indexes: db.students.getIndexes().map(i => i.name).sort()
};
printjson(actual);
// result: { count: 3, indexes: [ '_id_', 'course_1' ] }
print(JSON.stringify(actual) === JSON.stringify(expected) ? "restore verified" : "MISMATCH - check the backup");
// result: restore verified
```

A simple nightly backup script with rotation (my addition):

```bash
# no-run
#!/bin/bash
# nightly-mongo-backup.sh  - run from cron: 0 2 * * * /opt/scripts/nightly-mongo-backup.sh
STAMP=$(date +%F)
mongodump --uri "$MONGO_BACKUP_URI" --oplog --gzip --archive="/backups/mongo-$STAMP.gz"
find /backups -name 'mongo-*.gz' -mtime +14 -delete   # keep 14 days
```

### One line to remember
`mongodump` writes BSON + metadata (default `dump/`), `mongorestore` loads it back with indexes; schedule backups, keep them off-site, and **test restores**, because an untested backup is only a hope.

## ===== Section summary =====

| Topic | Key idea |
|---|---|
| Enabling authentication | admin user (`userAdminAnyDatabase`), app user (`readWrite`), `security.authorization: enabled`, restart, `db.auth` / URI with `authSource` |
| Localhost exception | with auth on and no users, localhost may create the **first** user; then it closes |
| Mechanisms | SCRAM-SHA-256 (default), SCRAM-SHA-1 (old), MONGODB-CR (removed), MONGODB-AWS, X.509, LDAP/Kerberos (Enterprise) |
| Encryption | at rest (Enterprise, AES-256, KMS), in transit (`net.tls`), client-side (CSFLE / QE) |
| Backup & restore | full / incremental / differential; `mongodump` → BSON; `mongorestore` with indexes; verify |

### One line to remember
Security is layers: **authenticate** everyone, **authorize** with least-privilege roles, **encrypt** on disk, on the wire and for secret fields; reliability is **tested backups**, not just replicas.

**Practice question 1:** You enabled `security.authorization: enabled` and restarted, but no users exist yet. You connect from a remote laptop and cannot do anything. Why, and how do you create the first user?
<details><summary>Answer</summary>

The **localhost exception** only allows unauthenticated access from **localhost**, and only until the first user exists. Connect from the **server itself** (localhost), switch to `admin`, and create a user administrator (`userAdminAnyDatabase`). Then log in as that user and create the others.
</details>

**Practice question 2:** An app's password is `Pa:ss@word`. Why does `mongodb://app:Pa:ss@word@host/school` fail, and what is the fix?
<details><summary>Answer</summary>

`:` and `@` have special meaning in a URI, so the parser splits the string in the wrong places. **Percent-encode** the password: `encodeURIComponent("Pa:ss@word")` gives `Pa%3Ass%40word`, so the URI is `mongodb://app:Pa%3Ass%40word@host/school` (add `?authSource=...` if the user lives in another database).
</details>

**Practice question 3:** Which encryption type protects a credit-card field from a database administrator, and which protects against someone stealing the server's disk?
<details><summary>Answer</summary>

From the DBA: **client-side field level encryption** (CSFLE, or Queryable Encryption): the server only ever has ciphertext, and only the app holds the keys. From a stolen disk: **encryption at rest** (Enterprise encrypted storage engine, or disk/volume encryption on Community).
</details>

**Practice question 4:** You take a full backup every Sunday and incremental backups Monday to Saturday. The database is lost on Thursday afternoon. Which backups do you need, and how is this different with differential backups?
<details><summary>Answer</summary>

Incremental: Sunday's **full** + **Monday, Tuesday, Wednesday and Thursday's** incrementals (if Thursday's ran), applied **in order**. Differential: Sunday's **full** + only the **latest** differential (it contains all changes since Sunday).
</details>
