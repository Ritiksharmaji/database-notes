# Web Information Retrieval: Vector Space Model
> Part of **Advanced DBMS Topics** (GeeksforGeeks DBMS tutorial, section 8). Notes are in my own words.

**Web Information Retrieval (WIR)** = finding the **relevant** web content for a user's query. It uses ideas from **information retrieval, machine learning and NLP**. Goal: **rank** results by what the user really wants.

Ranking factors: **keyword match**, **link structure** (who links to the page), **content relevance**, **user behavior** (clicks, time on page).

## Preprocessing steps
1. **Tokenization**: split text into words (tokens).
2. **Stop-word removal**: drop very common words ("is", "the", "a").
3. **Stemming / lemmatization**: reduce words to a root ("indexing", "indexed" → "index").
4. **Term-document matrix**: rows = terms, columns = documents, cells = **TF-IDF** weights.

The **query** goes through the **same** steps, then is compared with each document using **cosine similarity**.

## The Vector Space Model (VSM)
- Every document and every query is a **vector**.
- The space has **one dimension per unique term** in the collection (N terms → N dimensions).
- Each component = the **weight** (importance) of that term in that document.
- Most components are 0 → the matrix is **sparse**, so sparse storage is used.

## TF-IDF weighting
**Term Frequency** (how often a term appears in one document, normalized by document length):
```
tf(i, j) = n(i, j) / Σk n(k, j)
   n(i, j)   = count of term i in document j
   Σk n(k,j) = total number of terms in document j
```
**Inverse Document Frequency** (rare terms are more useful) — standard formula (my addition, the page only names IDF):
```
idf(i) = log10( N / df(i) )
   N     = number of documents
   df(i) = number of documents that contain term i
```
**Weight:** `w(i, j) = tf(i, j) × idf(i)`

## Cosine similarity
```
              Σ a_i · b_i
cos(a, b) = ---------------------------
            √(Σ a_i²) · √(Σ b_i²)
```
- Top = **dot product**; bottom = product of the two **lengths**.
- Range **0 to 1** for non-negative weights; **near 1 = very similar**.
- Measures the **angle**, not the size, so a long document is not favored just for being long.
- For length-normalized vectors, ranking by cosine gives the same order as ranking by Euclidean distance.

## Worked example (my own data)
After preprocessing (stop words removed):
```
D1: database index speeds query
D2: database stores data
D3: query query data fast
Q : database query
```
**Step 1: document frequency and IDF** (N = 3)
| Term | df | idf = log10(3/df) |
|---|---|---|
| database | 2 | log10(1.5) = 0.1761 |
| query | 2 | 0.1761 |
| data | 2 | 0.1761 |
| index | 1 | log10(3) = 0.4771 |
| speeds | 1 | 0.4771 |
| stores | 1 | 0.4771 |
| fast | 1 | 0.4771 |

**Step 2: TF and weights** (w = tf × idf; only non-zero terms shown)
| Vector | Term: tf → w |
|---|---|
| D1 (4 words) | database 0.25 → 0.0440, index 0.25 → 0.1193, speeds 0.25 → 0.1193, query 0.25 → 0.0440 |
| D2 (3 words) | database 0.333 → 0.0587, stores 0.333 → 0.1590, data 0.333 → 0.0587 |
| D3 (4 words) | query 0.50 → 0.0880, data 0.25 → 0.0440, fast 0.25 → 0.1193 |
| Q (2 words) | database 0.50 → 0.0880, query 0.50 → 0.0880 |

**Step 3: lengths**
```
|Q|  = √(0.0880² + 0.0880²)                         = 0.1245
|D1| = √(0.0440² + 0.1193² + 0.1193² + 0.0440²)     = 0.1798
|D2| = √(0.0587² + 0.1590² + 0.0587²)               = 0.1794
|D3| = √(0.0880² + 0.0440² + 0.1193²)               = 0.1547
```
**Step 4: dot products with Q** (only shared terms count)
```
Q·D1 = 0.0880×0.0440 (database) + 0.0880×0.0440 (query) = 0.00775
Q·D2 = 0.0880×0.0587 (database)                          = 0.00517
Q·D3 = 0.0880×0.0880 (query)                             = 0.00775
```
**Step 5: cosine and ranking**
```
cos(Q, D1) = 0.00775 / (0.1245 × 0.1798) = 0.3462
cos(Q, D2) = 0.00517 / (0.1245 × 0.1794) = 0.2314
cos(Q, D3) = 0.00775 / (0.1245 × 0.1547) = 0.4026

Ranking: D3 (0.4026) > D1 (0.3462) > D2 (0.2314)
```
Why D3 wins: it says "query" twice and has fewer extra words, so its vector points **closer** to Q. D1 matches both query words, but its two rare words (index, speeds) pull its angle away.

The same calculation in SQL (my addition):
```sql
DROP TABLE IF EXISTS doc_term CASCADE;
-- one row per word occurrence, after stop words are removed
CREATE TABLE doc_term (doc TEXT, term TEXT);
INSERT INTO doc_term VALUES
  ('D1','database'),('D1','index'),('D1','speeds'),('D1','query'),
  ('D2','database'),('D2','stores'),('D2','data'),
  ('D3','query'),('D3','query'),('D3','data'),('D3','fast'),
  ('Q','database'),('Q','query');                      -- the user query

WITH tf AS (            -- tf = count of term / total words in that doc
  SELECT doc, term, COUNT(*)::numeric / SUM(COUNT(*)) OVER (PARTITION BY doc) AS tf
  FROM doc_term GROUP BY doc, term
),
idf AS (                -- idf = log10(N / df), N = 3 documents (query not counted)
  SELECT term, log(3.0 / COUNT(DISTINCT doc)) AS idf
  FROM doc_term WHERE doc <> 'Q' GROUP BY term
),
w AS (
  SELECT tf.doc, tf.term, tf.tf * idf.idf AS w
  FROM tf JOIN idf USING (term)
),
len AS (SELECT doc, sqrt(SUM(w * w)) AS len FROM w GROUP BY doc)
SELECT d.doc,
       round(SUM(d.w * q.w) / (ld.len * lq.len), 4) AS cosine
FROM w d
JOIN w q   ON q.term = d.term AND q.doc = 'Q'
JOIN len ld ON ld.doc = d.doc
JOIN len lq ON lq.doc = 'Q'
WHERE d.doc <> 'Q'
GROUP BY d.doc, ld.len, lq.len
ORDER BY cosine DESC;
-- result:
--  doc | cosine
--  D3  | 0.4026
--  D1  | 0.3462
--  D2  | 0.2314
```

## Pivoted document length normalization
- Problem: normal length normalization **favors short documents** too much.
- Fix: **pivoted normalization** tilts the normalization around a "pivot" length — it **lowers** the score boost of short documents and **raises** long documents that cover more topics.
- Result: fairer ranking across short and long documents.

## Limitations of VSM
- **Bag of words**: word order and grammar are ignored ("dog bites man" = "man bites dog").
- **No meaning**: synonyms are different dimensions, so "car" and "automobile" don't match.
- **Sparsity**: many terms appear in only a few documents.

## Improvement: Generalized VSM (GVSM)
Captures **semantic similarity** between terms using **term correlations** or a knowledge base like **WordNet**, so related words (synonyms) can still match.

## Advantages of WIR + VSM
- **Simple and effective**: easy to build and scale.
- **Fast**: vector math allows real-time retrieval.
- **Customizable**: filters and extra ranking signals can be added.
- **Scalable**: works for web-sized collections.

**One line to remember:** turn text into TF-IDF vectors, then rank documents by the cosine of the angle to the query vector.

---
← [Future Work in Geographic Information Systems (GIS)](07-future-work-in-geographic-information-systems.md) | [Section overview](README.md) · [Quick view](notes.md)
