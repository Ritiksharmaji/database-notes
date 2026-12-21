# NoSQL Security and Reliability

GeeksforGeeks NoSQL tutorial — section 06. Notes are in my own words.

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

## Topics

- [x] Enabling Authentication in MongoDB → [`01-enabling-authentication-in-mongodb.md`](01-enabling-authentication-in-mongodb.md)
- [x] Authentication Mechanisms in MongoDB → [`02-authentication-mechanisms-in-mongodb.md`](02-authentication-mechanisms-in-mongodb.md)
- [x] Encrypting MongoDB Data → [`03-encrypting-mongodb-data.md`](03-encrypting-mongodb-data.md)
- [x] Backup and Restoration in MongoDB → [`04-backup-and-restoration-in-mongodb.md`](04-backup-and-restoration-in-mongodb.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
