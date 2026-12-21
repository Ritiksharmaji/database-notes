# Integration Databases in NoSQL
> Part of **NoSQL Tools and Ecosystem** (GeeksforGeeks NoSQL tutorial, section 7). Notes are in my own words.


## What it is
An **integration database** is a database that **collects data from many different sources** and keeps it in **one combined system**. In the NoSQL world, it lets many applications and services **share, process and analyse** the same data.

Main traits:
- It **pulls data from many sources** (other databases, apps, APIs, devices).
- It gives **one unified view** of all that data.
- It accepts **many data formats**, because the NoSQL schema is **flexible**.
- It makes **sharing and processing** of data more efficient.

Example (my own): a college has a **CRM** (admissions), an **LMS** (courses and marks) and a **payments app**. An integration database pulls all three into one `students` store, so the dean's dashboard sees the full picture of Asha in one place.

```
  CRM (SQL)       LMS (JSON API)      Payments (CSV)      IoT door sensors
      |                 |                   |                    |
      +-----------------+---------+---------+--------------------+
                                  |
                       1. extract   (collect)
                       2. transform (clean, same format)
                       3. integrate (merge, remove duplicates)
                                  |
                                  v
                    +-----------------------------+
                    |   NoSQL integration store   |   4. store (scaled out)
                    +-----------------------------+
                         |          |          |
                    5. access: queries / APIs / dashboards
                         |
                    6. analysis and reports
```

## How it works (six steps)
1. **Data extraction**: gather the raw data from its sources: databases, web apps, cloud services, APIs and IoT devices.
2. **Data transformation**: **clean** the data, **filter** out bad rows and **convert** everything to one common format, so it can be processed together.
3. **Data integration**: **combine and link** the cleaned data into a single dataset. This step must deal with **duplicate** and **conflicting** records (for example the same student with two spellings).
4. **Data storage**: save the integrated data in a NoSQL database that can be **managed and scaled** as it grows.
5. **Data access**: apps, services and users read the data through **queries, APIs or dashboards**.
6. **Data analysis and reporting**: analyse the data to make **reports and insights** that help people make decisions.

Steps 1 to 3 are often called **ETL** (Extract, Transform, Load). (my addition)

## Features
| Feature | What it means |
|---|---|
| **Schema flexibility** | Data with different shapes can live together; no fixed table layout is needed. |
| **Real-time synchronization** | Changes in the connected systems flow in continuously, so data stays up to date. |
| **Distributed storage** | Data is spread over several servers, which improves speed. |
| **High availability** | Data stays reachable even when some machines fail. |
| **Horizontal scalability** | When data grows, you add more servers instead of buying a bigger one. |

## Challenges (disadvantages)
- **Data quality problems**: wrong or missing values in a source give wrong results after merging.
- **Data duplication**: the same fact may end up stored in more than one place, and the copies can disagree.
- **Security and privacy**: one store that holds *everything* is a valuable target, so protecting it (access control, encryption, masking personal data) is harder.

A classic design warning (my addition): when **many applications write directly** into one shared integration database, every app depends on the same schema, and changing it becomes risky. Many teams prefer each service to own its database and share data through **APIs or events**, and use the integration store mainly for **reading and analytics**.

## Demo: a tiny integration pipeline in MongoDB (my addition)
Two "source systems" store students in different shapes. We transform both into one shape, merge them, remove the duplicate, and write the result into a unified collection with `$merge`.

```javascript
db.crm_students.drop();
db.lms_users.drop();
db.students_unified.drop();

// Source 1: CRM uses full_name and email_id
db.crm_students.insertMany([
  { _id: "c1", full_name: "Asha Rao",  email_id: "ASHA@example.com", city: "Pune" },
  { _id: "c2", full_name: "Ravi Kumar", email_id: "ravi@example.com", city: "Delhi" }
]);
// Source 2: LMS uses name, mail and has course data
db.lms_users.insertMany([
  { _id: 101, name: "Asha Rao",  mail: "asha@example.com", courses: ["DB101"] },
  { _id: 102, name: "Neha Shah", mail: "neha@example.com", courses: ["JS201", "DB101"] }
]);

// 1 extract + 2 transform: same field names, lower-case emails
db.crm_students.aggregate([
  { $project: { _id: 0, email: { $toLower: "$email_id" }, name: "$full_name", city: 1 } },
  { $unionWith: {
      coll: "lms_users",
      pipeline: [ { $project: { _id: 0, email: { $toLower: "$mail" }, name: 1, courses: 1 } } ]
  } },
  // 3 integrate: one document per email (removes the duplicate Asha)
  { $group: {
      _id: "$email",
      name:    { $first: "$name" },
      city:    { $max: "$city" },
      courses: { $push: "$courses" }
  } },
  { $project: {
      name: 1, city: 1,
      courses: { $reduce: { input: "$courses", initialValue: [],
                            in: { $setUnion: ["$$value", "$$this"] } } }
  } },
  // 4 store
  { $merge: { into: "students_unified", whenMatched: "replace" } }
]);

// 5 access
printjson(db.students_unified.find().sort({ _id: 1 }).toArray());
// result: [
//   { _id: 'asha@example.com', name: 'Asha Rao', city: 'Pune', courses: [ 'DB101' ] },
//   { _id: 'neha@example.com', name: 'Neha Shah', city: null, courses: [ 'DB101', 'JS201' ] },
//   { _id: 'ravi@example.com', name: 'Ravi Kumar', city: 'Delhi', courses: [] }
// ]
```

Notice the challenges in action: Neha has no city (a **data quality** gap), and Asha appeared **twice** in the sources (**duplication**), which the `$group` step removed.

**One line to remember:** An integration database **extracts, cleans, merges and stores** data from many systems so everyone reads one unified view; watch out for bad data, duplicates and security.

---
← [AWS DynamoDB: Introduction to NoSQL Workbench](01-aws-dynamodb-introduction-to-nosql-workbench.md) | [Section overview](README.md) · [Quick view](notes.md) | [How NoSQL Systems Handle Big Data Problems](03-how-nosql-systems-handle-big-data-problems.md) →
