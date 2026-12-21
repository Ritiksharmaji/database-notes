# Authentication Mechanisms in MongoDB
> Part of **NoSQL Security and Reliability** (GeeksforGeeks NoSQL tutorial, section 6). Notes are in my own words.

**Authentication** proves the identity of a user or application **before** it can use the database. It:
- confirms **who** is connecting,
- stops **unauthorized** reading and changing of data,
- offers **several mechanisms** for different security needs,
- works **together with RBAC** (after you prove who you are, roles decide what you can do).

## The mechanisms

| Mechanism | How identity is proved | Status |
|---|---|---|
| **SCRAM-SHA-256** | password, salted challenge-response with SHA-256 | **default** since MongoDB 4.0 |
| **SCRAM-SHA-1** | same idea with SHA-1 | default **before** 4.0; still supported, not recommended |
| **MONGODB-CR** | old challenge-response | deprecated in 3.6, **removed** in 4.0 |
| **MONGODB-AWS** | AWS IAM credentials (access key / secret / session token, or an IAM role) | 4.4+ |
| **MONGODB-X509** | a TLS **client certificate** signed by a trusted CA | Community + Enterprise |
| **LDAP** (`PLAIN`) and **Kerberos** (`GSSAPI`) | company directory / single sign-on | **Enterprise** (and Atlas) only (my addition: edition) |
| **MONGODB-OIDC** | tokens from an identity provider (OpenID Connect) | 7.0+, Enterprise/Atlas (my addition) |

### SCRAM (Salted Challenge Response Authentication Mechanism)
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

### MONGODB-CR (removed)
An old challenge-response method. It was **deprecated in 3.6** and **removed in 4.0**. If an old app still asks for it, move it to **SCRAM-SHA-256** (or at least SCRAM-SHA-1).

### MONGODB-AWS
Lets users and apps log in with **AWS IAM** credentials (MongoDB 4.4+). The **access key ID** is used as the user name and the **secret access key** as the password (plus a session token for temporary credentials). Best for apps running **on AWS** (EC2, Lambda, ECS) talking to **MongoDB Atlas**: no database password to store at all. (my addition: the Atlas/no-password point)

```bash
# no-run
# credentials come from the environment / IAM role, not from the URI
mongosh "mongodb+srv://cluster0.example.mongodb.net/?authSource=%24external&authMechanism=MONGODB-AWS"
```

### X.509 certificate authentication
The client proves its identity with a **TLS client certificate** signed by a **Certificate Authority (CA)** the server trusts. The certificate's **subject** (for example `CN=schoolApp,OU=apps,O=Example`) is the user name. It needs TLS to be set up (see the encryption topic). Common in **enterprise** setups and for **cluster members** proving themselves to each other.

```bash
# no-run
# the user is created in the special $external database, named after the certificate subject:
#   db.getSiblingDB("$external").createUser({ user: "CN=schoolApp,OU=apps,O=Example", roles: [...] })
mongosh "mongodb://db.example.com:27017/?authMechanism=MONGODB-X509&tls=true" \
  --tlsCAFile /etc/ssl/mongo/ca.pem \
  --tlsCertificateKeyFile /etc/ssl/mongo/schoolApp.pem
```

## Setting up authentication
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

## Integration with existing systems
- **LDAP**: use the company's central user directory (Active Directory, OpenLDAP).
- **AWS IAM**: cloud identities, no stored database passwords.
- **Kerberos**: **single sign-on (SSO)** inside a company network.
- In general MongoDB fits into **enterprise** security setups.

## Security practices
- Use **strong passwords** (and long random ones for apps).
- Turn on **TLS/SSL** so credentials and data are encrypted on the network.
- **Audit**: watch who accessed what (audit logs; full auditing is an Enterprise feature (my addition)).
- Apply **RBAC** so each user has only the permissions needed.
- Keep MongoDB **patched** with security updates.

## Performance and scalability
- Authentication adds some **processing cost** (SCRAM uses many hash iterations on purpose).
- **Tune** the setup so login does not become a bottleneck (for example, use **connection pooling** so the app logs in once per connection, not per query (my addition)).
- **Load-test** to measure the impact.
- Tune the deployment for **scale** and **efficiency**.

## Real-life use
- Protects **sensitive data** (customer, health, payment data) from unauthorized access.
- Supports **user and role management** in large systems with many teams.
- Strengthens security in **enterprise** and **cloud** deployments.
- More mechanisms and tighter integrations keep being added (OIDC/workload identity is a recent example (my addition)).

## One line to remember
Use **SCRAM-SHA-256** for passwords, **X.509** for certificates, **MONGODB-AWS** on AWS, **LDAP/Kerberos/OIDC** in enterprises; never MONGODB-CR.

---
← [Enabling Authentication in MongoDB](01-enabling-authentication-in-mongodb.md) | [Section overview](README.md) · [Quick view](notes.md) | [Encrypting MongoDB Data](03-encrypting-mongodb-data.md) →
