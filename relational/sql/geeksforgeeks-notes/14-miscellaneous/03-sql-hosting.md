# SQL Hosting
> Part of **Miscellaneous SQL Topics** (GeeksforGeeks SQL tutorial, section 14). Notes are in my own words.


**SQL hosting** means keeping a database on a **server** (not your own laptop) so applications and users can reach it over a network. It gives:
- **remote storage** of data,
- a place to **query and manage** the data,
- **security, backups and reliability**,
- room to **grow** as the app grows.

## Types of hosting

| Type | What it is | Good | Not so good |
|---|---|---|---|
| **On-premises** | servers in the company's own building/data centre | full control, data stays inside | hard to scale, you do all maintenance |
| **Cloud** | database on a cloud provider's machines | scale up/down easily, pay for what you use | bills can grow, less control |
| **Shared** | many sites/databases on one server | cheapest | slow when neighbours are busy |
| **Dedicated** | one whole server for one app/database | fast, isolated, secure | expensive, needs admin skills |
| **Managed** | provider runs backups, updates, security, tuning for you | little admin work | costs more, fewer low-level settings |
| **Serverless** | no server to manage; scales by itself; pay per use | zero idle cost, auto-scale | cold starts, provider limits |

Examples of each (my addition): managed — Amazon RDS, Google Cloud SQL, Azure SQL Database; serverless — Aurora Serverless, Neon, Azure SQL serverless. (The source page lists cloud *functions* products as serverless examples; those are compute, not databases.)

## What hosted SQL is used for

- **Data storage** — large amounts of structured data.
- **User management** — accounts, logins, profiles.
- **E-commerce** — products, customers, orders.
- **Security** — keeping out unauthorised users.
- **Remote access** — reach the data from anywhere over the internet.

## Popular databases for hosting

| Database | Best fit |
|---|---|
| **Oracle** | big enterprise, high-traffic, mission-critical systems |
| **MySQL** | simple, fast, secure, low cost — very common for websites |
| **MS SQL Server** | scalable relational DB for very busy apps, Microsoft stack |
| **MS Access** | tiny, low-traffic apps only; not for complex sites |
| **PostgreSQL** (my addition) | free, standards-friendly, rich features (JSONB, PostGIS) |

## Real examples

- **E-commerce** — products, customers, orders, payments.
- **Social media** — profiles, posts, comments, likes, follows.
- **Banking/finance** — accounts, transactions, balances, audit logs.
- **Enterprise apps** — employees, payroll, inventory, reports.

**In short:** Hosting = where the database lives. Pick on-prem for control, cloud/managed for ease, serverless for spiky low traffic.

---
← [Triggers](02-triggers.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL Performance Tuning](04-sql-performance-tuning.md) →
