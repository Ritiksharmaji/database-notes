# GeeksforGeeks DBMS tutorial: my notes

One `notes.md` per section of the tutorial, in my own words with my own examples. Every runnable ```sql block is tested on PostgreSQL 17 in a fresh database; blocks that can't run alone start with `-- no-run`.

- [x] 01 Introduction to DBMS (what a DBMS is, need for DBMS, 1/2/3-tier architecture) → [`01-introduction/notes.md`](01-introduction/notes.md)
- [x] 02 ER model (ER, EER, minimization, generalization/specialization/aggregation, recursive relationships) → [`02-er-model/notes.md`](02-er-model/notes.md)
- [x] 03 Relational model and functional dependencies (keys, FDs, closure, equivalence, canonical cover, anomalies, ER → tables, schema design) → [`03-relational-model-and-fd/notes.md`](03-relational-model-and-fd/notes.md)
- [x] 04 Normalization (1NF → 5NF, DKNF, lossless and dependency-preserving decomposition, denormalization, replication) → [`04-normalization/notes.md`](04-normalization/notes.md)
- [x] 05 Relational algebra and calculus (all operators with SQL, joins, join vs nested query, TRC, row vs column stores) → [`05-relational-algebra/notes.md`](05-relational-algebra/notes.md)
- [x] 06 Transactions and concurrency (ACID, schedules, serializability, locking, timestamps, Thomas write rule, deadlock, recovery, OLAP) → [`06-transactions-concurrency/notes.md`](06-transactions-concurrency/notes.md)
- [x] 07 File organization, indexing, B and B+ trees (dense/sparse, clustered, bitmap, inverted index) → [`07-indexing-b-trees/notes.md`](07-indexing-b-trees/notes.md)
- [x] 08 Advanced topics (RAID, distributed DBs, query optimization, RDBMS vs HBase, security, mobile DBs, GIS, vector space model) → [`08-advanced-topics/notes.md`](08-advanced-topics/notes.md)
- [x] 09 Data warehouse and data mining (design approaches, dimensional modeling, data marts, HBase, Hive) → [`09-data-warehouse-mining/notes.md`](09-data-warehouse-mining/notes.md)
- [x] 10 Miscellaneous (interfaces, users, data abstraction and independence, database objects, impedance mismatch) → [`10-miscellaneous/notes.md`](10-miscellaneous/notes.md)
- [x] 11 Practice questions (40 of my own, with worked answers, plus a revision sheet) → [`11-practice-questions/notes.md`](11-practice-questions/notes.md)
