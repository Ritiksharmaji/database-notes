# Same User model with Mongoose (illustration)
> Part of **MongoDB Projects** (GeeksforGeeks MongoDB tutorial, section 13). Notes are in my own words.

**Mongoose** is an **ODM** (Object Data Modeling library). It sits on top of the official driver and adds **schemas**, **validation**, **defaults**, **middleware (hooks)** and **models**. This block is only an illustration; it is not part of the tested project.

```js
// file: models/User.js  (no-run illustration, needs: npm install mongoose)
const mongoose = require("mongoose");
const crypto = require("node:crypto");
const { promisify } = require("node:util");
const scrypt = promisify(crypto.scrypt);

const userSchema = new mongoose.Schema(
  {
    name:         { type: String, required: true, trim: true },
    email:        { type: String, required: true, unique: true, lowercase: true, trim: true },
    passwordHash: { type: String, required: true },
  },
  { timestamps: true }                       // adds createdAt and updatedAt
);

// instance methods
userSchema.methods.setPassword = async function (plain) {
  const salt = crypto.randomBytes(16).toString("hex");
  this.passwordHash = `${salt}:${(await scrypt(plain, salt, 64)).toString("hex")}`;
};
userSchema.methods.checkPassword = async function (plain) {
  const [salt, hex] = this.passwordHash.split(":");
  return crypto.timingSafeEqual(Buffer.from(hex, "hex"), await scrypt(plain, salt, 64));
};

module.exports = mongoose.model("User", userSchema);   // collection name: "users"

// usage:
// await mongoose.connect(process.env.MONGO_URL);       // e.g. mongodb://127.0.0.1:27017/myapp
// const u = new User({ name: "Asha", email: "Asha@Example.com" });
// await u.setPassword("mango-tree-42");
// await u.save();                                     // duplicate email -> error code 11000
// const found = await User.findOne({ email: "asha@example.com" });
// await mongoose.disconnect();
```

| | Official driver (my project) | Mongoose |
|---|---|---|
| Schema | none in code (optional `$jsonSchema` in DB) | defined in JS, checked before saving |
| `unique: true` | you call `createIndex` | Mongoose builds the index (it is an index, **not** a validator) |
| `lowercase`, `trim` | you write it yourself | schema options |
| Extra package | no | yes |
| Best for | full control, small services | apps with many models and business rules |

---
← [Project: Signup and Login API (Node.js + MongoDB)](01-project-signup-and-login-api.md) | [Section overview](README.md) · [Quick view](notes.md) | [Connecting from Python with pymongo (illustration)](03-connecting-from-python-with-pymongo.md) →
