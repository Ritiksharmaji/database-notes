# BSON
> Part of **MongoDB Basics** (GeeksforGeeks MongoDB tutorial, section 3). Notes are in my own words.

**BSON** (Binary JSON) is a **binary encoding** of JSON-like documents. It was made for **efficient storage** and **fast processing**, and MongoDB uses it for everything.
- It is a **binary** version of JSON.
- It **stores and transfers** data efficiently.
- It has **more, and more precise, data types** than JSON.
- It is **faster to scan** (traverse) and read.
- It is **not human-readable** (you need a tool to view it).
- It is used by high-performance databases, especially **MongoDB**.

## Why BSON is needed
JSON has limits: few types and slower machine processing. BSON fixes them.
- It solves JSON's **limitations**.
- It adds types like **ObjectId**, **Date**, **Binary**, **int/long**, **Decimal128**.
- It encodes data **more precisely** (a 64-bit integer stays a 64-bit integer).
- It enables **efficient storage** and **fast queries**.
- It is MongoDB's **main data format** — on disk, on the network and in drivers.
- It suits applications that need a **robust and efficient** format.

## BSON structure
A BSON document has three parts:
1. **Document size** — the first **4 bytes** hold the **total size** of the document in bytes (little-endian int32).
2. **Elements** — one after another. Each element = **type byte** + **field name** (ending with a `0x00` byte) + **value** (encoded according to its type, with a length prefix for strings).
3. **End of object (EOO)** — a final **`0x00`** byte, so the reader knows where the document ends.

Because of the size and length prefixes, a reader can **skip** a field without reading it — this is why BSON is fast to traverse. (my addition)

### Example: JSON
```javascript
// no-run
// a JSON document
{"hello": "world"}
```

### Example: the same document in BSON
```
 16 00 00 00                  total size = 0x16 = 22 bytes
 02                           type 0x02 = string
 68 65 6c 6c 6f 00            field name "hello" + 0x00
 06 00 00 00                  string length = 6 ("world" + its 0x00)
 77 6f 72 6c 64 00            "world" + 0x00
 00                           end of object (EOO)
```
4 + 1 + 6 + 4 + 6 + 1 = **22 bytes**. mongosh's `bsonsize()` confirms it (my addition):

```javascript
print(bsonsize({ hello: "world" }));
// result: 22
```

Real bytes from a MongoDB dump on my Mac (my addition). I stored `{ _id: 1, hello: "world" }` in a throwaway database, dumped it with `mongodump`, and looked at the file with `xxd`:

```bash
$ xxd dump/nosqlnotes_tmp_mg01/greetings.bson
00000000: 1f00 0000 105f 6964 0001 0000 0002 6865  ....._id......he
00000010: 6c6c 6f00 0600 0000 776f 726c 6400 00    llo.....world..
```
- `1f 00 00 00` = size **31** bytes (the 22 bytes above + 9 for the `_id` element).
- `10` = type **int32**, then `_id\0`, then `01 00 00 00` = the number **1**.
- Then the same `02 hello\0 06000000 world\0` element as above, and the final `00`.

## BSON data types
| Type | What it holds | Size | Used for |
|---|---|---|---|
| **Double** | 64-bit IEEE 754 floating point | 8 bytes | decimal numbers |
| **String** | UTF-8 text | variable (length prefix) | text |
| **Object** | embedded document | variable (length prefix) | nested documents |
| **Array** | ordered list of any BSON values | variable (length prefix) | lists |
| **Binary data** | raw bytes | variable (length prefix) | files, images, hashes |
| **Undefined** | old "undefined" value | 0 bytes of value (my correction: source says 1) | **deprecated** |
| **ObjectId** | 12-byte id | 12 bytes | unique document ids |
| **Boolean** | true / false | 1 byte | logic values |
| **Date** | 64-bit int, ms since Unix epoch | 8 bytes | date and time |
| **Null** | null | 0 bytes of value (my correction: source says 1) | missing / empty values |
| **Regular expression** | pattern + options | variable (two C-strings) | stored regexes |
| **DBPointer** | pointer to a document in another collection | variable | **deprecated** — use DBRef or a plain id |
| **JavaScript** | code (optionally with scope) | variable (length prefix) | stored code (scope variant deprecated) |
| **Symbol** | symbol | variable (length prefix) | **deprecated** |
| **Decimal128** | 128-bit decimal | 16 bytes | **money**, high precision |
| **MinKey** | lower than every value | 0 bytes of value | lowest bound in comparisons |
| **MaxKey** | higher than every value | 0 bytes of value | highest bound in comparisons |
| 32-bit int (my addition) | whole number | 4 bytes | counts, ages |
| 64-bit int / long (my addition) | whole number | 8 bytes | large numbers |
| Timestamp (my addition) | seconds + counter | 8 bytes | replication internals |

(Every element also has a 1-byte type code and the field name; the sizes above are for the **value** part.)

## Advantages of BSON
- **Light and efficient** — fast to parse and traverse, and it has extra types.
- **Rich data types** — dates, binary, high-precision decimals; important for finance and big systems.
- **Fast parsing** — binary format, good for real-time systems and for MongoDB.
- **Schema flexibility** — like JSON, BSON does not force a schema, so the data shape can change without big migrations.

Small honesty note (my addition): BSON is **not always smaller** than JSON. Length prefixes and fixed-size numbers can make it bigger (`{"a":1}` is 7 bytes as JSON and 12 bytes as BSON). Its real win is **speed and types**, not size.

## Using BSON in MongoDB
- MongoDB **stores** every document internally as **BSON**.
- BSON is also used for **reading**, **writing** and **network communication** between drivers and the server.
- The **driver** encodes your objects to BSON and decodes BSON back to objects for you.
- **`mongodump`** exports data as `.bson` files.
- **`bsondump`** turns a `.bson` file into readable **JSON** (Extended JSON).

```bash
# no-run (template)
bsondump --outFile=output.json input.bson
```

Real run on my Mac with the file dumped above (my addition):

```bash
$ bsondump dump/nosqlnotes_tmp_mg01/greetings.bson
{"_id":{"$numberInt":"1"},"hello":"world"}
2026-12-21T21:16:35.860+0530	1 objects found
```
`{"$numberInt":"1"}` is **Extended JSON**: a way to write BSON types in JSON text without losing the type. mongosh has the same converter as `EJSON`:

```javascript
print(EJSON.stringify({ price: NumberDecimal("19.99"), at: ISODate("2026-03-15") }));
// result: {"price":{"$numberDecimal":"19.99"},"at":{"$date":"2026-03-15T00:00:00Z"}}
```

## Converting JSON ↔ BSON
- Many tools and libraries convert between the two (every MongoDB driver does it).
- **`mongoimport`** / **`mongoexport`** — read and write **JSON or CSV** (human-friendly, may lose some type detail).
- **`mongorestore`** / **`bsondump`** — read **BSON** dumps (exact, keeps every type).

```bash
# no-run (template from the source; -d is the database name)
mongorestore -d mydatabase /path/to/file.bson
```

Real run, restoring the dumped file into another throwaway database, then dropping it (my addition):

```bash
$ mongorestore --uri=mongodb://127.0.0.1:27017 --db=nosqlnotes_tmp_mg01b --collection=greetings dump/nosqlnotes_tmp_mg01/greetings.bson
... finished restoring `nosqlnotes_tmp_mg01b.greetings` (1 document, 0 failures)
... 1 document(s) restored successfully. 0 document(s) failed to restore.
```

## Use cases of BSON
- **Database storage** — efficient documents and fast queries, with types like ObjectId and Date.
- **Network transfer** — a compact binary format between app and database.
- **Real-time applications** — low overhead, good for games, social media, analytics.

## BSON vs JSON
| JSON | BSON |
|---|---|
| **text**, human-readable | **binary**, machine-friendly |
| few data types | rich types: ObjectId, Date, Binary, int/long, Decimal128 |
| slower to parse and scan | faster to parse and access fields |
| less efficient for database storage | efficient to store and query (MongoDB) |
| bigger for sending over a network (per the source; see my note above) | compact and quick to transfer |
| good for simple data exchange (APIs, config) | good for high-performance and real-time systems |

One line to remember: **BSON = size prefix + typed elements + 0x00; it is how MongoDB stores and sends documents, and it adds the types JSON is missing.**

---
← [JSON](06-json.md) | [Section overview](README.md) · [Quick view](notes.md)
