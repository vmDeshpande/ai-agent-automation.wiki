# 📘 1. Core Concepts

## Overview

AI Agent Automation is a **deterministic workflow orchestration engine** designed to execute structured AI pipelines with full transparency and control.

Unlike chatbot systems, this platform focuses on:

- Explicit execution
- Step-by-step workflows
- Observable outputs
- No hidden behavior

---

## Key Concepts

### 1. Agent

An **Agent** defines *how intelligence is executed*.

It contains:

- LLM provider (OpenAI, Gemini, Groq, Ollama, etc.)
- Model (e.g., `llama3`, `gpt-4`, `gemini-2.5`)
- Configuration:
  - temperature
  - tools
  - metadata

**Important:**
Agents do NOT execute workflows - they define execution behavior.

---

### 2. Workflow

A **Workflow** is a sequence of steps executed in order.

Example:

```
LLM → HTTP → Browser → File → Email
```

Each workflow:

- Has one assigned agent
- Contains multiple steps
- Produces structured execution results

---

### 3. Step

A **Step** is the smallest unit of execution.

Each step has:

```json
{
  "type": "llm | http | delay | file | email | browser",
  "config": {}
}
```

Steps are:

- Deterministic
- Sequential
- Isolated

---

### 4. Execution Context

Every workflow run creates a **runtime context**:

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

### 5. Context Variables

```
{{last.output}}
{{results.0.output}}
{{results[1].output.title}}
```

---

### 6. Deterministic Execution

- No hidden defaults
- No random provider switching
- No implicit behavior