# Apache Cassandra
> Part of **Popular NoSQL Databases** (GeeksforGeeks NoSQL tutorial, section 3). Notes are in my own words.

**Apache Cassandra** is an **open-source, distributed NoSQL database** built to handle **huge data** across **many servers**. It can store structured, semi-structured and unstructured data.

Key points:
- **Limited ACID**: Cassandra gives ACID-like guarantees **only inside one partition** (one row / one partition key).
- **Scalable, highly available and fault-tolerant**: grows with demand and keeps working when parts fail.
- **No full multi-row or multi-table transactions**: you cannot wrap changes to several partitions or tables into one ACID transaction. (my addition: it has **lightweight transactions** (`IF NOT EXISTS`, compare-and-set) and **batches**, but these are not general transactions.)

## Masterless ring architecture
- Cassandra is **masterless** and **peer-to-peer**: **all nodes are equal**. There is no leader, so there is **no single point of failure**.
- Data is copied to several nodes (**replicas**). You choose how when you create a **keyspace**, by setting a **replication strategy** and a **replication factor (RF)**.

```text
            Masterless ring (6 equal nodes)
                    N1
               N6         N2          a write for partition key "S1"
                                      can go to ANY node (the coordinator),
               N5         N3          which forwards it to the replicas
                    N4
   hash("S1") lands on N2 -> with RF = 3 the copies go to N2, N3, N4
```

## Cassandra and the CAP theorem
- Cassandra favours **Availability** and **Partition tolerance** (an **AP** system).
- It has **tunable consistency**: each query picks a consistency level (`ONE`, `QUORUM`, `ALL`, ...), trading consistency against availability.

```text
            C
           /\
          /  \
         /    \
        A------P    Cassandra sits on the A-P side,
                    but QUORUM reads + QUORUM writes give strong consistency (my addition)
```

(my addition) Rule of thumb: if **R + W > RF** (replicas read + replicas written > replication factor), every read sees the latest write. With RF = 3, `QUORUM` = 2, and 2 + 2 > 3.

## Example: creating a keyspace with RF = 3
A **keyspace** is Cassandra's top-level container (like a database/schema). This one keeps **three copies** of every partition on different nodes:

```sql
-- no-run (Cassandra CQL)
CREATE KEYSPACE college
  WITH replication = { 'class': 'SimpleStrategy', 'replication_factor': 3 };
```

```text
RF = 3: each partition lives on 3 nodes
   partition "S1"  ->  N2 (copy 1)  N3 (copy 2)  N4 (copy 3)
   partition "S2"  ->  N5 (copy 1)  N6 (copy 2)  N1 (copy 3)
   any one node can die and every partition still has 2 copies
```

(my addition) `SimpleStrategy` is for one data centre / learning. Production uses `NetworkTopologyStrategy`, with an RF per data centre.

## cqlsh
**`cqlsh`** is Cassandra's **command-line shell**. You type **CQL** (Cassandra Query Language) in it.

```bash
# no-run (Cassandra not installed here)
cqlsh 127.0.0.1 9042
```

## Basic CQL operations, step by step
**Step 1: create a keyspace** (one copy only, fine for a laptop):
```sql
-- no-run (Cassandra CQL)
CREATE KEYSPACE staff WITH replication = { 'class': 'SimpleStrategy', 'replication_factor': 1 };
```

**Step 2: select the keyspace.** The syntax is `USE <keyspace_name>;`
```sql
-- no-run (Cassandra CQL)
USE staff;
```

**Step 3: create a table** (`name` is the primary key, so it decides the partition):
```sql
-- no-run (Cassandra CQL)
CREATE TABLE employees (
  name     text PRIMARY KEY,
  emp_id   int,
  city     text,
  email    text
);
```

**Step 4: insert data.** Two rows may share an `emp_id`, because uniqueness is only on the **primary key** (`name`):
```sql
-- no-run (Cassandra CQL)
INSERT INTO employees (name, emp_id, city, email) VALUES ('Asha',       2001, 'Pune',      'asha@example.com');
INSERT INTO employees (name, emp_id, city, email) VALUES ('Asha Kapoor',2001, 'Bengaluru', 'asha.k@example.com');
INSERT INTO employees (name, emp_id, city, email) VALUES ('Ravi',       2002, 'Delhi',     'ravi@example.com');
INSERT INTO employees (name, emp_id, city, email) VALUES ('Neha',       2003, 'Hyderabad', 'neha@example.com');
INSERT INTO employees (name, emp_id, city, email) VALUES ('Karan',      2004, 'Jaipur',    'karan@example.com');
```

**Step 5: read data.**
```sql
-- no-run (Cassandra CQL)
SELECT * FROM employees;
-- returns all 5 rows, in token (hash) order, not in insert order (my addition)
```

(my addition) Two CQL surprises for SQL users:
- An `INSERT` on an existing primary key **silently overwrites** it (it is an **upsert**).
- `SELECT * FROM employees WHERE city = 'Pune'` is **rejected** unless `city` is part of the key or indexed (or you add `ALLOW FILTERING`), because Cassandra refuses queries that must scan every node.

### The same steps in MongoDB (my addition)
```javascript
db.employees.drop()
db.employees.insertMany([
  { _id: "Asha",        emp_id: 2001, city: "Pune",      email: "asha@example.com" },
  { _id: "Asha Kapoor", emp_id: 2001, city: "Bengaluru", email: "asha.k@example.com" },
  { _id: "Ravi",        emp_id: 2002, city: "Delhi",     email: "ravi@example.com" }
])

// like Cassandra INSERT on an existing key: overwrite (upsert)
db.employees.replaceOne({ _id: "Ravi" }, { emp_id: 2002, city: "Noida", email: "ravi@example.com" }, { upsert: true })

// unlike Cassandra, filtering on a non-key field is allowed
printjson(db.employees.find({ emp_id: 2001 }, { _id: 1 }).sort({ _id: 1 }).toArray())
// result: [ { _id: 'Asha' }, { _id: 'Asha Kapoor' } ]
print(db.employees.findOne({ _id: "Ravi" }).city)
// result: Noida
```

| Cassandra CQL | MongoDB (my addition) |
|---|---|
| keyspace | database |
| table (column family) | collection |
| `PRIMARY KEY (partition key, clustering cols)` | `_id` + shard key |
| `INSERT` (always upsert) | `insertOne` (error on duplicate `_id`) or `replaceOne(..., { upsert: true })` |
| consistency level `QUORUM` | write concern `"majority"` / read concern `"majority"` |

**One line to remember:** Cassandra is a masterless ring of equal nodes, tuned for massive writes and always-on availability, with consistency you dial per query.

---
← [MongoDB: An Introduction](01-mongodb-an-introduction.md) | [Section overview](README.md) · [Quick view](notes.md) | [Redis](03-redis.md) →
