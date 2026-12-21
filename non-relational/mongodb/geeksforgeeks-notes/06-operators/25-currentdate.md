# $currentDate (detail)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

- Sets a field to the **current server time**.
- `{ field: true }` or `{ field: { $type: "date" } }` stores a **Date**.
- `{ field: { $type: "timestamp" } }` stores a **Timestamp** (an internal BSON type).
- If the field does not exist, it is **created**.

```javascript
db.orders.drop();
db.orders.insertOne({ _id: 1, customer: "Asha", status: "new" });
db.orders.updateOne({ _id: 1 }, {
  $set: { status: "shipped" },
  $currentDate: { shippedAt: true, auditTs: { $type: "timestamp" } }
});
const o = db.orders.findOne({ _id: 1 });
print(o.shippedAt instanceof Date, o.auditTs instanceof Timestamp);
// result: true true
```

---
← [Field update operators (overview)](24-field-update-operators.md) | [Section overview](README.md) · [Quick view](notes.md) | [$setOnInsert (detail)](26-setoninsert.md) →
