# 📘 2. Architecture

## High-Level Architecture

```
Frontend (Next.js)
        ↓
Backend API (Express)
        ↓
Workflow Engine
   ├── Runner
   ├── Executor
   ├── Scheduler
        ↓
MongoDB
```

---

## Components

### Runner

- Polls tasks
- Executes workflows
- Stores results

---

### Executor

```js
executeStep(step, context, agent)
```

---

### Step Output

```json
{
  "stepId": "string",
  "type": "string",
  "input": {},
  "output": {},
  "success": true,
  "timestamp": "ISO"
}
```

---

### LLM Adapter

```js
runLLM(prompt, options)
```

Uses:

```
agent.config.provider
agent.config.model
```

---

### Tool System

- HTTP
- File
- Email
- Browser
- Delay

---

### Context Engine

- Maintains results
- Enables interpolation