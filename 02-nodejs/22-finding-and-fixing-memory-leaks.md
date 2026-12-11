# 22. How do you find and fix a Memory Leak in Node.js?

## Overview

A **memory leak** occurs when objects are no longer needed by the application but remain reachable from GC roots (global scope, closures, event listeners, caches), preventing V8's Garbage Collector from freeing them—eventually causing rising RSS/heap usage and an `ERR_OUT_OF_MEMORY` crash.

---

## Common Causes in Node.js
1. **Unbounded in-memory caches** (e.g., `const cache = {}` or `Map` that grows forever without eviction/TTL).
2. **Forgotten Event Listeners** (`emitter.on(...)` attached per request without `removeListener` / `off`).
3. **Uncleared Timers / Intervals** (`setInterval` holding references to large closures).
4. **Global variables** or accidental globals (`leaked = []` without `let`/`const`).
5. **Closures** capturing large objects when only a tiny value is needed.

---

## Step-by-Step: How to Find a Memory Leak

1. **Monitor Metrics**: Track `process.memoryUsage().heapUsed` and `rss` over time. A sawtooth pattern (up then down on GC) is normal; a steadily rising baseline indicates a leak.
2. **Take Heap Snapshots**:
   - Start Node with `node --inspect app.js` and open `chrome://inspect` -> Memory tab.
   - Or trigger snapshots programmatically using `v8.writeHeapSnapshot()`.
3. **Compare 3 Snapshots (Three-Snapshot Technique)**:
   - Snapshot 1 (baseline) -> run suspected workload -> Snapshot 2 -> run workload again -> Snapshot 3.
   - Compare Snapshot 3 vs Snapshot 2 in DevTools ("Objects allocated between Snapshot 1 and 2") and sort by **Retained Size** / **Delta** to find growing constructors/closures and inspect their **Retainers** tree.
4. **Enable GC Logs / Profiling**: `node --trace-gc` or Clinic.js (`clinic heapprofiler`).

---

## Code Example (Leak & Fix)

```javascript
const EventEmitter = require("events");
const bus = new EventEmitter();

// BAD: Memory Leak — attaches a new listener on every request and never removes it
function badHandler(req, res) {
  const largePayload = Buffer.alloc(1024 * 1024); // 1 MB
  bus.on("update", () => {
    // Closure retains `largePayload` forever!
    console.log(largePayload.length);
  });
  res.end("ok");
}

// GOOD: Clean up listener when request/response finishes
function goodHandler(req, res) {
  const largePayload = Buffer.alloc(1024 * 1024);
  const onUpdate = () => console.log(largePayload.length);

  bus.on("update", onUpdate);
  res.on("close", () => {
    bus.off("update", onUpdate); // Frees closure & buffer
  });
  res.end("ok");
}

// GOOD: Bounded Cache using LRU / Max Size instead of unbounded Map
class BoundedCache {
  constructor(maxSize = 1000) {
    this.maxSize = maxSize;
    this.map = new Map();
  }
  set(key, value) {
    if (this.map.has(key)) this.map.delete(key);
    else if (this.map.size >= this.maxSize) {
      // Evict oldest inserted key
      const oldestKey = this.map.keys().next().value;
      this.map.delete(oldestKey);
    }
    this.map.set(key, value);
  }
  get(key) {
    return this.map.get(key);
  }
}
```
