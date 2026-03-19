# 📘 5. Document RAG System

## Overview

Supports document upload and querying.

---

## File Types

- PDF
- TXT
- MD
- JSON
- CSV

---

## Pipeline

1. Upload
2. Extract text
3. Chunk (~500 tokens)
4. Embed
5. Store

---

## Query Flow

1. Embed question
2. Retrieve top K chunks
3. Inject into LLM

---

## Prompt

```
Use context:
<chunks>

Question:
<query>
```

---

## Config

```json
{
  "provider": "groq",
  "model": "llama-3.1-8b",
  "topK": 5,
  "temperature": 0.2
}
```

---

## Limitations

- Pure vector search
- Weak for structured queries

---

## Future

- Hybrid search
- Multi-doc queries
- Workflow integration