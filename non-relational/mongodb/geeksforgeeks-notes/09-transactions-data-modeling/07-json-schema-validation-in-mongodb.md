# JSON Schema Validation in MongoDB
> Part of **Transactions and Data Modeling** (GeeksforGeeks MongoDB tutorial, section 9). Notes are in my own words.

MongoDB is schema-flexible, but you can still add **rules** for a collection. **JSON Schema validation** uses the **`$jsonSchema`** operator to say which fields are required, what type they must be, and what values are allowed. The server checks the rules on **every insert and update**.

What you can do with it:
- Set **field types** and **required fields** with `$jsonSchema`.
- Add constraints like **regex patterns**, **number ranges** (`minimum`/`maximum`) and **allowed values** (`enum`).
- The check runs on both **inserts** and **updates**.
- You get structure **without losing** the flexible schema (fields not mentioned are still free).

The three steps: **write the rules → attach them to a collection → test them.**

## Step 1: Create the JSON schema
A schema is an object. The common keywords:

| Keyword | Meaning |
|---|---|
| `bsonType: "object"` | the document must be an object |
| `required: [ ... ]` | these fields must exist |
| `properties: { ... }` | rules per field |
| `bsonType: "string" / "int" / "double" / "date" / "array" ...` | type of a field |
| `pattern` | the string must match this regular expression |
| `minimum` / `maximum` | number range (my addition) |
| `enum` | the value must be one of this list |
| `description` | text shown in the error details to explain the rule |

My schema for a `members` collection: four required fields, two strings, an integer age, and an email that must look like `name@domain.xx`.

```javascript
// no-run
{
  $jsonSchema: {
    bsonType: "object",
    required: ["first_name", "last_name", "age", "email"],
    properties: {
      first_name: { bsonType: "string", description: "first name, text, required" },
      last_name:  { bsonType: "string", description: "last name, text, required" },
      age:        { bsonType: "int",    minimum: 16, description: "whole number, 16 or more" },
      email:      { bsonType: "string",
                    pattern: "^[^@\\s]+@[^@\\s]+\\.[a-zA-Z]{2,}$",
                    description: "must look like an email address" }
    }
  }
}
```

## Step 2: Add the schema to a collection
Pass it as the **`validator`** option of `db.createCollection()`. From now on, bad inserts and updates are **rejected**.

## Step 3: Insert documents and test
This block does steps 1–3 together. Failing inserts are wrapped in `try/catch`, so the script keeps running and we can print the error.

```javascript
db.members.drop();
db.createCollection("members", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["first_name", "last_name", "age", "email"],
      properties: {
        first_name: { bsonType: "string" },
        last_name:  { bsonType: "string" },
        age:        { bsonType: "int", minimum: 16 },
        email:      { bsonType: "string", pattern: "^[^@\\s]+@[^@\\s]+\\.[a-zA-Z]{2,}$" }
      }
    }
  }
});

// A) invalid: the email has no "@"
try {
  db.members.insertOne({ _id: 1, first_name: "Ravi", last_name: "Kumar", age: 22, email: "ravi.kumar-at-mail" });
} catch (e) {
  print(e.code + " " + e.message);
  // result: 121 Document failed validation
  const why = e.errInfo.details.schemaRulesNotSatisfied[0].propertiesNotSatisfied[0];
  print(why.propertyName + ": " + why.details[0].reason);
  // result: email: regular expression did not match
}

// B) invalid: a required field is missing
try {
  db.members.insertOne({ _id: 2, first_name: "Neha", age: 20, email: "neha@mail.com" });
} catch (e) {
  printjson(e.errInfo.details.schemaRulesNotSatisfied[0]);
  // result: { operatorName: 'required', specifiedAs: { required: [ 'first_name', 'last_name', 'age', 'email' ] }, missingProperties: [ 'last_name' ] }
}

// C) valid: passes every rule
printjson(db.members.insertOne({ _id: 3, first_name: "Asha", last_name: "Verma", age: 21, email: "asha@mail.com" }));
// result: { acknowledged: true, insertedId: 3 }

// D) updates are checked too
try {
  db.members.updateOne({ _id: 3 }, { $set: { age: 12 } });
} catch (e) {
  print("update rejected: " + e.message);
  // result: update rejected: Plan executor error during update :: caused by :: Document failed validation
}

print(db.members.countDocuments());
// result: 1
```
Only Asha's document was stored. The invalid writes never reached the collection. For updates, the message has an extra prefix (`Plan executor error during update :: caused by ::`), but the code is still **121**.

Note (my addition): in mongosh, a whole number like `21` is sent as a 32-bit **int**, so it passes `bsonType: "int"`. From other drivers a number may arrive as a **double**; use `bsonType: ["int", "long"]` or `"number"` if you want to accept any numeric type.

## Extra validation options (my addition)
| Option | Values | Meaning |
|---|---|---|
| `validationLevel` | `"strict"` (default) | check every insert and update |
| | `"moderate"` | check inserts, and updates to documents that were already valid |
| `validationAction` | `"error"` (default) | reject invalid writes |
| | `"warn"` | allow the write, but write a warning to the server log |

Add or change rules on an **existing** collection with `collMod`:
```javascript
db.members.drop();
db.members.insertOne({ _id: 1, first_name: "Karan" });          // no rules yet

db.runCommand({
  collMod: "members",
  validator: { $jsonSchema: { required: ["first_name", "email"] } },
  validationLevel: "moderate",
  validationAction: "error"
});

try {
  db.members.insertOne({ _id: 2, first_name: "Meera" });         // missing email
} catch (e) {
  print(e.message);
  // result: Document failed validation
}
printjson(db.getCollectionInfos({ name: "members" })[0].options.validationLevel);
// result: 'moderate'
```

## Benefits of JSON Schema validation
- **Data integrity** — the structure rules are enforced by the server, so fewer bugs slip through from app code.
- **Consistency** — documents keep the same shape and types, which code that reads them depends on.
- **Stops bad data** — incomplete or wrong documents are blocked **before** they are stored.

## SQL ↔ MongoDB (my addition)
| SQL | MongoDB `$jsonSchema` |
|---|---|
| `NOT NULL` | `required: [...]` |
| column type `INT`, `VARCHAR` | `bsonType: "int"`, `"string"` |
| `CHECK (age >= 16)` | `minimum: 16` |
| `CHECK (grade IN ('A','B'))` | `enum: ["A", "B"]` |
| `CHECK (email ~ '...')` | `pattern: "..."` |
| `ALTER TABLE ... ADD CONSTRAINT` | `collMod` with a new `validator` |

## One line to remember
`$jsonSchema` in the collection's `validator` gives MongoDB **NOT NULL, types and CHECK rules**; invalid writes fail with **code 121, "Document failed validation"**.

---
← [Embedded Documents in MongoDB](06-embedded-documents-in-mongodb.md) | [Section overview](README.md) · [Quick view](notes.md) | [Schema Design Patterns (my addition)](08-schema-design-patterns.md) →
