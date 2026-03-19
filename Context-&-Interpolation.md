# 📘 Context & Interpolation

## Overview

The **Context System** enables data to flow between workflow steps.

It allows dynamic values from previous steps to be reused in later steps using interpolation syntax.

---

## Runtime Context Structure

Each workflow run creates a context object:

```js
{
  taskId,
  workflow,
  timestamp,
  timestampIso,
  results: [],
  last
}
```

---

## Key Variables

### `{{last}}`

Represents output of the previous step.

Example:

```
{{last.output}}
```

---

### `{{results}}`

Contains all previous step results.

Examples:

```
{{results.0.output}}
{{results[1].output.title}}
```

---

## Interpolation Rules

- Works in all step fields
- Supports nested access
- Objects are JSON stringified
- Missing values resolve safely

---

## Example

```json
{
  "type": "http",
  "url": "https://api.com?q={{last.output}}"
}
```

---

## Use Cases

- Chaining API calls
- Passing LLM output
- Building dynamic payloads