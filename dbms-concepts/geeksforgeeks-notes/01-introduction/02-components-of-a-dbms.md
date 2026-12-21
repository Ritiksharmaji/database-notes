# Components of a DBMS
> Part of **Introduction to DBMS** (GeeksforGeeks DBMS tutorial, section 1). Notes are in my own words.

A database application is made of **six parts** that work together.

| # | Component | What it is | Example |
|---|---|---|---|
| 1 | **Hardware** | Physical machines: servers, disks, RAM, network, keyboard/monitor | The college server's SSD and RAM |
| 2 | **Software** | The DBMS engine itself + OS + network software + tools. It turns your query language into real disk operations | PostgreSQL, MySQL, Oracle |
| 3 | **Data** | The facts being stored | see below |
| 4 | **Procedures** | Written rules for using the system: install, login/logout, validation, backup, who can access what, how to make reports | "Take a full backup every night at 2 AM" |
| 5 | **Database access language** | Language to create, read, update, delete data | SQL, Oracle PL/SQL |
| 6 | **People** | Everyone who works with the database | see below |

## Data: two kinds
- **Operational data** = the real user data. Example: `name = 'Ravi', age = 21`.
- **Metadata** = **data about data**. Example: column `age` is an `INTEGER`, the table is 8 KB, it was created on 1 Jan.

Storing and managing data well is the **main job** of a DBMS.

## People
- **DBA (Database Administrator)** → looks after security, performance and user accounts.
- **Developers** → build applications on top of the database.
- **End users** → use those applications (students checking marks, staff entering orders).

---
← [What is a DBMS?](01-what-is-a-dbms.md) | [Section overview](README.md) · [Quick view](notes.md) | [Types of DBMS](03-types-of-dbms.md) →
