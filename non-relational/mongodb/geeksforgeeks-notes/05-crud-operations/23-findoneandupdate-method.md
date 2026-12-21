# findOneAndUpdate() Method
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

`findOneAndUpdate()` **finds one document, updates it, and returns it**, atomically. It prevents **race conditions** when many users update the same data.

- **Atomic** — find and update happen as **one** step.
- **Concurrency-safe per document** — but your **application logic** can still have races (for example reading a value, deciding in code, then writing).
- Updates **one** matching document only.
- Can return the **updated** document.
- Supports **upsert**.

## Atomic single-document operations
- **Single-document atomicity** — a write to **one** document is always atomic.
- **No partial updates** — only the fields you name change, and either all of them change or none. (A full replacement happens only if you ask for it, for example `findOneAndReplace()`.)
- **Filter-based** — only documents matching the filter are touched.
- **Document-level isolation** — other operations see the **old** or the **new** document, never something half-written.

## In mongosh
```javascript
// no-run   (syntax template)
db.collection.findOneAndUpdate(
  <filter>,
  <update>,                     // operators or a pipeline
  { projection, sort, upsert, returnDocument: "before" | "after",
    returnNewDocument, maxTimeMS, collation, arrayFilters, hint, writeConcern }
)
```

| Option | Meaning |
|---|---|
| `returnDocument: "after"` | return the document **after** the update (default `"before"`) |
| `returnNewDocument: true` | older mongosh option with the same meaning as `returnDocument: "after"` |
| `upsert: true` | insert if nothing matches |
| `sort` | which document to pick if several match |
| `projection` | which fields to return |

```javascript
db.users.drop();
db.users.insertMany([
  { _id: 1, name: "Asha", email: "asha@old.com", age: 4 },
  { _id: 2, name: "Ravi", email: "ravi@old.com", age: 9 },
  { _id: 3, name: "Neha", email: "neha@old.com", age: 12 }
]);

// Example 1: basic - change Asha's email, return the UPDATED document
printjson(db.users.findOneAndUpdate(
  { name: "Asha" }, { $set: { email: "asha@example.com" } }, { returnDocument: "after" }));
// result: { _id: 1, name: 'Asha', email: 'asha@example.com', age: 4 }

// default: returns the document as it was BEFORE
printjson(db.users.findOneAndUpdate({ name: "Ravi" }, { $inc: { age: 1 } }, { projection: { _id: 0, age: 1 } }));
// result: { age: 9 }

// Example 2: upsert - a book that does not exist yet
db.books.drop();
printjson(db.books.findOneAndUpdate(
  { title: "Wings of Fire" }, { $set: { price: 199 } }, { upsert: true, returnDocument: "after", projection: { _id: 0 } }));
// result: { title: 'Wings of Fire', price: 199 }
// same call again: now it updates the existing book
printjson(db.books.findOneAndUpdate(
  { title: "Wings of Fire" }, { $set: { price: 249 } }, { upsert: true, returnDocument: "after", projection: { _id: 0 } }));
// result: { title: 'Wings of Fire', price: 249 }
print(db.books.countDocuments());
// result: 1

// Example 3: change a "type" field (what Mongoose calls a discriminator key)
db.animals.drop();
db.animals.insertOne({ _id: 1, name: "Bruno", __t: "Dog" });
printjson(db.animals.findOneAndUpdate({ name: "Bruno", __t: "Dog" }, { $set: { __t: "Cat" } }, { returnDocument: "after" }));
// result: { _id: 1, name: 'Bruno', __t: 'Cat' }

// the project example: first user with age >= 5, rename, return the ORIGINAL
printjson(db.users.findOneAndUpdate(
  { age: { $gte: 5 } }, { $set: { name: "Karan" } }, { sort: { _id: 1 }, returnDocument: "before" }));
// result: { _id: 2, name: 'Ravi', email: 'ravi@old.com', age: 10 }

// no match and no upsert -> null
printjson(db.users.findOneAndUpdate({ name: "Nobody" }, { $set: { age: 1 } }));
// result: null
```

## The same with Mongoose (Node.js)
**Mongoose** is an ODM library for Node.js. A **Model** wraps a collection, and `Model.findOneAndUpdate(filter, update, options)` sends the same command.

| Mongoose option | Meaning |
|---|---|
| `new: true` | return the **updated** document (default: the original) |
| `returnDocument: "after"` / `"before"` | the same choice, newer style |
| `upsert: true` | insert if no match |

Note (my addition): **Mongoose 7+ removed callbacks** — the old `Model.findOneAndUpdate(filter, update, opts, (err, doc) => ...)` style no longer works. Use `await` (shown below).

```javascript
// no-run   (Node.js + Mongoose app code)
const mongoose = require("mongoose");

async function main() {
  await mongoose.connect("mongodb://127.0.0.1:27017/campus_app");

  // Example 1: basic usage
  const User = mongoose.model("User", new mongoose.Schema({ name: String, email: String }));
  const user = await User.findOneAndUpdate(
    { name: "Asha" },
    { $set: { email: "asha@example.com" } },
    { new: true }                               // return the updated document
  );
  console.log(user);

  // Example 2: upsert
  const Book = mongoose.model("Book", new mongoose.Schema({ title: String, price: Number }));
  const book = await Book.findOneAndUpdate(
    { title: "Wings of Fire" },
    { $set: { price: 199 } },
    { upsert: true, new: true }                 // update if found, insert if not
  );
  console.log(book);

  // Example 3: change a discriminator key (__t) from Dog to Cat
  const animalSchema = new mongoose.Schema({ name: String }, { discriminatorKey: "__t" });
  const Animal = mongoose.model("Animal", animalSchema);
  const pet = await Animal.findOneAndUpdate(
    { name: "Bruno", __t: "Dog" },
    { $set: { __t: "Cat" } },
    { new: true, overwriteDiscriminatorKey: true }   // newer Mongoose needs this flag (my addition)
  );
  console.log(pet);

  await mongoose.disconnect();
}
main().catch(console.error);
```

## Steps to set up a Mongoose project
1. **Install Mongoose** from npm:

```bash
npm install mongoose
```

2. **Check the installed version:**

```bash
npm list mongoose        # (npm version mongoose also prints version info)
```

3. **Create the project** — a folder, then an `app.js` file:

```bash
mkdir mongoose-demo && cd mongoose-demo
npm init -y && npm install mongoose
```

```javascript
// no-run   (app.js - Node.js + Mongoose)
const mongoose = require("mongoose");

async function run() {
  await mongoose.connect("mongodb://127.0.0.1:27017/campus_app");
  const studentSchema = new mongoose.Schema({ name: String, age: Number }, { collection: "student" });
  const Student = mongoose.model("Student", studentSchema);

  // first student aged 5 or more -> rename to Karan, print the ORIGINAL document
  const original = await Student.findOneAndUpdate(
    { age: { $gte: 5 } },
    { $set: { name: "Karan" } },
    { returnDocument: "before" }
  );
  console.log("Original doc:", original);
  await mongoose.disconnect();
}
run().catch(console.error);
```

4. **Run it:**

```bash
node app.js
```

5. **Check the change** in a GUI tool such as **MongoDB Compass** (or Studio 3T / Robo 3T), or in mongosh with `db.student.find()`.

One line to remember: **`findOneAndUpdate()` returns the before-image by default; ask for `returnDocument: "after"` (Mongoose: `new: true`) to get the updated one.**

---
← [findAndModify() Method](22-findandmodify-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [findOneAndReplace() Method](24-findoneandreplace-method.md) →
