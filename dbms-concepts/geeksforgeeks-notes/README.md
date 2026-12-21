# GeeksforGeeks DBMS tutorial: my notes

One folder per section of the tutorial: a `.md` file per topic, a `README.md` index and a `notes.md` quick view (summary + practice questions), in my own words with my own examples. Every runnable ```sql block is tested on PostgreSQL 17 in a fresh database; blocks that can't run alone start with `-- no-run`.

- [x] 01 Introduction to DBMS (what a DBMS is, need for DBMS, 1/2/3-tier architecture) → [`01-introduction/`](01-introduction/README.md) · [quick view](01-introduction/notes.md)
- [x] 02 ER model (ER, EER, minimization, generalization/specialization/aggregation, recursive relationships) → [`02-er-model/`](02-er-model/README.md) · [quick view](02-er-model/notes.md)
- [x] 03 Relational model and functional dependencies (keys, FDs, closure, equivalence, canonical cover, anomalies, ER → tables, schema design) → [`03-relational-model-and-fd/`](03-relational-model-and-fd/README.md) · [quick view](03-relational-model-and-fd/notes.md)
- [x] 04 Normalization (1NF → 5NF, DKNF, lossless and dependency-preserving decomposition, denormalization, replication) → [`04-normalization/`](04-normalization/README.md) · [quick view](04-normalization/notes.md)
- [x] 05 Relational algebra and calculus (all operators with SQL, joins, join vs nested query, TRC, row vs column stores) → [`05-relational-algebra/`](05-relational-algebra/README.md) · [quick view](05-relational-algebra/notes.md)
- [x] 06 Transactions and concurrency (ACID, schedules, serializability, locking, timestamps, Thomas write rule, deadlock, recovery, OLAP) → [`06-transactions-concurrency/`](06-transactions-concurrency/README.md) · [quick view](06-transactions-concurrency/notes.md)
- [x] 07 File organization, indexing, B and B+ trees (dense/sparse, clustered, bitmap, inverted index) → [`07-indexing-b-trees/`](07-indexing-b-trees/README.md) · [quick view](07-indexing-b-trees/notes.md)
- [x] 08 Advanced topics (RAID, distributed DBs, query optimization, RDBMS vs HBase, security, mobile DBs, GIS, vector space model) → [`08-advanced-topics/`](08-advanced-topics/README.md) · [quick view](08-advanced-topics/notes.md)
- [x] 09 Data warehouse and data mining (design approaches, dimensional modeling, data marts, HBase, Hive) → [`09-data-warehouse-mining/`](09-data-warehouse-mining/README.md) · [quick view](09-data-warehouse-mining/notes.md)
- [x] 10 Miscellaneous (interfaces, users, data abstraction and independence, database objects, impedance mismatch) → [`10-miscellaneous/`](10-miscellaneous/README.md) · [quick view](10-miscellaneous/notes.md)
- [x] 11 Practice questions (40 of my own, with worked answers, plus a revision sheet) → [`11-practice-questions/`](11-practice-questions/README.md) · [quick view](11-practice-questions/notes.md)
