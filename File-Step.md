# 📘 File Step

## Overview

Handles file operations.

---

## Example

```json
{
  "type": "file",
  "action": "write",
  "path": "runtime/output.json",
  "content": "{{results}}"
}
```

---

## Actions

- write
- append
- read

---

## Notes

- Objects are stringified
- Default runtime path used