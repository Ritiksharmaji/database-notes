# Mini project: Social Media Data Analysis
> Part of **SQL Clauses** (GeeksforGeeks SQL tutorial, section 6). Notes are in my own words.

My own small schema for a photo/video sharing app. Goal: use the clauses of this section (`WHERE`, `WITH`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`, `DISTINCT`, `FETCH ... WITH TIES`, aliases) to answer real questions.

```
 users (user_id PK, username, city, joined_on)
   |1
   |        posts (post_id PK, user_id FK, posted_on, topic, content_type)
   +----< posts
            |1
            +----< likes    (post_id FK, user_id FK)       one row per like
            +----< comments (comment_id PK, post_id FK, user_id FK, body)
```

The whole project is one block so it runs on its own. Results are under each query.

```sql
DROP TABLE IF EXISTS comments, likes, posts, users CASCADE;
CREATE TABLE users (user_id int PRIMARY KEY, username text NOT NULL, city text, joined_on date);
CREATE TABLE posts (post_id int PRIMARY KEY, user_id int REFERENCES users, posted_on date,
                    topic text, content_type text);
CREATE TABLE likes (post_id int REFERENCES posts, user_id int REFERENCES users,
                    PRIMARY KEY (post_id, user_id));
CREATE TABLE comments (comment_id int PRIMARY KEY, post_id int REFERENCES posts,
                       user_id int REFERENCES users, body text);

INSERT INTO users VALUES
 (1,'asha_k','Pune','2024-01-10'),(2,'ravi_s','Delhi','2024-02-15'),
 (3,'neha_m','Mumbai','2024-03-01'),(4,'karan_p','Pune','2024-05-20'),
 (5,'meera_j','Delhi','2024-06-11');
INSERT INTO posts VALUES
 (101,1,'2024-07-01','travel','photo'),(102,1,'2024-07-03','food','video'),
 (103,2,'2024-07-02','tech','text'),  (104,3,'2024-07-05','travel','video'),
 (105,3,'2024-07-06','food','photo'), (106,3,'2024-07-08','tech','video'),
 (107,4,'2024-07-09','food','text'),  (108,5,'2024-07-10','travel','photo');
INSERT INTO likes VALUES
 (101,2),(101,3),(101,4),(102,2),(102,3),(103,1),(103,3),(103,4),(103,5),
 (104,1),(104,2),(104,4),(104,5),(105,1),(106,1),(106,2),(106,5),(108,1),(108,3);
INSERT INTO comments VALUES
 (1,101,2,'Nice place'),(2,103,1,'Useful tip'),(3,104,2,'Wow'),
 (4,104,5,'Where is this?'),(5,106,4,'Great demo'),(6,108,3,'Love it');

-- Q1. How many posts did each user make? (GROUP BY + ORDER BY two keys)
SELECT u.username, COUNT(p.post_id) AS posts
FROM users AS u
LEFT JOIN posts AS p ON p.user_id = u.user_id
GROUP BY u.username
ORDER BY posts DESC, u.username;
--  neha_m  | 3
--  asha_k  | 2
--  karan_p | 1
--  meera_j | 1
--  ravi_s  | 1

-- Q2. Top 3 most-liked posts (LIMIT cuts a tie!)
SELECT post_id, COUNT(*) AS like_count
FROM likes
GROUP BY post_id
ORDER BY like_count DESC, post_id
LIMIT 3;
--  103 | 4
--  104 | 4
--  101 | 3

-- Q3. Same question, but keep ties with the 3rd place (FETCH ... WITH TIES)
SELECT post_id, COUNT(*) AS like_count
FROM likes
GROUP BY post_id
ORDER BY like_count DESC
FETCH FIRST 3 ROWS WITH TIES;
--  104 | 4
--  103 | 4
--  106 | 3
--  101 | 3      (order inside a tie is not fixed; adding post_id to ORDER BY would remove the ties, so sort again in an outer query if you need a fixed order)

-- Q4. Engagement (likes + comments) per topic, using CTEs
WITH like_counts AS (
    SELECT post_id, COUNT(*) AS n FROM likes GROUP BY post_id
),
comment_counts AS (
    SELECT post_id, COUNT(*) AS n FROM comments GROUP BY post_id
)
SELECT p.topic,
       SUM(COALESCE(l.n, 0)) AS likes,
       SUM(COALESCE(c.n, 0)) AS comments,
       SUM(COALESCE(l.n, 0) + COALESCE(c.n, 0)) AS engagement
FROM posts AS p
LEFT JOIN like_counts AS l ON l.post_id = p.post_id
LEFT JOIN comment_counts AS c ON c.post_id = p.post_id
GROUP BY p.topic
ORDER BY engagement DESC;
--  travel |     9 |        4 |         13
--  tech   |     7 |        2 |          9
--  food   |     3 |        0 |          3

-- Q5. Creators who received at least 4 likes in total (HAVING)
SELECT u.username, COUNT(l.user_id) AS likes_received
FROM users AS u
JOIN posts AS p ON p.user_id = u.user_id
LEFT JOIN likes AS l ON l.post_id = p.post_id
GROUP BY u.username
HAVING COUNT(l.user_id) >= 4
ORDER BY likes_received DESC;
--  neha_m | 8
--  asha_k | 5
--  ravi_s | 4

-- Q6. Which cities have users who post videos? (WHERE + DISTINCT)
SELECT DISTINCT u.city
FROM users AS u
JOIN posts AS p ON p.user_id = u.user_id
WHERE p.content_type = 'video'
ORDER BY u.city;
--  Mumbai
--  Pune

-- Q7. Average likes per post, by content type (CTE + GROUP BY)
WITH per_post AS (
    SELECT p.post_id, p.content_type, COUNT(l.user_id) AS n
    FROM posts AS p
    LEFT JOIN likes AS l ON l.post_id = p.post_id
    GROUP BY p.post_id, p.content_type
)
SELECT content_type, ROUND(AVG(n), 2) AS avg_likes
FROM per_post
GROUP BY content_type
ORDER BY avg_likes DESC, content_type;
--  video | 3.00
--  photo | 2.00
--  text  | 2.00

-- Q8. Most active commenter (GROUP BY + ORDER BY + LIMIT 1)
SELECT u.username, COUNT(*) AS comments_written
FROM comments AS c
JOIN users AS u ON u.user_id = c.user_id
GROUP BY u.username
ORDER BY comments_written DESC, u.username
LIMIT 1;
--  ravi_s | 2

-- Q9. Feed paging: newest posts first, page 2, 3 posts per page (LIMIT + OFFSET)
SELECT post_id, posted_on, topic
FROM posts
ORDER BY posted_on DESC
LIMIT 3 OFFSET 3;
--  105 | 2024-07-06 | food
--  104 | 2024-07-05 | travel
--  102 | 2024-07-03 | food
```

What I practised: `WHERE` filters rows before grouping (Q6), `HAVING` filters groups (Q5), CTEs split a hard question into steps (Q4, Q7), and `LIMIT` vs `WITH TIES` changes the answer when values tie (Q2 vs Q3).

---
← [SQL Aliases](10-sql-aliases.md) | [Section overview](README.md) · [Quick view](notes.md)
