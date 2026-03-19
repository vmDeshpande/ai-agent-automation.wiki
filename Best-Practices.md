# 📘 Best Practices

## Overview

These best practices ensure your workflows and extensions are:

- Reliable
- Maintainable
- Efficient

---

## ⚙️ Workflow Design

### Keep Workflows Simple

Prefer:

```
LLM → HTTP → Email
```

Over overly complex chains.

---

### Use Step Chaining Properly

```
{{last.output}}
```

Avoid deep nested references unless necessary.

---

### Avoid Redundant Steps

- Combine logic where possible
- Reduce unnecessary LLM calls

---

## 🧠 LLM Usage

### Choose Right Model

- Fast models for simple tasks
- Larger models for reasoning

---

### Keep Prompts Clear

- Avoid ambiguity
- Use structured prompts

---

### Control Temperature

- Low → deterministic
- High → creative

---

## 🧩 Memory Usage

### Enable Only When Needed

- Memory adds overhead
- Use for long-term context only

---

### Tune TopK

- Lower = faster
- Higher = more context

---

## 📄 Document RAG

### Optimize topK

Balance:

- Accuracy
- Token usage

---

### Avoid Large Contexts

Too many chunks can degrade performance.

---

## 🌐 API & Tools

### Prefer APIs Over Browser

- Faster
- More reliable

---

### Handle Failures

- Validate responses
- Check status codes

---

## 📂 File Operations

### Keep Files Small

- Avoid large writes
- Use structured JSON

---

## ⏱ Performance

### Minimize LLM Calls

- Combine prompts
- Avoid repetition

---

### Use Delay Wisely

- Only for rate limiting

---

## 🔍 Debugging

- Check step logs
- Inspect inputs/outputs
- Verify interpolation

---

## 🏗 System Design

### Keep It Deterministic

- No hidden behavior
- Explicit execution

---

### Modular Thinking

- Each step does one thing
- Compose complex workflows

---

## 🚀 Scaling Mindset

- Design for multiple runs
- Avoid blocking operations
- Keep workflow