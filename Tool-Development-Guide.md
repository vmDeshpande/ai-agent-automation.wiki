# 📘 Tool Development Guide

## Overview

Tools extend system capabilities beyond LLM.

---

## Tool Structure

```js
async function runTool(input, context) {
  return output
}
```

---

## Adding Tool

1. Create tool file
2. Register in executor

```js
case "toolName":
  return await runTool(step, context)
```

---

## Example Tool

```js
async function runMath(step) {
  return {
    success: true,
    output: step.a + step.b
  }
}
```

---

## Guidelines

- Keep tools stateless
- Use context for data
- Return structured output

---

## Advanced

- External APIs
- DB interactions
- File processing

---

## Future Direction

- Plugin system
- Tool marketplace