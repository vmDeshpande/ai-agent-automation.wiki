# 📘 Browser Step

## Overview

Runs browser automation via Puppeteer.

---

## Example

```json
{
  "type": "browser",
  "url": "https://example.com",
  "code": "return { title: document.title }"
}
```

---

## Execution

```js
new Function(code)()
```

---

## Use Cases

- Scraping
- Data extraction
- UI automation