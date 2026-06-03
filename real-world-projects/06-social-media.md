# 📱 Social Media Database

**Level:** Intermediate → Advanced
**Concepts:** Self-referencing M:N (followers), feeds, likes/comments, denormalized counters.

## ER Diagram

```mermaid
erDiagram
    USERS ||--o{ POSTS : authors
    USERS ||--o{ FOLLOWS : "follower"
    USERS ||--o{ FOLLOWS : "followee"
    POSTS ||--o{ LIKES : receives
    POSTS ||--o{ COMMENTS : has
    USERS ||--o{ LIKES : gives
    USERS ||--o{ COMMENTS : writes

    USERS { int user_id PK
            string username }
    POSTS { bigint post_id PK
            int user_id FK
            int like_count }
    FOLLOWS { int follower_id FK
              int followee_id FK }
```

## Schema (DDL)

```sql
CREATE TABLE users (
    user_id    INT PRIMARY KEY,
    username   VARCHAR(50) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Self-referencing many-to-many
CREATE TABLE follows (
    follower_id INT NOT NULL REFERENCES users(user_id),
    followee_id INT NOT NULL REFERENCES users(user_id),
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (follower_id, followee_id),
    CHECK (follower_id <> followee_id)
);

CREATE TABLE posts (
    post_id    BIGINT PRIMARY KEY,
    user_id    INT NOT NULL REFERENCES users(user_id),
    content    TEXT,
    like_count INT NOT NULL DEFAULT 0,     -- denormalized counter
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE likes (
    user_id INT REFERENCES users(user_id),
    post_id BIGINT REFERENCES posts(post_id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id, post_id)
);

CREATE TABLE comments (
    comment_id BIGINT PRIMARY KEY,
    post_id    BIGINT REFERENCES posts(post_id),
    user_id    INT REFERENCES users(user_id),
    content    TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_follows_followee ON follows(followee_id);
CREATE INDEX idx_posts_user_time ON posts(user_id, created_at DESC);
CREATE INDEX idx_comments_post ON comments(post_id, created_at);
```

## Sample Queries

```sql
-- 1. Home feed: recent posts from people I follow (fan-out on read)
SELECT p.post_id, p.content, p.created_at, u.username
FROM posts p
JOIN follows f ON f.followee_id = p.user_id
JOIN users u ON u.user_id = p.user_id
WHERE f.follower_id = 1
ORDER BY p.created_at DESC
LIMIT 20;

-- 2. Follower / following counts
SELECT
  (SELECT COUNT(*) FROM follows WHERE followee_id = 1) AS followers,
  (SELECT COUNT(*) FROM follows WHERE follower_id = 1) AS following;

-- 3. Mutual follows (friends)
SELECT f1.followee_id AS mutual
FROM follows f1
JOIN follows f2 ON f1.follower_id = f2.followee_id
               AND f1.followee_id = f2.follower_id
WHERE f1.follower_id = 1;

-- 4. Most liked posts this week
SELECT post_id, like_count FROM posts
WHERE created_at >= CURRENT_DATE - 7
ORDER BY like_count DESC LIMIT 10;
```

## Maintain the like counter (trigger)

```sql
-- PostgreSQL
CREATE FUNCTION bump_likes() RETURNS TRIGGER LANGUAGE plpgsql AS $$
BEGIN
  IF TG_OP = 'INSERT' THEN
     UPDATE posts SET like_count = like_count + 1 WHERE post_id = NEW.post_id;
  ELSIF TG_OP = 'DELETE' THEN
     UPDATE posts SET like_count = like_count - 1 WHERE post_id = OLD.post_id;
  END IF;
  RETURN NULL;
END; $$;
CREATE TRIGGER trg_likes AFTER INSERT OR DELETE ON likes
FOR EACH ROW EXECUTE FUNCTION bump_likes();
```

## Optimization Tips

- **Denormalize `like_count`** (maintained by trigger/app) — counting likes per render is too slow.
- Index `follows(followee_id)` for "who follows X" and reverse for "X follows whom."
- **Fan-out on write** (precompute each follower's feed in a `feed` table) for read-heavy feeds; use fan-out on read for users with huge follower counts (celebrities).
- Cache hot feeds in Redis; paginate with keyset (`WHERE created_at < :last`).

## Extend It

- Add `hashtags` (M:N), `notifications`, `direct_messages`, media attachments, and a precomputed `feed` table.
