# $mul (multiply a stored field)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$mul`** multiplies a numeric field by a number, **directly in the database**. You do not need to read the value first.

Key points:
- **Direct arithmetic update** — changes the stored number.
- **Atomic per document**.
- **Numbers only** — works with int, long, double (and decimal). Non-numeric values cause an **error**.
- **Missing field** — the field is **created with the value `0`** (because 0 × anything = 0). I tested this on MongoDB 9: it is 0.
- **Type conversion** — mixed number types follow BSON numeric rules (table below).

## Syntax
```javascript
// no-run
{ $mul: { <field>: <number> } }
```

| Part | Meaning |
|---|---|
| `<field>` | the field to change |
| `<number>` | the number to multiply it by |

## Mixed numeric types
When the two numbers have different types, the result type is:

| field type \ multiplier type | 32-bit int | 64-bit int (Long) | double |
|---|---|---|---|
| **32-bit int** | 32-bit int (or 64-bit if it overflows) | 64-bit int | double |
| **64-bit int** | 64-bit int | 64-bit int | double |
| **double** | double | double | double |

(my addition) If either side is a **Decimal128** (`NumberDecimal`), the result is Decimal128.

## Examples: multiply, embedded field, missing field, mixed types
```javascript
db.items.drop();
db.items.insertMany([
  { _id: 1, name: "rice",  price: NumberDecimal("40.00"), stock: { packs: 10 } },
  { _id: 2, name: "sugar", price: 45.5 }
]);

// 1) multiply a field (Decimal keeps exact money values)
db.items.updateOne({ name: "rice" }, { $mul: { price: NumberDecimal("1.10") } });
print(db.items.findOne({ name: "rice" }).price);
// result: Decimal128('44.0000')

// 2) multiply an embedded field
db.items.updateOne({ name: "rice" }, { $mul: { "stock.packs": 3 } });
print(db.items.findOne({ name: "rice" }).stock.packs);
// result: 30

// 3) field does not exist -> created as 0
db.items.updateOne({ name: "sugar" }, { $mul: { batchNumber: NumberInt(230) } });
print(db.items.findOne({ name: "sugar" }).batchNumber);
// result: 0

// 4) mixed types: double x int stays double
db.items.updateOne({ name: "sugar" }, { $mul: { price: NumberInt(2) } });
const p = db.items.findOne({ name: "sugar" }).price;
print(p, typeof p);
// result: 91 number       <- still a double (mongosh shows 91, the BSON type is double)
// (my addition) double x Decimal128 becomes Decimal128:
db.items.updateOne({ name: "sugar" }, { $mul: { price: NumberDecimal("5") } });
printjson(db.items.findOne({ name: "sugar" }).price);
// result: Decimal128('455.0000000000000')
```

Deliberate error (my addition):
```javascript
// no-run
db.items.updateOne({ name: "sugar" }, { $set: { label: "fresh" } });
db.items.updateOne({ name: "sugar" }, { $mul: { label: 2 } });
// MongoServerError: Plan executor error during update :: caused by :: Cannot apply $mul to a value
// of non-numeric type. {_id: 2} has the field 'label' of non-numeric type string
```

## Important points
- **Numbers only** — non-numeric fields cause errors.
- **Missing field** — treated as 0 before multiplying, so the result is 0.
- **Atomic per document**.
- **Type promotion** — mixed types follow the table above.

---
← [$inc (increment)](29-inc.md) | [Section overview](README.md) · [Quick view](notes.md) | [$rename](31-rename.md) →
