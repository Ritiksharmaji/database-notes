# ObjectId in MongoDB
> Part of **MongoDB Basics** (GeeksforGeeks MongoDB tutorial, section 3). Notes are in my own words.

Every document has an **`_id`** field that **uniquely identifies** it, and the default type for `_id` is **ObjectId**.
- `_id` is the **primary key** of the collection.
- An ObjectId is a **12-byte BSON** value, with an extremely high chance of being **unique** — even when many servers create ids at the same time, without talking to each other.
- It carries **metadata**: the **time** it was created.

## ObjectId structure
```
  ObjectId('64f1a2b3 c4d5e6f789 012345')
            |------| |--------| |----|
             4 bytes   5 bytes   3 bytes
            timestamp  random    counter
            (seconds   (per      (increments,
            since 1970) process)  random start)

  12 bytes  =  24 hexadecimal characters
```
- **First 4 bytes:** Unix **timestamp** in seconds.
- **Next 5 bytes:** a **random** value, generated once per process.
- **Last 3 bytes:** a **counter**, so ids made in the same second by the same process are still different.

Because the timestamp comes first, ObjectIds created later are (roughly) **bigger**, so sorting by `_id` ≈ sorting by creation time. (my addition)

You can also give an ObjectId yourself, as long as it is unique:

```javascript
db.students.drop();

db.students.insertOne({ _id: ObjectId("64f1a2b3c4d5e6f789012345"), name: "Karan" });
printjson(db.students.findOne());
// result: { _id: ObjectId('64f1a2b3c4d5e6f789012345'), name: 'Karan' }
```

## Example: MongoDB makes the `_id` for you
```javascript
db.student_list.drop();

const r = db.student_list.insertOne({ name: "Neha", course: "MCA" });
print(r.insertedId instanceof ObjectId, r.insertedId.toString().length);
// result: true 24
```
1. We gave no `_id`.
2. The document went into `student_list`.
3. MongoDB (the driver in mongosh) created an ObjectId and put it in `_id`.

## ObjectId methods
| Method | Returns |
|---|---|
| `ObjectId()` / `new ObjectId()` | a **new** ObjectId |
| `toString()` | the **24-character hex string** |
| `toHexString()` (my addition) | the same hex string |
| `getTimestamp()` | the **creation time** as a Date |
| `valueOf()` | the ObjectId value itself (in mongosh it prints as `ObjectId('...')`) |

Fact check (my addition): the old `mongo` shell had an **`.str`** property for the hex string. In mongosh `.str` is **`undefined`** — use `toString()` or `toHexString()`.

```javascript
// 1. create a new ObjectId
const fresh = ObjectId();
print(fresh instanceof ObjectId);
// result: true                      (the value itself changes every run)

// 2-4. use a fixed id so the output is stable
const id = ObjectId("64f1a2b3c4d5e6f789012345");

printjson(id.getTimestamp());
// result: ISODate('2023-09-01T08:37:07.000Z')     <- decoded from the first 4 bytes (0x64f1a2b3)

print(id.toString());
// result: 64f1a2b3c4d5e6f789012345
print(id.toHexString());
// result: 64f1a2b3c4d5e6f789012345

printjson(id.valueOf());
// result: ObjectId('64f1a2b3c4d5e6f789012345')

print(typeof id.str);
// result: undefined                 <- legacy-shell property, not in mongosh
```

## Querying by ObjectId
`_id` always has an index, so finding by `_id` is very fast. Wrap the hex string in `ObjectId(...)` — a plain string will **not** match.

```javascript
db.student_list.drop();
db.student_list.insertOne({ _id: ObjectId("5f92cbf10cf217478ba93561"), name: "Ravi" });

printjson(db.student_list.findOne({ _id: ObjectId("5f92cbf10cf217478ba93561") }));
// result: { _id: ObjectId('5f92cbf10cf217478ba93561'), name: 'Ravi' }

printjson(db.student_list.findOne({ _id: "5f92cbf10cf217478ba93561" }));
// result: null        <- a string is not an ObjectId (my addition)

// bonus: find documents created after a date using an ObjectId built from that time (my addition)
const since = ObjectId.createFromTime(new Date("2020-01-01").getTime() / 1000);
print(db.student_list.countDocuments({ _id: { $gte: since } }));
// result: 1           <- 5f92cbf1... is from October 2020
```

## ObjectId or custom `_id`?
| Use **ObjectId** when... | Use a **custom `_id`** when... |
|---|---|
| you just need a unique id generated **automatically** | you need **control** over the id's format |
| you like having the **creation time** inside the id | you **already have** a unique id: roll number, email, UUID, an id from another system |
| you want ids that index well (they grow over time) | you want natural lookups like `findOne({ _id: "ADM-2026-001" })` |

One line to remember: **ObjectId = 4-byte time + 5-byte random + 3-byte counter = 24 hex chars; `getTimestamp()` tells when it was made.**

---
← [Data Types in MongoDB](03-data-types-in-mongodb.md) | [Section overview](README.md) · [Quick view](notes.md) | [MongoDB Query](05-mongodb-query.md) →
