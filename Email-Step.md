# 📘 Email Step

## Overview

Sends emails using SMTP.

---

## Example

```json
{
  "type": "email",
  "to": "user@example.com",
  "subject": "Done",
  "body": "{{last.output}}"
}
```

---

## Features

- Dynamic content
- Interpolation supported
- SMTP based