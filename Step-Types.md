# 📘 3. Step Types

## LLM

```json
{
  "type": "llm",
  "prompt": "Summarize {{last.output}}"
}
```

---

## HTTP

```json
{
  "type": "http",
  "method": "POST",
  "url": "https://api.example.com",
  "body": {
    "data": "{{last.output}}"
  }
}
```

---

## Delay

```json
{
  "type": "delay",
  "duration": 2000
}
```

---

## File

```json
{
  "type": "file",
  "action": "write",
  "path": "runtime/output.json",
  "content": "{{results}}"
}
```

---

## Email

```json
{
  "type": "email",
  "to": "user@example.com",
  "subject": "Done",
  "body": "{{last.output}}"
}
```

---

## Browser

```json
{
  "type": "browser",
  "url": "https://example.com",
  "code": "return { title: document.title }"
}
```