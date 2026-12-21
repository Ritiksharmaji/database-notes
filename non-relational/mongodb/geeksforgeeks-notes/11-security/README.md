# Security

GeeksforGeeks MongoDB tutorial — section 11. Notes are in my own words.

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

## Topics

- [x] How to Secure a MongoDB Database → [`01-how-to-secure-a-mongodb-database.md`](01-how-to-secure-a-mongodb-database.md)
- [x] How to Enable Access Control and Authentication → [`02-how-to-enable-access-control-and-authentication.md`](02-how-to-enable-access-control-and-authentication.md)
- [x] How to Enable Authentication on MongoDB → [`03-how-to-enable-authentication-on-mongodb.md`](03-how-to-enable-authentication-on-mongodb.md)
- [x] Configure Role-Based Access Control (RBAC) → [`04-configure-role-based-access-control.md`](04-configure-role-based-access-control.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
