# 📘 Execution Flow

## Overview

Execution follows a strict **sequential deterministic flow**.

---

## Flow Steps

```
1. Task Created
2. Runner Picks Task
3. Load Workflow
4. Load Agent
5. Build Context
6. Execute Steps (Sequential)
7. Store Results
8. Mark Complete
```

---

## Execution Logic

```js
for (step of steps) {
  result = executeStep(step, context, agent)
  context.results.push(result)
  context.last = result

  if (!result.success) break
}
```

---

## Characteristics

- Sequential
- Fail-fast
- Fully logged
- Deterministic