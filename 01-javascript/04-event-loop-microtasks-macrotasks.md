# 4. How does the Event Loop work? What is the difference between Microtasks and Macrotasks?

## Overview

JavaScript is **single-threaded**—it has one **Call Stack** and executes one piece of synchronous code at a time. To handle asynchronous operations (timers, network requests, DOM events) without blocking the thread, the runtime (browser or Node.js) uses the **Event Loop**, **Web APIs / libuv**, and task queues.

---

## Core Components

1. **Call Stack**: Tracks currently executing synchronous functions (LIFO).
2. **Web APIs / Runtime APIs**: Handle async work outside the JS thread (`setTimeout`, `fetch`, DOM events).
3. **Microtask Queue (Job Queue)**: High-priority queue for `Promise.then/catch/finally`, `queueMicrotask()`, and `MutationObserver`.
4. **Macrotask Queue (Task / Callback Queue)**: Lower-priority queue for `setTimeout`, `setInterval`, `setImmediate` (Node), I/O callbacks, and UI rendering events.

---

## Execution Order (Every Tick)

1. Execute all synchronous code on the **Call Stack** until it is empty.
2. **Drain the entire Microtask Queue**: Run every microtask—and if a microtask schedules another microtask, run that too—until the microtask queue is completely empty.
3. (Browser) Perform UI rendering/painting if needed.
4. Pick **one** task from the **Macrotask Queue**, push it onto the Call Stack, and execute it.
5. Repeat from step 2.

---

## Microtasks vs. Macrotasks

| Aspect | Microtasks | Macrotasks |
| :--- | :--- | :--- |
| **Examples** | `Promise.then/catch/finally`, `queueMicrotask`, `MutationObserver`, `process.nextTick` (Node, even higher priority) | `setTimeout`, `setInterval`, `setImmediate`, I/O, UI events |
| **Priority** | Higher — runs immediately after current call stack clears | Lower — runs one per event loop turn after microtasks drain |
| **Queue Draining** | **All** queued microtasks run before the next macrotask | **One** macrotask runs per turn |
| **Starvation Risk** | Recursive microtasks can starve macrotasks and freeze UI | Safer; yields between tasks |

---

## Code Example (Execution Order Puzzle)

```javascript
console.log("1: Script start");

setTimeout(() => {
  console.log("2: setTimeout (macrotask)");
}, 0);

Promise.resolve()
  .then(() => {
    console.log("3: Promise 1 (microtask)");
  })
  .then(() => {
    console.log("4: Promise 2 (microtask)");
  });

queueMicrotask(() => {
  console.log("5: queueMicrotask (microtask)");
});

console.log("6: Script end");
```

### Output
```text
1: Script start
6: Script end
3: Promise 1 (microtask)
5: queueMicrotask (microtask)
4: Promise 2 (microtask)
2: setTimeout (macrotask)
```

### Why?
1. Synchronous logs `"1"` and `"6"` run first.
2. Call stack is empty, so the microtask queue drains: `"3"` runs (and queues `"4"`), `"5"` runs, then `"4"` runs.
3. Only after all microtasks finish does the macrotask `"2"` run.
