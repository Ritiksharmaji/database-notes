# MongoDB Projects

GeeksforGeeks MongoDB tutorial — section 13. Notes are in my own words.

The project pages in this section share one theme: **connect an application to MongoDB and build a real feature on it**. The themes are:

| Theme | What it is about | Where it is covered here |
|---|---|---|
| Connect a Node app with an ODM | install an ODM, connect with a URI, define a schema + model, run CRUD, close the connection | Mongoose version of the User model |
| Signup form with Node + MongoDB | read a form, save the new user in a collection, show success | my signup API (`POST /signup`) |
| Login form with Node + MongoDB | check a user's name/password, keep private pages for logged-in users | my login API (`POST /login`) |
| Connect a Django project to MongoDB | use MongoDB as the backend of a Python web framework | Python (pymongo) connect example |
| MongoDB engineer roles and skills | the jobs and the skills they need | Career skills summary |

Instead of copying those pages, I built **one small original project**: a **signup / login REST API** with Node.js, the official `mongodb` driver and Node's built-in `crypto.scrypt` for password hashing. I ran it against a local MongoDB 9.0 and the output below is real. (my addition — the project is my own)

## Topics

- [x] Project: Signup and Login API (Node.js + MongoDB) → [`01-project-signup-and-login-api.md`](01-project-signup-and-login-api.md)
- [x] Same User model with Mongoose (illustration) → [`02-same-user-model-with-mongoose.md`](02-same-user-model-with-mongoose.md)
- [x] Connecting from Python with pymongo (illustration) → [`03-connecting-from-python-with-pymongo.md`](03-connecting-from-python-with-pymongo.md)
- [x] MongoDB Engineer: Roles and Skills → [`04-mongodb-engineer-roles-and-skills.md`](04-mongodb-engineer-roles-and-skills.md)
- [x] Career Skills Summary → [`05-career-skills-summary.md`](05-career-skills-summary.md)
- [x] Six Project Ideas → [`06-six-project-ideas.md`](06-six-project-ideas.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
