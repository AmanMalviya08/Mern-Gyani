# 18. How do `process.nextTick`, `setImmediate`, and `setTimeout` differ?

## Overview

| API | When It Runs | Queue / Phase | Use Case |
| :--- | :--- | :--- | :--- |
| `process.nextTick(fn)` | **Immediately** after the current operation completes, *before* the event loop continues | `nextTick` queue (runs before Promise microtasks!) | Deferring work until after current stack unwinds (e.g., emitting events after constructor finishes) |
| `setImmediate(fn)` | In the **Check** phase of the current/next event loop iteration (right after Poll) | Check phase | Yielding to I/O, breaking up heavy work across ticks |
| `setTimeout(fn, 0)` | In the **Timers** phase after at least ~1ms (Node clamps `0` to `1ms`) | Timers phase | Scheduling delayed execution |

---

## Key Behavioral Rules
1. **`process.nextTick` has the highest priority**—it even runs before `Promise.then()`. Calling `process.nextTick` recursively can **starve the event loop** (I/O never runs).
2. **Top-level `setTimeout(fn, 0)` vs `setImmediate(fn)`**: Execution order is **non-deterministic** because it depends on process startup timing (whether 1ms elapsed before entering Timers).
3. **Inside an I/O callback (`fs.readFile`, HTTP handler)**: `setImmediate` **always** runs before `setTimeout(fn, 0)` because Poll is immediately followed by Check, whereas Timers is on the next loop iteration.

---

## Code Example

```javascript
const fs = require("fs");

// Inside an I/O callback, order is 100% deterministic:
fs.readFile(__filename, () => {
  setTimeout(() => console.log("3. setTimeout(0)"), 0);
  setImmediate(() => console.log("2. setImmediate (Check phase)"));
  process.nextTick(() => console.log("1. process.nextTick (before next phase)"));
});

// Safe pattern: emitting an event after constructor finishes
const EventEmitter = require("events");
class MyService extends EventEmitter {
  constructor() {
    super();
    // Without nextTick, listeners attached after `new MyService()` would miss "ready"
    process.nextTick(() => this.emit("ready"));
  }
}

const svc = new MyService();
svc.on("ready", () => console.log("Service is ready!"));
```
