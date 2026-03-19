# 📘 Adding LLM Providers

## Overview

LLM providers are added via the adapter layer.

---

## Step 1: Extend Adapter

In `runLLM()`:

```js
if (provider === "newProvider") {
  return await callNewProvider()
}
```

---

## Step 2: Implement API Call

```js
async function callNewProvider(prompt, options) {
  // API call
}
```

---

## Step 3: Add Env Support

```
NEW_PROVIDER_API_KEY=
```

---

## Step 4: Update Agent Config

Allow:

```json
{
  "provider": "newProvider"
}
```

---

## Best Practices

- No default fallback
- Handle errors
- Normalize output