# Relational vs NoSQL databases
> Part of **Introduction to DBMS** (GeeksforGeeks DBMS tutorial, section 1). Notes are in my own words.

These are the two big families you will meet in real jobs, so it is worth comparing them side by side.

| Point | Relational (SQL) | Non-relational (NoSQL) |
|---|---|---|
| Data shape | Tables with fixed columns (schema first) | Documents, key-value, wide-column, graph (flexible schema) |
| Query language | SQL (standard) | Each product has its own API / query style |
| Relationships | Joins with foreign keys | Usually data is **embedded** or duplicated; joins are limited |
| Scaling (my addition) | Mostly **vertical** (bigger machine), read replicas | Built for **horizontal** scaling (more machines, sharding) |
| Transactions (my addition) | Strong ACID by default | Many give eventual consistency; some offer ACID per document or per transaction |
| Best for | Banking, orders, anything with strict rules and relations | Huge volume, fast-changing structure, caching, real-time feeds |
| Examples | MySQL, PostgreSQL, Oracle, SQL Server | MongoDB, Cassandra, DynamoDB, Redis |

## NoSQL sub-types with the examples (my addition)
| Type | How data looks | Example product |
|---|---|---|
| **Document** | JSON-like documents: `{ "name": "Asha", "skills": ["SQL","Java"] }` | MongoDB |
| **Wide-column** | Rows with many dynamic columns, grouped in column families | Cassandra |
| **Key-value** | `key → value`, very fast lookups | Redis, DynamoDB |
| **Graph** | Nodes and edges (people, "follows") | Neo4j |

The same student as a relational row and as a document:
```
-- relational (two tables, joined by id)
students(id=1, name='Asha')
skills(student_id=1, skill='SQL'), skills(student_id=1, skill='Java')

-- document (MongoDB style, one record)
{ "_id": 1, "name": "Asha", "skills": ["SQL", "Java"] }
```

**One line to remember:** relational = fixed tables + joins + strong ACID; NoSQL = flexible shapes + easy horizontal scale.

---
← [Types of DBMS](03-types-of-dbms.md) | [Section overview](README.md) · [Quick view](notes.md) | [Database Languages](05-database-languages.md) →
