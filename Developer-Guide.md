# 📘 Developer Guide

## Overview

This guide explains how to understand, run, and extend the AI Agent Automation platform.

The system is designed to be:

- Modular
- Deterministic
- Extensible

---

## Local Setup

### 1. Clone Repository

```bash
git clone https://github.com/vmdeshpande/ai-agent-automation
cd project
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment

Create `.env` file:

```
PORT=
MONGO_URI=
JWT_SECRET=

OLLAMA_HOST=
GROQ_API_KEY=
OPENAI_API_KEY=
GEMINI_API_KEY=
HF_API_KEY=
```

### 4. Start project

#### Start Backend
```bash
cd backend
npm run dev
```
#### Start Worker
```bash
cd backend
npm run worker
```
#### Start Frontend
```bash
cd frontend
npm run dev
```

---

## Key Folders

```
backend/
  models/
  services/
  workers/
  tools/
  agents/

frontend/
```

---

## Execution Entry Point

Main execution happens in:

```
runner → executor → step
```

---

## Debugging Tips

- Check worker logs
- Inspect stepResults in DB
- Use small workflows first

---

## Contribution Principles

- Do not add hidden logic
- Keep execution deterministic
- Prefer explicit configuration