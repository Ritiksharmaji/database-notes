# JSON
> Part of **MongoDB Basics** (GeeksforGeeks MongoDB tutorial, section 3). Notes are in my own words.

**JSON** (JavaScript Object Notation) is a **light, text-based format** for structured data.
- Used everywhere: **APIs**, **config files**, data exchange between **client and server**.
- It is **plain text**.
- It is **easy for humans to read**, because it is made of key-value pairs.
- It came from JavaScript, but it is **language-independent**: almost every language can read and write it.
- It supports **objects, arrays, strings, numbers, booleans and null** — and nothing else (no dates, no binary — my addition).

## JSON data flow: server to client
```
  SERVER (Java / Python / Node...)                  CLIENT (browser / mobile app)
  +----------------------------+                    +-----------------------------+
  | object in memory           |                    |                             |
  |  { name: "Asha", age: 21 } |                    |  JSON.parse(text)           |
  |        |  serialize        |  HTTP response     |        |                    |
  |        v  (stringify)      |  Content-Type:     |        v                    |
  | '{"name":"Asha","age":21}' | -----------------> |  object: data.name -> Asha  |
  +----------------------------+  application/json  +-----------------------------+
```

## JSON vs XML
For web apps JSON is usually preferred over XML because it is **smaller**, **easier to write and read**, and **faster to parse**. The source promises a comparison here but does not give it, so this table is mine (my addition):

| | JSON | XML |
|---|---|---|
| Looks like | `{"name":"Asha","age":21}` | `<student><name>Asha</name><age>21</age></student>` |
| Size | smaller (no closing tags) | bigger |
| Arrays | built in `[ ]` | no real arrays (repeat elements) |
| Data types | string, number, boolean, null, object, array | everything is text |
| Comments | not allowed | allowed |
| Parsing in JS | `JSON.parse()` (built in) | needs a DOM / XML parser |
| Extra features | — | attributes, namespaces, schemas (XSD), XSLT |

## How JSON works in a web application
JSON lets a client and a server built with **different technologies** exchange data.
- **Server side:** data is converted (**serialised**) to a JSON string and sent in the API response.
- **Client side:** the JSON text is **parsed** back into a native object, so the code can use the values.
- Example JSON text: `{"name":"Asha","age":21}` — a name and an age.

## JSON structure
Two building blocks:
- **Object** — **curly braces** `{ }` with `"key": value` pairs separated by commas. Keys **must** be in **double quotes**.
- **Array** — **square brackets** `[ ]` with an **ordered** list of values.

```javascript
// no-run
// a JSON document (not a mongosh script)
{
  "name": "Asha",
  "age": 21,
  "student": true,
  "phone": null,
  "skills": ["Java", "SQL"],
  "address": { "city": "Pune", "pin": "411001" }
}
```

## Parsing JSON in different languages
Every language has its own function or library, but the idea is the same: **text in → object out**. Each example below reads `name` and `age` from `{"name":"Asha","age":21}` and prints `Name: Asha, Age: 21`. These are app code, not mongosh scripts.

**C++** (with the `nlohmann/json` library):
```cpp
// no-run
#include <iostream>
#include <nlohmann/json.hpp>
using json = nlohmann::json;

int main() {
    std::string text = R"({"name":"Asha","age":21})";
    json data = json::parse(text);
    std::cout << "Name: " << data["name"].get<std::string>()
              << ", Age: " << data["age"].get<int>() << std::endl;
}
```

**C** (with the `Jansson` library):
```c
// no-run
#include <stdio.h>
#include <jansson.h>

int main(void) {
    json_error_t err;
    json_t *root = json_loads("{\"name\":\"Asha\",\"age\":21}", 0, &err);
    if (!root) { printf("error: %s\n", err.text); return 1; }
    const char *name = json_string_value(json_object_get(root, "name"));
    int age = (int) json_integer_value(json_object_get(root, "age"));
    printf("Name: %s, Age: %d\n", name, age);
    json_decref(root);              /* free the memory */
    return 0;
}
```

**Java** (with the `org.json` library):
```java
// no-run
import org.json.JSONObject;

public class ReadStudent {
    public static void main(String[] args) {
        JSONObject data = new JSONObject("{\"name\":\"Asha\",\"age\":21}");
        System.out.println("Name: " + data.getString("name") + ", Age: " + data.getInt("age"));
    }
}
```

**Python** (built-in `json` module):
```python
# no-run
import json

data = json.loads('{"name": "Asha", "age": 21}')   # becomes a dict
print(f"Name: {data['name']}, Age: {data['age']}")
```

**C#** (with `Newtonsoft.Json`):
```csharp
// no-run
using System;
using Newtonsoft.Json;

class ReadStudent {
    static void Main() {
        dynamic data = JsonConvert.DeserializeObject("{\"name\":\"Asha\",\"age\":21}");
        Console.WriteLine($"Name: {data.name}, Age: {data.age}");
    }
}
```

**JavaScript** (built-in `JSON.parse`) — this one runs in mongosh too, because mongosh is JavaScript:

```javascript
const text = '{"name":"Asha","age":21}';
const data = JSON.parse(text);                 // text -> object
print(`Name: ${data.name}, Age: ${data.age}`);
// result: Name: Asha, Age: 21

print(JSON.stringify({ name: "Ravi", skills: ["SQL"] }));   // object -> text
// result: {"name":"Ravi","skills":["SQL"]}
```

## Related JSON topics (short notes on the source's topic list)
**Fundamentals**
- **JSON objects in JavaScript** — `{ "key": value }` blocks; read with `obj.key` after parsing.
- **JSON data types** — string (double quotes), number, boolean, null, object, array. No `undefined`, no functions, no dates.
- **JSON vs JavaScript object** — JSON is **text** with strict rules (quoted keys, double quotes, no trailing commas, no functions); a JS object is a **live value in memory** with looser syntax.
- **Comments in JSON** — **not allowed**. Use a field like `"_comment"`, or a format that allows comments (JSONC, JSON5, YAML).

**Methods and operations**
- **`JSON.parse()`** — text → value (optional *reviver* function to transform values).
- **`JSON.stringify()`** — value → text (optional *replacer* and *indent*, e.g. `JSON.stringify(obj, null, 2)`).
- **Map → JSON** — a `Map` stringifies to `{}`; convert first: `JSON.stringify(Object.fromEntries(map))`.
- **JSON → CSV** — take the keys of the first object as the header row, then one line of values per object.
- **Blob → JSON** — in the browser: `JSON.parse(await blob.text())`.
- **Excel → JSON** — read the sheet with a library (for example SheetJS) and turn each row into an object.

**API integration**
- **Fetch API** — `const data = await (await fetch(url)).json();`.
- **JSON Server** — a small npm tool that turns a `db.json` file into a fake REST API for front-end practice.

**Tools and setup**
- **Format JSON in VS Code** — "Format Document" (Shift+Alt+F / Shift+Option+F).
- **Formatters and validators** — tools that pretty-print JSON and point at syntax errors.
- **JSON Server + REST** — see above.

**JSON in programming languages**
- **Python** — `json.loads` / `json.dumps`, `json.load` / `json.dump` for files.
- **Java** — libraries `org.json`, Jackson, Gson to read, write and parse JSON (files or strings).

**Formats compared**
- **JSON vs XML** — table above.
- **YAML vs JSON** — YAML uses indentation, allows comments, nicer for config files; every JSON document is (almost always) valid YAML.
- **JSON vs BSON** — next topic.
- **JSON vs AJAX** — not the same kind of thing: **AJAX** is a technique for making background HTTP requests from a page; **JSON** is the data format those requests usually carry.

**Advanced**
- **JSON Schema** — a JSON document that describes the allowed shape of other JSON (types, required fields). MongoDB uses it for collection validation with `$jsonSchema`.
- **JSON Web Token (JWT)** — a signed token: `header.payload.signature`, each part Base64URL-encoded JSON; used for login sessions in APIs.
- **JSON → CSV / JSON → XML converters** — tools that change the format for other programs.

**Reference / interviews** — a full reference of JSON methods and a set of interview questions exist as separate pages; the key interview points are the ones in this topic.

## Applications of JSON
- **APIs** — the most common format for **API responses**, because it is light.
- **Configuration files** — `package.json`, `tsconfig.json`, VS Code settings...
- **Databases** — some NoSQL databases, like **MongoDB**, store data in a **JSON-like** format (BSON).
- **Data transfer** — moving data between servers and clients.

JSON Schema validation in MongoDB (my addition):

```javascript
db.students.drop();
db.createCollection("students", { validator: { $jsonSchema: {
  bsonType: "object",
  required: ["name", "age"],
  properties: { name: { bsonType: "string" }, age: { bsonType: "int", minimum: 16 } }
} } });

db.students.insertOne({ name: "Asha", age: NumberInt(21) });     // valid
try {
  db.students.insertOne({ name: "Ravi" });                       // age missing
} catch (e) {
  print(e.code, e.errmsg);
}
// result: 121 Document failed validation
print(db.students.countDocuments());
// result: 1
```

One line to remember: **JSON is plain-text objects and arrays with six value types; `JSON.parse` turns text into objects, `JSON.stringify` does the reverse.**

---
← [MongoDB Query](05-mongodb-query.md) | [Section overview](README.md) · [Quick view](notes.md) | [BSON](07-bson.md) →
