# Introduction to DBMS
> Source topics: GeeksforGeeks DBMS tutorial, section 1. Notes are in my own words.

## ===== What is a DBMS? =====
A **DBMS (Database Management System)** is software that **stores, organizes and gives back data** in a structured way. It sits **in the middle**: on one side is the central database, on the other side are the **clients** (apps and people) that want the data.

```
  [ Web app ]   [ Mobile app ]   [ Asha using a report tool ]
        \             |              /
         \            |             /
          +----------------------------+
          |           DBMS             |   <- checks rights, runs queries,
          |  (PostgreSQL, MySQL, ...)  |      handles many users at once
          +----------------------------+
                      |
              [ Database files on disk ]
```

What a DBMS does for you:
- **Connects** one central database to many clients.
- Lets users **create, change and query** data quickly.
- Keeps data **correct (integrity)**, **the same everywhere (consistency)** and **safe (security)**.
- Cuts down **duplicate** and **conflicting** data because control is in one place.
- Allows **many users at the same time** (concurrency), manages **transactions**, and takes **backups**.
- Serves requests through **APIs / drivers** (for example JDBC), so access is controlled and fast.

**In short:** the DBMS is the "manager" between your data and everyone who wants to use it.

## ===== Components of a DBMS =====
A database application is made of **six parts** that work together.

| # | Component | What it is | Example |
|---|---|---|---|
| 1 | **Hardware** | Physical machines: servers, disks, RAM, network, keyboard/monitor | The college server's SSD and RAM |
| 2 | **Software** | The DBMS engine itself + OS + network software + tools. It turns your query language into real disk operations | PostgreSQL, MySQL, Oracle |
| 3 | **Data** | The facts being stored | see below |
| 4 | **Procedures** | Written rules for using the system: install, login/logout, validation, backup, who can access what, how to make reports | "Take a full backup every night at 2 AM" |
| 5 | **Database access language** | Language to create, read, update, delete data | SQL, Oracle PL/SQL |
| 6 | **People** | Everyone who works with the database | see below |

### Data: two kinds
- **Operational data** = the real user data. Example: `name = 'Ravi', age = 21`.
- **Metadata** = **data about data**. Example: column `age` is an `INTEGER`, the table is 8 KB, it was created on 1 Jan.

Storing and managing data well is the **main job** of a DBMS.

### People
- **DBA (Database Administrator)** → looks after security, performance and user accounts.
- **Developers** → build applications on top of the database.
- **End users** → use those applications (students checking marks, staff entering orders).

## ===== Types of DBMS =====

### 1. Relational DBMS (RDBMS)
- Data lives in **tables** (rows and columns).
- A **primary key** identifies each row; a **foreign key** links one table to another.
- You talk to it with **SQL**.
- Examples: **MySQL, PostgreSQL, Oracle, Microsoft SQL Server**.

```
students                         enrollments
+----+-------+                   +------------+-----------+
| id | name  |                   | student_id | course    |
+----+-------+                   +------------+-----------+
| 1  | Asha  | <---------------- | 1          | DBMS      |
| 2  | Ravi  | <---------------- | 2          | Networks  |
+----+-------+   foreign key     +------------+-----------+
```

### 2. NoSQL DBMS
- Made for **very large data** and **high speed** where fixed tables become a limit.
- Data is kept as **key-value pairs, documents, graphs or wide columns**.
- **Scales out easily** (add more machines) and handles **unstructured / semi-structured** data.
- Examples: **MongoDB, Cassandra, DynamoDB, Redis**.

### 3. Object-Oriented DBMS (OODBMS)
- Uses OOP ideas: data is stored as **objects** (with attributes and methods).
- Handles **complex data types** and relationships.
- Good for advanced modelling and real-world simulations.
- Examples: **ObjectDB, db4o**.

### 4. Hierarchical DBMS
- **Tree** shape: every node has **one parent**, but can have many children (like folders and sub-folders).
- Good for clear hierarchies such as an **org chart** or a **file directory**.
- **Fast, predictable navigation**, but **rigid** and **bad at many-to-many** links.
- Example: **IBM IMS**.

```
              College
             /       \
        CSE Dept    ECE Dept
        /     \         \
     Asha    Ravi      Neha
```

### 5. Network DBMS
- **Graph** shape: a child **can have many parents**, so **many-to-many** is possible.
- Built from **records** and **sets** (a set defines a relationship).
- More flexible than hierarchical; good for complex links.
- Examples: **IDS (Integrated Data Store), TurboIMAGE**.

```
   Course: DBMS     Course: Java
        |    \        /    |
        |     \      /     |
      Asha     Karan       Neha      <- Karan has two "parents"
```

### 6. Cloud-based DBMS
- Runs on a cloud such as **AWS, Azure or Google Cloud**.
- Gives **scaling on demand, high availability, automatic backups, access from anywhere**.
- Can be relational **or** non-relational. The provider does the maintenance, so less admin work for you.
- Supports distributed access and real-time analytics.
- Examples: **Amazon RDS** (SQL), **MongoDB Atlas** (NoSQL), **Google BigQuery**.

## ===== Relational vs NoSQL databases =====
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

### NoSQL sub-types with the examples (my addition)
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

## ===== Database Languages =====
Database languages are **groups of commands** to define, change and protect data. SQL commands are split into five groups.

```
                         SQL
   +---------+---------+-----+-----+--------+
   |   DDL   |   DML   | DCL | TCL |  DQL   |
   | structure| rows   |rights|txn | read   |
```

### 1. DDL - Data Definition Language (structure / schema)
| Command | What it does |
|---|---|
| `CREATE` | Makes a database or object (table, index, view, procedure, function, trigger) |
| `ALTER` | Changes an existing structure (add a column, etc.) |
| `DROP` | Deletes the object completely |
| `TRUNCATE` | Removes **all rows** quickly and frees their space; the table stays |
| `COMMENT` | Saves a note about an object in the data dictionary |
| `RENAME` | Gives an object a new name (in PostgreSQL: `ALTER TABLE ... RENAME TO`) |

```sql
DROP TABLE IF EXISTS learners CASCADE;
DROP TABLE IF EXISTS student CASCADE;

CREATE TABLE student (id INT PRIMARY KEY, name VARCHAR(30));
ALTER TABLE student ADD COLUMN city VARCHAR(30);          -- ALTER
COMMENT ON TABLE student IS 'One row per enrolled student'; -- COMMENT
ALTER TABLE student RENAME TO learners;                   -- RENAME

INSERT INTO learners VALUES (1, 'Asha', 'Pune'), (2, 'Ravi', 'Delhi');
TRUNCATE learners;                                         -- rows gone, table stays

SELECT COUNT(*) AS rows_left FROM learners;
-- result: rows_left = 0

SELECT obj_description('learners'::regclass) AS note;
-- result: note = One row per enrolled student

DROP TABLE learners;                                       -- table itself gone
```

### 2. DML - Data Manipulation Language (rows)
| Command | What it does |
|---|---|
| `INSERT` | Adds new rows |
| `UPDATE` | Changes existing rows |
| `DELETE` | Removes chosen rows |
| `MERGE` | "Upsert": update if the row exists, insert if not |
| `CALL` | Runs a stored procedure (PL/SQL, PL/pgSQL, Java...) |
| `EXPLAIN PLAN` | Shows **how** the DBMS will fetch the data (the access path). In PostgreSQL it is just `EXPLAIN` |
| `LOCK TABLE` | Locks a table to control concurrent access |

```sql
DROP TABLE IF EXISTS wallet CASCADE;
DROP TABLE IF EXISTS topups CASCADE;
DROP PROCEDURE IF EXISTS add_bonus(INT);

CREATE TABLE wallet (user_name VARCHAR(20) PRIMARY KEY, balance INT);
INSERT INTO wallet VALUES ('Asha', 100), ('Ravi', 50), ('Karan', 10);   -- INSERT
UPDATE wallet SET balance = balance + 20 WHERE user_name = 'Ravi';     -- UPDATE
DELETE FROM wallet WHERE user_name = 'Karan';                          -- DELETE

-- MERGE: Asha exists -> update, Neha is new -> insert
CREATE TABLE topups (user_name VARCHAR(20), amount INT);
INSERT INTO topups VALUES ('Asha', 30), ('Neha', 40);
MERGE INTO wallet w
USING topups t ON w.user_name = t.user_name
WHEN MATCHED THEN UPDATE SET balance = w.balance + t.amount
WHEN NOT MATCHED THEN INSERT VALUES (t.user_name, t.amount);

-- CALL a stored procedure
CREATE PROCEDURE add_bonus(amt INT) LANGUAGE sql AS
$$ UPDATE wallet SET balance = balance + amt; $$;
CALL add_bonus(5);

-- LOCK TABLE works inside a transaction
BEGIN;
LOCK TABLE wallet IN EXCLUSIVE MODE;
COMMIT;

SELECT * FROM wallet ORDER BY user_name;
-- result:
--  user_name | balance
--  Asha      | 135
--  Neha      | 45
--  Ravi      | 75
```

```sql
-- no-run (EXPLAIN output depends on the machine and table statistics)
EXPLAIN SELECT * FROM wallet WHERE user_name = 'Asha';
-- typical result:
-- Index Scan using wallet_pkey on wallet  (cost=0.15..8.17 rows=1 width=62)
--   Index Cond: ((user_name)::text = 'Asha'::text)
```

### 3. DCL - Data Control Language (permissions)
| Command | What it does |
|---|---|
| `GRANT` | Gives a privilege (SELECT, INSERT, ...) to a user/role |
| `REVOKE` | Takes the privilege back |

```sql
DROP TABLE IF EXISTS salaries CASCADE;
DROP ROLE IF EXISTS hr_intern;

CREATE TABLE salaries (emp VARCHAR(20), amount INT);
CREATE ROLE hr_intern;
GRANT SELECT, INSERT ON salaries TO hr_intern;     -- give rights
REVOKE INSERT ON salaries FROM hr_intern;          -- take one back

SELECT privilege_type FROM information_schema.role_table_grants
WHERE grantee = 'hr_intern' AND table_name = 'salaries';
-- result: privilege_type = SELECT   (INSERT was revoked)

DROP TABLE salaries;
DROP ROLE hr_intern;
```

### 4. TCL - Transaction Control Language
Keeps a group of changes **all-or-nothing** (atomic) and reliable.
| Command | What it does |
|---|---|
| `COMMIT` | Makes the changes permanent |
| `ROLLBACK` | Undoes the changes |
| `SAVEPOINT` | Puts a marker inside a transaction so you can roll back only to that point |

```sql
DROP TABLE IF EXISTS marks CASCADE;
CREATE TABLE marks (student VARCHAR(20), score INT);

BEGIN;
INSERT INTO marks VALUES ('Asha', 88);
SAVEPOINT after_asha;
INSERT INTO marks VALUES ('Ravi', 999);   -- typo!
ROLLBACK TO SAVEPOINT after_asha;         -- undo only Ravi's row
INSERT INTO marks VALUES ('Ravi', 79);
COMMIT;

BEGIN;
DELETE FROM marks;                        -- oops
ROLLBACK;                                 -- nothing deleted

SELECT * FROM marks ORDER BY student;
-- result:
--  student | score
--  Asha    | 88
--  Ravi    | 79
```

### 5. DQL - Data Query Language
- Only **reads** data, never changes it.
- Main command: `SELECT` (with conditions to pick exactly the rows/columns you need).

```sql
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE courses (code VARCHAR(10), title VARCHAR(30), credits INT);
INSERT INTO courses VALUES ('CS301', 'DBMS', 4), ('CS302', 'Networks', 3), ('CS303', 'OS', 4);

SELECT title FROM courses WHERE credits = 4 ORDER BY title;
-- result:
--  title
--  DBMS
--  OS
```

**In short:** DDL = shape, DML = rows, DCL = rights, TCL = transactions, DQL = reading.

## ===== Applications of DBMS =====
| Area | What is stored |
|---|---|
| **Banking** | Accounts, deposits, withdrawals, transfers |
| **E-commerce** | Products, carts, orders, customers |
| **Healthcare** | Patient records, diagnoses, prescriptions |
| **Education** | Students, grades, timetables |
| **Social media** | Profiles, posts, likes, friend links |
| **Data science** | Large data sets for analytics and predictions |

## ===== Need for DBMS =====
A DBMS stores and manages **large amounts of data** while keeping it **consistent, accurate and secure**, and lets **many users** read and change it.

Main benefits:
1. **Organizing and managing data** → indexes and fast search make data easy to find.
2. **Security and privacy** → logins, encryption, strict access rules.
3. **Better insights** → raw data turns into useful information for quicker decisions.
4. **Saves time and money** → less duplicate data, more efficient than old file systems.

### Traditional file systems
Before a DBMS, data was kept as **separate files**.
- Example: a small shop keeps `staff.xlsx`, `customers.xlsx` and `daily_sales.txt` as three separate files.
- Files can be text files, spreadsheets, or even paper records in a cabinet.
- Easy to create; **no special software or training** needed.
- Users open the files **directly** from the disk.

The problem: the same customer may be typed in two files with two different phone numbers, nobody controls who opens the salary file, and there is no easy way to "join" files.

### Advantages of DBMS over a file system
| # | Advantage | Meaning | My example |
|---|---|---|---|
| 1 | **Less redundancy** | Data is kept once, centrally | Customer Neha's details live in one `customers` table used by billing, delivery and support |
| 2 | **Integrity and consistency** | A change shows up everywhere it is used | Neha moves house; one UPDATE and all her orders show the new address |
| 3 | **Better security** | Role-based access | Only HR can see the `salary` column |
| 4 | **Relationships** | Related data is linked | `orders.customer_id` points to `customers.id` |
| 5 | **Data independence** | Change storage/schema without changing programs | Add an index on `customer_id`; app queries stay the same but get faster |
| 6 | **Query optimization** | A cost-based optimizer picks the cheapest plan | Uses the index on `customer_id` instead of scanning every order |

Point 2 and 4 in action, with one shared customer row:
```sql
DROP TABLE IF EXISTS orders CASCADE;
DROP TABLE IF EXISTS customers CASCADE;

CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), city VARCHAR(20));
CREATE TABLE orders (order_id INT PRIMARY KEY, customer_id INT REFERENCES customers(id), item VARCHAR(20));

INSERT INTO customers VALUES (1, 'Neha', 'Pune');
INSERT INTO orders VALUES (101, 1, 'Laptop'), (102, 1, 'Mouse');

UPDATE customers SET city = 'Mumbai' WHERE id = 1;   -- change in ONE place

SELECT o.order_id, o.item, c.city
FROM orders o JOIN customers c ON c.id = o.customer_id
ORDER BY o.order_id;
-- result:
--  order_id | item   | city
--  101      | Laptop | Mumbai
--  102      | Mouse  | Mumbai
```

### Role of a DBMS
- Stores and retrieves data **efficiently**.
- Gives a **simple query language** (SQL).
- Keeps data **consistent** with many users at once, using **transactions**.
- Enforces **security** with built-in access control.

### Where plain file systems are still fine
A file system just stores raw files. It has no advanced queries and no relationships, so it suits **simple, low-concurrency** use.
1. **Personal computing** → your photos, documents, videos. Example: NTFS on Windows, ext4 on Linux.
2. **Embedded systems** → small devices that just log data. Example: a router or IoT sensor writing logs to flash memory, with no SQL engine.
3. **Content delivery** → serving static images/videos. Example: NFS sharing media files to a few web servers.

**One line to remember:** use a file system for "just files"; use a DBMS when data is shared, related, large or must be correct.

## ===== DBMS Architecture (1-tier, 2-tier, 3-tier) =====
**DBMS architecture** describes **how users reach the database** to read, write and update data. A good architecture (plus a good **schema** = the blueprint of tables, columns and relationships) helps **consistency, speed and security**.

### 1-Tier architecture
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

### 2-Tier architecture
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

### 3-Tier architecture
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

### Comparison at a glance
| Point | 1-tier | 2-tier | 3-tier |
|---|---|---|---|
| Where DB is | Same machine as user | Separate server | Separate server behind app server |
| Client talks to | Itself | Database | Application server |
| Users | One | Few to moderate | Many |
| Security | Lowest | Medium | Highest |
| Example | MS Access | School library desktop app | Online shopping site |

**One line to remember:** each extra tier adds security and scale, but also cost and delay.

## ===== Practice questions =====

**Q1.** Which SQL group does each command belong to: `GRANT`, `TRUNCATE`, `SAVEPOINT`, `MERGE`, `SELECT`?
<details><summary>Answer</summary>

`GRANT` → DCL, `TRUNCATE` → DDL, `SAVEPOINT` → TCL, `MERGE` → DML, `SELECT` → DQL.
</details>

**Q2.** A college keeps student phone numbers in both the library file and the hostel file. Asha changes her number and only the hostel file is updated. Which problem is this, and how does a DBMS fix it?
<details><summary>Answer</summary>

This is **data redundancy** causing **inconsistency**. A DBMS stores the phone number **once** in a central `students` table that both library and hostel apps read, so one update is seen everywhere.
</details>

**Q3.** Your team builds a food delivery app used by thousands of users on phones. Which architecture should you pick, and why not 2-tier?
<details><summary>Answer</summary>

**3-tier.** The phone app talks to an application server (API), which talks to the DB. In 2-tier, every phone would connect straight to the database: poor scalability, credentials on the client (security risk), and every DB change would need an app update (tight coupling).
</details>

**Q4.** Name the DBMS type: (a) each record has exactly one parent; (b) a record can have many parents; (c) data stored as JSON documents.
<details><summary>Answer</summary>

(a) **Hierarchical** (e.g., IBM IMS). (b) **Network** (e.g., IDS). (c) **NoSQL - document** (e.g., MongoDB).
</details>

### One line to remember
**A DBMS is the manager between data and users: it removes duplication, keeps data correct and safe, speaks SQL (DDL/DML/DCL/TCL/DQL), comes in relational and NoSQL families, and is usually deployed as 3-tier in real apps.**
