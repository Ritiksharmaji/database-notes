# NoSQL Security and Reliability — quick view
> Source topics: GeeksforGeeks NoSQL tutorial, section 6. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with the config files and real tool output, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Enabling authentication](01-enabling-authentication-in-mongodb.md) | Create an admin user and least-privilege app users, turn on `security.authorization`, restart, log in. |
| 02 | [Authentication mechanisms](02-authentication-mechanisms-in-mongodb.md) | The ways to prove identity: SCRAM-SHA-256 (default), X.509, MONGODB-AWS, LDAP/Kerberos/OIDC. |
| 03 | [Encrypting MongoDB data](03-encrypting-mongodb-data.md) | Encrypt at rest, in transit (TLS) and inside the app (client-side field encryption). |
| 04 | [Backup and restoration](04-backup-and-restoration-in-mongodb.md) | `mongodump` writes BSON copies, `mongorestore` loads them back; schedule, store off-site, test restores. |

## Key definitions

| Term | Question it answers | MongoDB feature |
|---|---|---|
| **Authentication** | *Who* are you? | users + mechanisms (SCRAM, X.509, ...) |
| **Authorization** | *What* may you do? | **roles** (RBAC), least privilege |
| **Encryption** | Can a thief read the bytes? | encrypted storage, TLS, CSFLE / Queryable Encryption |
| **Localhost exception** | How is the first user created? | with auth on and no users, localhost may create the first user; then it closes |
| **`authSource`** | Where does this user live? | the database the user was created in (`admin` for admins) |
| **Backup / restore** | Can I get the data back? | `mongodump` / `mongorestore` |

## Turning on access control, step by step

```
1. start mongod (auth still off, or use the localhost exception)
2. in admin: create a user admin  -> role userAdminAnyDatabase
3. in the app db: create an app user -> role readWrite (only what it needs)
4. mongod.conf:   security:
                    authorization: enabled
5. restart MongoDB
6. log in:  mongosh "mongodb://user@host/db?authSource=admin"   (asks for password)
7. app URI: user:<percent-encoded password>@host/db?authSource=...
```

| Role | Gives |
|---|---|
| `read` / `readWrite` | read / read + write + create indexes on one database |
| `dbAdmin` | indexes, stats, validation; **cannot read data** |
| `userAdmin` / `dbOwner` | manage users on one db / readWrite + dbAdmin + userAdmin |
| `...AnyDatabase` | the same on every database (granted in `admin`) |
| `clusterAdmin` | replica set and sharding management |
| `backup` / `restore` | what `mongodump` / `mongorestore` need |
| `root` | everything; avoid for daily work |

## Mechanisms and encryption at a glance

| Mechanism | Proof | Note |
|---|---|---|
| **SCRAM-SHA-256** | salted, hashed password challenge-response | default since 4.0 |
| SCRAM-SHA-1 | same with SHA-1 | old default, avoid for new setups |
| MONGODB-CR | old challenge-response | **removed** in 4.0 |
| **MONGODB-AWS** | AWS IAM credentials or role | 4.4+ |
| **MONGODB-X509** | TLS client certificate; user lives in `$external` | all editions |
| LDAP / Kerberos / OIDC | company directory / SSO / identity-provider tokens | Enterprise / Atlas |

| Encryption | Protects against | How |
|---|---|---|
| **At rest** | stolen disks, files, backups | Enterprise encrypted storage engine, AES-256, keys in a KMS |
| **In transit** | network sniffing | `net.tls` (`requireTLS`); old `net.ssl` options deprecated since 4.2 |
| **Client-side (CSFLE)** | anyone with DB access, even DBAs | app encrypts chosen fields; deterministic = queryable by equality, random = not queryable |

## Backup and restore cheat sheet

```bash
# no-run  (templates)
mongodump                                         # all databases -> ./dump
mongodump --db <db> --collection <coll> --out <folder>
mongodump --db <db> --archive=./bk.gz --gzip      # one compressed file
mongorestore dump/                                # everything, indexes included
mongorestore --nsInclude '<db>.<coll>' --drop <folder>
mongorestore --archive=./bk.gz --gzip --nsFrom '<db>.*' --nsTo '<db2>.*'   # test a backup elsewhere
```

| Backup type | Copies | Restore needs |
|---|---|---|
| **Full** | everything | that one copy |
| **Incremental** | changes since the **last backup** | full + **every** increment, in order |
| **Differential** | changes since the **last full** | full + the **latest** differential |

## Common confusions

- **Authentication is not authorization:** logging in proves who you are; roles decide what you can do.
- **Special characters** (`@ : / ? # %`) in a URI password must be **percent-encoded**.
- **The localhost exception** works only from the server itself and only until the first user exists.
- **`mongorestore` inserts**; it does not overwrite documents with the same `_id` unless you use `--drop`.
- **A replica set is not a backup:** a wrong `deleteMany({})` is copied to every member. Keep tested backups, and keep encryption keys safe, because an encrypted backup is useless without its key.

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
