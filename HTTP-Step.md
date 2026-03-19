# 📘 HTTP Step

## Overview

Performs HTTP API calls.

---

## Example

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

## Supported Features

- GET / POST
- Headers
- JSON body
- Interpolation

---

## Output

Returns:

```json
{
  "status": 200,
  "data": {}
}
```