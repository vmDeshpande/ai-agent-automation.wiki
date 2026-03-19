# 📘 Adding New Step Types

## Overview

New step types extend the workflow engine.

---

## Step 1: Define Type

Example:

```json
{
  "type": "custom"
}
```

---

## Step 2: Update Executor

In `executor.js`:

```js
switch(step.type) {
  case "custom":
    return await runCustom(step, context)
}
```

---

## Step 3: Implement Logic

```js
async function runCustom(step, context) {
  return {
    success: true,
    output: {}
  }
}
```

---

## Step 4: Add UI Support

- Add step in builder
- Create form inputs
- Save config in metadata

---

## Best Practices

- Return structured output
- Handle errors safely
- Keep logic isolated