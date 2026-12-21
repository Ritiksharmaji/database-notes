# Types of DBMS
> Part of **Introduction to DBMS** (GeeksforGeeks DBMS tutorial, section 1). Notes are in my own words.


## 1. Relational DBMS (RDBMS)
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

## 2. NoSQL DBMS
- Made for **very large data** and **high speed** where fixed tables become a limit.
- Data is kept as **key-value pairs, documents, graphs or wide columns**.
- **Scales out easily** (add more machines) and handles **unstructured / semi-structured** data.
- Examples: **MongoDB, Cassandra, DynamoDB, Redis**.

## 3. Object-Oriented DBMS (OODBMS)
- Uses OOP ideas: data is stored as **objects** (with attributes and methods).
- Handles **complex data types** and relationships.
- Good for advanced modelling and real-world simulations.
- Examples: **ObjectDB, db4o**.

## 4. Hierarchical DBMS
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

## 5. Network DBMS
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

## 6. Cloud-based DBMS
- Runs on a cloud such as **AWS, Azure or Google Cloud**.
- Gives **scaling on demand, high availability, automatic backups, access from anywhere**.
- Can be relational **or** non-relational. The provider does the maintenance, so less admin work for you.
- Supports distributed access and real-time analytics.
- Examples: **Amazon RDS** (SQL), **MongoDB Atlas** (NoSQL), **Google BigQuery**.

---
← [Components of a DBMS](02-components-of-a-dbms.md) | [Section overview](README.md) · [Quick view](notes.md) | [Relational vs NoSQL databases](04-relational-vs-nosql-databases.md) →
