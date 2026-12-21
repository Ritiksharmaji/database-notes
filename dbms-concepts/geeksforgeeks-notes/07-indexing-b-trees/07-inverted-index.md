# Inverted Index
> Part of **File Organization, Indexing, B and B+ Trees** (GeeksforGeeks DBMS tutorial, section 7). Notes are in my own words.

An **inverted index** maps each **term (word)** to the **list of documents** (or pages) that contain it. It is organised **by term, not by document** — like a hash map `word → [doc ids]`. It is the core of **search engines** and full-text search in databases.

Normal (forward) view: document → words. Inverted view: word → documents. Without it, a search would have to scan every document.

## Key features
1. **Fast search** — every term is indexed, so matching documents are found at once.
2. **Quick updates** — new documents can be added efficiently → near real-time search.
3. **Flexible** — supports **Boolean** queries (AND/OR/NOT) and **proximity/phrase** queries.
4. **Compression** — posting lists (the doc-id lists) are compressed with **delta, gamma, variable-byte** encoding.
5. **Stemming and synonyms** — improve accuracy and relevance.
6. **Multilingual** — one system can index many languages.

## Example (my own)
```
Doc 1: "the quick cat chased a mouse"
Doc 2: "a lazy cat slept in the sun"
```
Step 1 — tokenise both. Step 2 — map each term to its documents:
```
term     → documents
a        → 1, 2
cat      → 1, 2
chased   → 1
in       → 2
lazy     → 2
mouse    → 1
quick    → 1
slept    → 2
sun      → 2
the      → 1, 2
```
**Searching "cat sun":** look up `cat` → {1, 2}; look up `sun` → {2}; intersect (AND) → **{2}**; then **rank** the results by relevance.

## Types of inverted index
| Type | Stores | Trade-off |
|---|---|---|
| **Record-level** | term → list of documents | Small, simple |
| **Word-level** | term → list of (document, **position**) pairs | Supports phrase/proximity search, but needs more storage and processing |

Word-level example (my own):
```
T0: "data is power"     T1: "time is money"     T2: "power is time"

is    → (T0,1) (T1,1) (T2,1)
power → (T0,2) (T2,0)
time  → (T1,0) (T2,2)
data  → (T0,0)
money → (T1,2)
```
A word-level index may also store **weights, term frequencies** or other scores.

## Steps to build an inverted index
1. **Fetch documents and remove stop words** — very common words with little meaning (a, an, the, is, he...).
2. **Stem** the words to their root, so variants match: "cats", "catty" → "cat"; "running" → "run". The **Porter stemmer** is a standard tool.
3. **Record document ids**: if the term already exists in the index, add this document to its list; otherwise create a new entry. Optionally store **frequency and positions**.

```
Sample result:
  ant   → doc1
  demo  → doc2
  world → doc1, doc2
```

## Simple implementation idea (in steps, my own pseudocode)
```
docs = { 1: "...", 2: "..." }
index = empty map
for each doc_id, text in docs:
    for each word in lowercase(text).split():
        strip punctuation from word          # otherwise "dog." ≠ "dog"
        if word is a stop word: skip
        word = stem(word)
        add doc_id to index[word]            # use a set to avoid repeats
print index sorted by word
```
(The naive version without the strip/stop-word/stem steps leaves things like `"dog."` as a separate term — a common bug.)

## PostgreSQL full-text search with a GIN inverted index (my addition)
`GIN` (Generalized Inverted iNdex) is exactly an inverted index: lexeme → list of row ids. `to_tsvector` does the tokenising, stop-word removal and stemming.
```sql
DROP TABLE IF EXISTS docs CASCADE;
CREATE TABLE docs (id int PRIMARY KEY, body text);
INSERT INTO docs VALUES
  (1, 'The quick cat chased a mouse'),
  (2, 'A lazy cat slept in the sun'),
  (3, 'Dogs and cats are pets');

-- what goes into the index for one document: stop words gone, words stemmed, positions kept
SELECT to_tsvector('english', 'A lazy cat slept in the sun');
-- result: 'cat':3 'lazi':2 'slept':4 'sun':7

-- the whole inverted index: term → how many documents contain it
SELECT word, ndoc FROM ts_stat($$SELECT to_tsvector('english', body) FROM docs$$) ORDER BY word;
-- result:
--  word  | ndoc
--  cat   |    3      <- "cat" and "cats" stem to the same term
--  chase |    1
--  dog   |    1
--  lazi  |    1
--  mous  |    1
--  pet   |    1
--  quick |    1
--  slept |    1
--  sun   |    1

CREATE INDEX idx_docs_fts ON docs USING gin (to_tsvector('english', body));

SELECT id FROM docs WHERE to_tsvector('english', body) @@ to_tsquery('english', 'cat') ORDER BY id;
-- result: 1, 2, 3
SELECT id FROM docs WHERE to_tsvector('english', body) @@ to_tsquery('english', 'cat & sun') ORDER BY id;
-- result: 2

SET enable_seqscan = off;   -- table is tiny; force the planner to show the GIN path
EXPLAIN (COSTS OFF) SELECT id FROM docs WHERE to_tsvector('english', body) @@ to_tsquery('english', 'cat');
-- plan shape:
--  Bitmap Heap Scan on docs
--    Recheck Cond: (to_tsvector(...) @@ '''cat'''::tsquery)
--    ->  Bitmap Index Scan on idx_docs_fts
--          Index Cond: (to_tsvector(...) @@ '''cat'''::tsquery)
RESET enable_seqscan;
```

## Advantages
- Makes **full-text search fast**.
- Moves the work to **indexing time**: adding a document costs more, searching costs much less.
- **Easy to build** (the basic version is a map of lists).
- The standard structure in **document retrieval and big search engines**.

## Disadvantages
- Needs **a lot of storage**, and **maintenance is costly** on insert, update and delete.
- Results come back in **posting-list order**, not by usefulness, unless a separate **ranking** step is added (my addition: e.g. TF-IDF / BM25, or `ts_rank` in Postgres).

## Forward index vs inverted index (my addition)
| Forward index | Inverted index |
|---|---|
| document → list of words | word → list of documents |
| Easy to build while reading documents | Built by "inverting" the forward index |
| Slow to answer "which docs contain X?" | Fast to answer "which docs contain X?" |
| Used during indexing / for snippets | Used to answer search queries |

**In short:** inverted index = word → documents; it powers search engines and `tsvector` + GIN in Postgres.

---
← [Bitmap Indexing](06-bitmap-indexing.md) | [Section overview](README.md) · [Quick view](notes.md) | [Practice Problems on B and B+ Trees](08-practice-problems-on-b-and-b-trees.md) →
