# 📘 4. Agent Memory

## Overview

Agent Memory provides persistent semantic recall.

---

## Structure

```json
{
  "agentId": "...",
  "content": {
    "user": "...",
    "assistant": "..."
  },
  "embedding": [],
  "metadata": {},
  "createdAt": "..."
}
```

---

## Retrieval Flow

1. Embed query
2. Compare with stored
3. Cosine similarity
4. Filter threshold
5. Return top K

---

## Config

```json
{
  "useMemory": true,
  "memoryTopK": 5
}
```

---

## Retention

- Max 500 entries
- Old entries deleted