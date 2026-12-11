# 17. What are the Phases of the Node.js Event Loop?

## Overview

The Node.js Event Loop (implemented by **libuv**) runs in a continuous cycle of **6 main phases**. Between *every* phase, Node.js drains `process.nextTick` callbacks and Promise microtasks.

---

## The 6 Phases (in Order)

1. **Timers**: Executes callbacks scheduled by `setTimeout()` and `setInterval()` whose threshold has elapsed.
2. **Pending Callbacks**: Executes I/O callbacks deferred to the next loop iteration (e.g., certain TCP errors like `ECONNREFUSED`).
3. **Idle, Prepare**: Used internally by libuv only.
4. **Poll**:
   - Retrieves new I/O events and executes I/O-related callbacks (file reads, network data).
   - If the poll queue is empty, Node either waits here for new I/O or moves to `check` if `setImmediate()` is scheduled.
5. **Check**: Executes `setImmediate()` callbacks immediately after the poll phase completes.
6. **Close Callbacks**: Executes close event callbacks (e.g., `socket.on("close", ...)`).

---

## Between Every Phase: Microtask Queues
After each phase completes (and after each callback in newer Node versions):
1. **`process.nextTick` queue** is drained completely first.
2. **Promise microtask queue** (`Promise.then`, `queueMicrotask`) is drained completely next.

---

## Code Example

```javascript
const fs = require("fs");

console.log("1. Script start");

setTimeout(() => console.log("2. Timers phase (setTimeout)"), 0);

setImmediate(() => console.log("3. Check phase (setImmediate)"));

fs.readFile(__filename, () => {
  console.log("4. Poll phase (fs.readFile I/O)");
  setTimeout(() => console.log("5. Timers inside I/O"), 0);
  setImmediate(() => console.log("6. Check inside I/O (always before setTimeout here)"));
  process.nextTick(() => console.log("7. nextTick inside I/O"));
  Promise.resolve().then(() => console.log("8. Promise inside I/O"));
});

Promise.resolve().then(() => console.log("9. Top-level Promise"));
process.nextTick(() => console.log("10. Top-level nextTick"));

console.log("11. Script end");
```

### Typical Output
```text
1. Script start
11. Script end
10. Top-level nextTick
9. Top-level Promise
2. Timers phase (setTimeout)   (or 3 before 2 at top level)
3. Check phase (setImmediate)
4. Poll phase (fs.readFile I/O)
7. nextTick inside I/O
8. Promise inside I/O
6. Check inside I/O (always before setTimeout here)
5. Timers inside I/O
```
