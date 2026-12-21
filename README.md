# Database Notes

My notes on database management: the theory behind every database, relational databases and SQL, and non-relational (NoSQL) databases. Written in my own words, with runnable examples (SQL examples are tested on PostgreSQL).

| Area | Folder | Status |
|------|--------|--------|
| DBMS concepts (theory) | [`dbms-concepts/`](dbms-concepts/) | GeeksforGeeks DBMS tutorial complete (11 sections) |
| Relational (SQL) | [`relational/`](relational/) | GeeksforGeeks SQL (15 sections) and PostgreSQL (15 sections) tutorials complete |
| Non-relational (NoSQL) | [`non-relational/`](non-relational/) | GeeksforGeeks NoSQL (8 sections) and MongoDB (13 sections) tutorials complete |
| Comparisons | `comparisons/` | Not started |
| Interview questions | `interview-questions/` | Not started |

## Repo layout

```
database-notes/
├── dbms-concepts/            # theory that applies to every database
│   └── geeksforgeeks-notes/  # mirrors the GfG DBMS tutorial, one folder per section
├── relational/               # RDBMS (tables, SQL)
│   ├── sql/                  # standard SQL that works everywhere
│   ├── postgresql/           # Postgres-only features
│   └── mysql/
├── non-relational/           # NoSQL
│   ├── nosql-concepts/       # document, key-value, column, graph; CAP, BASE
│   ├── mongodb/
│   └── redis/
├── comparisons/              # SQL vs NoSQL, when to use which
└── interview-questions/
```

Folders are added when I start them, so some of the ones above don't exist yet.

Each section folder has one `.md` file per topic, a `README.md` index and a `notes.md` quick view (summary + practice questions). Topics are explained in my own words with my own examples; anything beyond the source is marked "(my addition)".

## Branching

| Branch | Purpose |
|--------|---------|
| `main` | Stable, reviewed notes only |
| `develop` | Integration branch: work lands here first |
| `dbms` | DBMS concepts work |
| `sql` | Relational / SQL work |
| `nosql` | Non-relational work |

Flow: topic branch → PR into `develop` → PR into `main`.

## Running the SQL examples

```bash
createdb dbnotes
psql dbnotes -f example.sql
```

## Running the MongoDB examples

Each ```javascript block in the NoSQL/MongoDB notes is a mongosh script that creates its own data:

```bash
mongosh "mongodb://127.0.0.1:27017/dbnotes" example.js
```

Blocks marked `// replset` (transactions, change streams) need a replica set; a one-node one is enough for practice.
