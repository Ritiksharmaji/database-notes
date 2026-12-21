# Database, Collection and Document
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

MongoDB is a **document-oriented NoSQL** database. It does not store data in **tables and rows**. It stores **JSON-like documents** in a **flexible** format.

```
   MongoDB server
   ├── database: college              <- container of collections
   │     ├── collection: students     <- group of documents (like a table)
   │     │     ├── { _id: 1, name: "Asha", age: 20 }     <- document (like a row)
   │     │     └── { _id: 2, name: "Ravi", hobbies: [...] }
   │     └── collection: courses
   └── database: library
         └── collection: books
```

- **Database** — a **container for collections**. One server can hold **many databases**, and each database is **isolated** from the others (its own collections, files and permissions).
- **Collection** — the MongoDB version of a **table**. It holds documents. It does **not force a fixed schema**, so two documents in the same collection can have **different fields and data types**.
- **Document** — the smallest unit of data. A set of **field–value pairs** (key–value pairs), like a **row**, but it can also hold **nested documents** and **arrays**. You can add a new field to one document without touching the others.

## BSON and JSON
- Internally MongoDB stores documents as **BSON** ("Binary JSON").
- You **read and write them as JSON-like text**. The drivers and the shell **convert JSON to BSON** for you.
- BSON has more types than JSON, for example `ObjectId`, `Date`, `Int32`, `Int64`, `Decimal128`. (my addition)

## Mapping to relational terms

| Relational (MySQL, PostgreSQL) | MongoDB | Difference |
|---|---|---|
| database | database | same idea |
| table | **collection** | no fixed structure |
| row | **document** | can be nested (sub-documents, arrays) |
| column | **field** (key–value pair) | each document can have its own set of fields |
| primary key | `_id` field | added automatically if you leave it out |

## Example of one document
A single student, written as JSON:

```
{
  "name":   "Priya",
  "age":    20,
  "gender": "Female",
  "dept":   "IT"
}
```

## Example of a collection
A collection is just **many documents grouped together**. Values may repeat (two students called "Arjun" is fine; only `_id` must be unique):

```
[
  { "name": "Arjun", "age": 21, "gender": "Male",   "dept": "IT"  },
  { "name": "Meera", "age": 19, "gender": "Female", "dept": "BBA" },
  { "name": "Arjun", "age": 22, "gender": "Male",   "dept": "History" },
  { "name": "Vikram","age": 20, "gender": "Male",   "dept": "IT", "hostel": true }
]
```

The last document has an extra field `hostel`. That is allowed: this is the **flexible schema**.

One line to remember: **database > collection > document > field; collections do not force a schema.**

---
← [MongoDB CRUD Operations (overview)](01-mongodb-crud-operations.md) | [Section overview](README.md) · [Quick view](notes.md) | [Create a Database and Collection (mongosh)](03-create-a-database-and-collection.md) →
