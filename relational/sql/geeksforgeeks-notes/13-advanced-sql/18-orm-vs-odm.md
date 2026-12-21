# ORM vs ODM
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

Both are layers between **application code** and the **database**. The difference is the kind of database:
- **ORM** – Object-**Relational** Mapping → relational (SQL) databases.
- **ODM** – Object-**Document** Mapping → document (NoSQL) databases such as MongoDB.

## ORM
Used with **relational databases** that have **structured data** and a **fixed schema**. It maps objects ↔ tables so you avoid writing long SQL.

Characteristics:
- **Structured data** – tables of rows and columns.
- **Defined schema** – structure is decided before data is stored (and changed with migrations).
- **SQL under the hood** – object operations become SQL.

Where it is used:
- **Enterprise applications** on MySQL, PostgreSQL, SQL Server – e-commerce, ERP, banking.
- Where **data consistency** and complex relationships matter.
- **Business-logic-heavy** apps needing advanced queries and **ACID** transactions.

Popular ORMs: **TypeORM, Sequelize, Prisma** (Node.js), **SQLAlchemy, Django ORM** (Python), **Entity Framework** (C#), **Hibernate** (Java).

Illustration – SQLAlchemy with PostgreSQL (Python, not run):
```python
# no-run: illustration
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.orm import declarative_base, Session

Base = declarative_base()

class User(Base):
    __tablename__ = "users"
    id    = Column(Integer, primary_key=True)
    name  = Column(String(50))
    email = Column(String(100), unique=True)

engine = create_engine("postgresql+psycopg://app:<password>@localhost:5432/shop")
Base.metadata.create_all(engine)              # CREATE TABLE IF NOT EXISTS users ...

with Session(engine) as session:
    session.add(User(name="Ravi", email="ravi@example.com"))   # INSERT
    session.commit()
    for u in session.query(User).all():                        # SELECT
        print(u.name, u.email)                                 # Ravi ravi@example.com
```

Illustration – the same model in Prisma (schema file, not run):
```prisma
// no-run: illustration (schema.prisma)
model User {
  id     Int     @id @default(autoincrement())
  name   String  @db.VarChar(50)
  email  String  @unique
  orders Order[]                 // one-to-many
}
model Order {
  id     Int     @id @default(autoincrement())
  amount Decimal
  user   User    @relation(fields: [userId], references: [id])
  userId Int                     // foreign key column
}
```

## ODM
Used with **NoSQL document databases**. Gives **flexible modelling** for semi-structured or changing data that must scale.

Characteristics:
- **Flexible data** – made for unstructured / semi-structured data.
- **Dynamic schema** – no fixed structure needed in advance; documents in one collection may differ.
- **Document-based** – data stored as **JSON-like documents** (BSON in MongoDB), good for **nested** data.

Where it is used:
- **Rapid prototyping** and fast-changing apps – change the shape without big migrations.
- **Large volumes / high read-write** loads – IoT, big data services, often on MongoDB.
- **Scalable apps** – social media, content management, real-time analytics.

Popular ODMs: **Mongoose** (Node.js), **MongoKit / MongoEngine** (Python), **Spring Data MongoDB** and **Morphia** (Java), **Doctrine ODM** (PHP).

Illustration – Mongoose (Node.js, not run):
```javascript
// no-run: illustration
const mongoose = require("mongoose");
await mongoose.connect("mongodb://localhost:27017/shop");

const userSchema = new mongoose.Schema({
  name:  { type: String, required: true },
  email: { type: String, unique: true },
  addresses: [{ city: String, pin: String }],   // nested array – no join table needed
});
const User = mongoose.model("User", userSchema); // collection "users"

await new User({ name: "Ravi", email: "ravi@example.com",
                 addresses: [{ city: "Pune", pin: "411001" }] }).save();
const users = await User.find();                 // db.users.find({})
users.forEach(u => console.log(u.name, u.email)); // Ravi ravi@example.com
```

## Comparison table
| Feature | ORM | ODM |
|---|---|---|
| **Primary use** | objects ↔ relational tables | objects ↔ NoSQL documents |
| **Database type** | relational: MySQL, PostgreSQL, SQL Server | document: MongoDB, CouchDB |
| **Data structure** | tables, rows, columns | flexible documents (JSON/BSON) |
| **Schema** | predefined, rigid | flexible; documents in a collection can differ |
| **Query language** | SQL | the database's own query API (e.g. MongoDB query documents) |
| **Best for** | complex relationships, strict consistency | changing models, horizontal scaling |
| **Relationships** | 1:1, 1:N, N:1, M:N via foreign keys and joins | **embedding** (nested docs, arrays) or references |
| **Example tools** | SQLAlchemy, Hibernate, Sequelize | Mongoose, Doctrine ODM, Morphia |

(my addition) Postgres can also store documents in a `JSONB` column, so a relational DB can cover some "document" needs too:
```sql
DROP TABLE IF EXISTS user_doc CASCADE;
CREATE TABLE user_doc (id INT PRIMARY KEY, doc JSONB);
INSERT INTO user_doc VALUES
 (1, '{"name":"Ravi","addresses":[{"city":"Pune"}]}'),
 (2, '{"name":"Asha","addresses":[{"city":"Delhi"},{"city":"Pune"}],"vip":true}');
SELECT doc->>'name' AS name, jsonb_array_length(doc->'addresses') AS addresses,
       COALESCE((doc->>'vip')::boolean, false) AS vip
FROM user_doc ORDER BY id;
--  name | addresses | vip
-- ------+-----------+-----
--  Ravi |         1 | f
--  Asha |         2 | t
```

**One line to remember:** ORM = objects ↔ tables (fixed schema, SQL); ODM = objects ↔ documents (flexible schema, nested data).

---
← [Object-Relational Mapping (ORM)](17-object-relational-mapping.md) | [Section overview](README.md) · [Quick view](notes.md) | [ODBC (Open Database Connectivity)](19-odbc.md) →
