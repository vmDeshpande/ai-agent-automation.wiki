# 📘 Contributing

## Overview

Thank you for your interest in contributing to **AI Agent Automation**.

This project is built around:

- Deterministic execution
- Clear architecture
- Extensible design

Contributions are welcome, but must align with these principles.

---

## 🧠 Before You Contribute

Please make sure you:

- Read [[Core Concepts]]
- Understand [[Architecture]]
- Understand how `executeStep()` works

This avoids breaking the system design.

---

## 🛠 Types of Contributions

### 1. Bug Fixes

- Fix incorrect behavior
- Improve stability
- Maintain deterministic execution

---

### 2. New Features

Examples:

- New step types
- New tools
- New providers
- UI improvements

---

### 3. Documentation

- Improve clarity
- Add examples
- Fix inconsistencies

---

## 🔧 Development Workflow

### 1. Fork Repository

```bash
git fork https://github.com/vmdeshpande/ai-agent-automation
```

---

### 2. Create Branch

```bash
git checkout -b feature/my-feature
```

---

### 3. Make Changes

- Keep changes scoped
- Follow existing patterns

---

### 4. Test Changes

- Run workflows locally
- Verify step execution
- Check logs

---

### 5. Commit

```bash
git commit -m "feat: add http retry support"
```

---

### 6. Create Pull Request

- Describe what changed
- Explain why
- Add screenshots if UI

---

## 📏 Contribution Guidelines

### Determinism First

- No hidden defaults
- No silent fallbacks

---

### Explicit Configuration

- Everything must be defined
- Avoid magic behavior

---

### Isolation

- Each step must be independent
- Avoid side effects

---

### Structured Output

All steps must return:

```json
{
  "stepId": "...",
  "type": "...",
  "input": {},
  "output": {},
  "success": true,
  "timestamp": "..."
}
```

---

## 🧪 Testing Guidelines

- Test with simple workflows first
- Validate interpolation
- Check failure scenarios
- Ensure logs are correct

---

## 🚫 What to Avoid

- Hidden logic
- Hardcoded providers
- Breaking existing APIs
- Over-engineering

---

## 🤝 Communication

- Open issues before large changes
- Discuss architecture changes
- Keep discussions technical

---

## 🏁 Summary

Good contributions:

- Improve clarity
- Maintain determinism
- Extend capabilities cleanly