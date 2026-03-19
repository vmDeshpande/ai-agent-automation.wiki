# 📘 Performance Considerations

## Overview

Performance depends on multiple factors:

- LLM latency
- API response time
- browser automation
- database operations

---

## Key Bottlenecks

### 1. LLM Calls

- Slowest component
- Depends on provider + model

---

### 2. Browser Automation

- Puppeteer is resource heavy
- Avoid unnecessary usage

---

### 3. Document Retrieval

- Large topK increases latency

---

### 4. File Operations

- Large writes can slow execution

---

## Optimization Strategies

### Reduce Steps

Simpler workflows execute faster.

---

### Optimize topK

Balance accuracy vs performance.

---

### Use Faster Models

Example:

- Groq → low latency
- Ollama → local but slower

---

### Avoid Heavy Browser Steps

Use HTTP APIs where possible.

---

## Best Practices

- Cache repeated results
- Use delay only when needed
- Keep payload sizes small