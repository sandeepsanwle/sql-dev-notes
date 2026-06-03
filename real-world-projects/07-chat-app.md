# 💬 Chat Application Database

**Level:** Intermediate → Advanced
**Concepts:** Conversations, membership, high-volume messages, partitioning, read receipts.

## ER Diagram

```mermaid
erDiagram
    USERS ||--o{ MEMBERSHIPS : in
    CONVERSATIONS ||--o{ MEMBERSHIPS : has
    CONVERSATIONS ||--o{ MESSAGES : contains
    USERS ||--o{ MESSAGES : sends
    MESSAGES ||--o{ READ_RECEIPTS : tracked_by

    CONVERSATIONS { bigint conversation_id PK
                    string type }
    MESSAGES { bigint message_id PK
               bigint conversation_id FK
               int sender_id FK
               text body
               timestamp created_at }
```

## Schema (DDL)

```sql
CREATE TABLE users (
    user_id  INT PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL
);

CREATE TABLE conversations (
    conversation_id BIGINT PRIMARY KEY,
    type            VARCHAR(10) CHECK (type IN ('direct','group')),
    title           VARCHAR(120),
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE memberships (
    conversation_id BIGINT REFERENCES conversations(conversation_id),
    user_id         INT REFERENCES users(user_id),
    joined_at       TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_read_at    TIMESTAMP,
    PRIMARY KEY (conversation_id, user_id)
);

-- High-volume table; partition by time in production
CREATE TABLE messages (
    message_id      BIGINT PRIMARY KEY,
    conversation_id BIGINT NOT NULL REFERENCES conversations(conversation_id),
    sender_id       INT NOT NULL REFERENCES users(user_id),
    body            TEXT,
    created_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE read_receipts (
    message_id BIGINT REFERENCES messages(message_id),
    user_id    INT REFERENCES users(user_id),
    read_at    TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (message_id, user_id)
);

-- Critical index: fetch a conversation's recent messages fast
CREATE INDEX idx_messages_conv_time ON messages(conversation_id, created_at DESC);
CREATE INDEX idx_memberships_user ON memberships(user_id);
```

## Sample Queries

```sql
-- 1. Latest 50 messages in a conversation (keyset pagination ready)
SELECT message_id, sender_id, body, created_at
FROM messages
WHERE conversation_id = 100
ORDER BY created_at DESC
LIMIT 50;

-- 2. A user's conversations with the last message preview
SELECT c.conversation_id, c.title,
       (SELECT body FROM messages m
        WHERE m.conversation_id = c.conversation_id
        ORDER BY created_at DESC LIMIT 1) AS last_message
FROM conversations c
JOIN memberships mem ON mem.conversation_id = c.conversation_id
WHERE mem.user_id = 1;

-- 3. Unread count per conversation
SELECT mem.conversation_id,
       COUNT(*) FILTER (WHERE m.created_at > mem.last_read_at) AS unread
FROM memberships mem
JOIN messages m ON m.conversation_id = mem.conversation_id
WHERE mem.user_id = 1
GROUP BY mem.conversation_id;

-- 4. Older messages (keyset pagination)
SELECT * FROM messages
WHERE conversation_id = 100 AND created_at < :oldest_seen
ORDER BY created_at DESC LIMIT 50;
```

## Optimization Tips

- The `(conversation_id, created_at DESC)` index is the backbone — it serves the hottest query.
- **Partition `messages` by month** (range) for retention and to keep indexes small.
- Use **keyset pagination** (not OFFSET) for infinite scroll.
- Track `last_read_at` per membership rather than per-message receipts when scale demands (read_receipts can explode in size).
- Consider archiving/cold-storing old partitions; cache recent messages.

## Extend It

- Add attachments, reactions, typing indicators, message edits/deletes (soft delete), and full-text search on `body`.
- For very high scale, shard by `conversation_id`.
