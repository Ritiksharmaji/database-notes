# DBMS Architecture (1-tier, 2-tier, 3-tier)
> Part of **Introduction to DBMS** (GeeksforGeeks DBMS tutorial, section 1). Notes are in my own words.

**DBMS architecture** describes **how users reach the database** to read, write and update data. A good architecture (plus a good **schema** = the blueprint of tables, columns and relationships) helps **consistency, speed and security**.

## 1-Tier architecture
The user, the application and the database are **all on the same machine**. No separate server, no network.

```
+---------------------------------------+
|  One computer                          |
|  [ UI ] -> [ Logic ] -> [ Database ]   |
+---------------------------------------+
```
- Example: **MS Access** on one PC; Karan types data, runs calculations and saves, all locally.
- Use: small, standalone, personal apps.

| Advantages | Disadvantages |
|---|---|
| Simple: one machine only | Only **one user**; no team work |
| Cheap: no extra hardware | **Weak security**: anyone at that PC sees data + app |
| Easy to build for small projects | **No central control**; backups across devices are hard |
| | Sharing data is hard |

## 2-Tier architecture
The classic **client-server** model. The client app talks **directly** to the database server using an API like **ODBC / JDBC**. The server does query processing and transaction management.

```
 Tier 1: Client (desktop app)                Tier 2: Database server
+-----------------------------+   JDBC/ODBC  +-----------------------+
| UI + application program    | -----------> | DBMS: queries,        |
| (search book, issue book)   | <----------- | transactions, storage |
+-----------------------------+   results    +-----------------------+
```
- Example: a **library system** in a school. Librarian Neha's desktop app searches books, issues them, checks due dates (client). Book details, members and issue logs live on the database server.
- Flow: client sends request → server processes → result comes back. The client focuses on the screen, the server focuses on data.

| Advantages | Disadvantages |
|---|---|
| Easy access, fast retrieval | **Poor scalability**: server slows down as users grow |
| Cheaper than 3-tier / n-tier | **Security risk**: clients connect straight to the DB |
| Easier to deploy than 3-tier | **Tight coupling**: DB change often means updating every client |
| Simple: just two parts | **Hard maintenance** of updates, bug fixes, new features |

## 3-Tier architecture
A **middle layer (application server)** sits between client and database. The client **never** talks to the database directly.

```
 Tier 1: Client          Tier 2: Application server        Tier 3: Database server
+-------------+  HTTP   +---------------------------+  SQL  +----------------------+
| Browser /   | ------> | business logic: check     | ----> | products, carts,     |
| mobile app  | <------ | stock, total, discounts   | <---- | order history        |
+-------------+         +---------------------------+       +----------------------+
```
- The middle layer passes **partly processed** data between client and DB.
- Used by **large web applications**.
- Example: an **online store**. Ravi browses and adds a phone to his cart (client); the app server checks stock, adds up the total, applies a coupon (middle); the DB stores products, carts and orders.

| Advantages | Disadvantages |
|---|---|
| **Scales well**: many app servers can be added; clients don't each hold a DB connection | **More complex**: one more hop to build and manage |
| **Data integrity**: middle layer validates and blocks bad data | Harder to work with because of the extra layer |
| **Security**: clients can't touch the DB directly | **Slower response**: requests pass through one more layer |
| | **Higher cost**: more hardware, software and skilled people |

## Comparison at a glance
| Point | 1-tier | 2-tier | 3-tier |
|---|---|---|---|
| Where DB is | Same machine as user | Separate server | Separate server behind app server |
| Client talks to | Itself | Database | Application server |
| Users | One | Few to moderate | Many |
| Security | Lowest | Medium | Highest |
| Example | MS Access | School library desktop app | Online shopping site |

**One line to remember:** each extra tier adds security and scale, but also cost and delay.

---
← [Need for DBMS](07-need-for-dbms.md) | [Section overview](README.md) · [Quick view](notes.md)
