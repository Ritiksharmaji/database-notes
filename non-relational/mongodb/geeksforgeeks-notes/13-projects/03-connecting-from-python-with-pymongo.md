# Connecting from Python with pymongo (illustration)
> Part of **MongoDB Projects** (GeeksforGeeks MongoDB tutorial, section 13). Notes are in my own words.

The Django theme is about using MongoDB from a Python web app. Two common ways:

| Way | How it works | Note |
|---|---|---|
| A translator layer (e.g. Djongo) | translates Django ORM queries into MongoDB queries; you change the `ENGINE` in `settings.py` | old projects; not all ORM features map well (my addition) |
| Official **Django MongoDB Backend** (`django-mongodb-backend`) | official MongoDB engine for Django (my addition) | the recommended path for new Django projects |
| Plain **pymongo** | call MongoDB directly from views or services | simplest, full control |

The plain pymongo version of our login lookup (no-run illustration):
```python
# no-run illustration — needs: pip install pymongo
import os
from pymongo import MongoClient, ASCENDING
from pymongo.errors import DuplicateKeyError

client = MongoClient(os.environ.get("MONGO_URL", "mongodb://127.0.0.1:27017"))
users = client["myapp"]["users"]
users.create_index([("email", ASCENDING)], unique=True)

try:
    users.insert_one({"name": "Asha", "email": "asha@example.com", "passwordHash": "<salt>:<hash>"})
except DuplicateKeyError:
    print("An account with this email already exists")

user = users.find_one({"email": "asha@example.com"}, {"_id": 0, "name": 1})
print(user)            # {'name': 'Asha'}
client.close()
```
For hashing in Python, `hashlib.scrypt` is the built-in equivalent of Node's `crypto.scrypt`. (my addition)

A Django `settings.py` using the official backend looks like this (illustration):
```python
# no-run illustration
DATABASES = {
    "default": {
        "ENGINE": "django_mongodb_backend",
        "HOST": os.environ["MONGO_URL"],      # e.g. mongodb+srv://<user>:<password>@<cluster-host>/
        "NAME": "myapp",
    }
}
```

---
← [Same User model with Mongoose (illustration)](02-same-user-model-with-mongoose.md) | [Section overview](README.md) · [Quick view](notes.md) | [MongoDB Engineer: Roles and Skills](04-mongodb-engineer-roles-and-skills.md) →
