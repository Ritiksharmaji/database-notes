# Encrypting MongoDB Data
> Part of **NoSQL Security and Reliability** (GeeksforGeeks NoSQL tutorial, section 6). Notes are in my own words.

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

## Encryption at rest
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

## Encryption in transit (TLS/SSL)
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

## Client-side field level encryption (CSFLE)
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

## Putting encryption in place (checklist)
- Turn on **encryption at rest**.
- Configure **TLS/SSL** for data in transit.
- **Manage keys** safely: generate, store in a KMS, rotate.
- **Update keys** regularly and run **security audits**.

## Access security and authorization
- **Authentication**: SCRAM and x.509 certificates prove identity.
- **RBAC**: permissions come from **roles**.
- **Least privilege**: users get only the data and actions they need.

## Backup, disaster recovery and monitoring
- **Backups**: back up the (encrypted) data regularly, and protect the **restore** process and the keys too. A backup of encrypted data is useless without its key. (my addition)
- **Disaster recovery**: have a plan to bring service back after failures or attacks.
- **Monitoring and auditing**: track activity, spot unusual behavior, review audit logs.

## One line to remember
Encrypt **at rest** (Enterprise encrypted storage or disk encryption), **in transit** (`net.tls` with `requireTLS`), and **in the app** for the most sensitive fields (CSFLE / Queryable Encryption), and keep the keys in a KMS.

---
← [Authentication Mechanisms in MongoDB](02-authentication-mechanisms-in-mongodb.md) | [Section overview](README.md) · [Quick view](notes.md) | [Backup and Restoration in MongoDB](04-backup-and-restoration-in-mongodb.md) →
