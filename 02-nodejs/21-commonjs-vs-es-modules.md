# 21. How do CommonJS (`require`) and ES Modules (`import`) differ?

## Overview

| Feature | CommonJS (CJS) | ES Modules (ESM) |
| :--- | :--- | :--- |
| **Syntax** | `require()` / `module.exports` | `import` / `export` |
| **Loading** | **Synchronous** (loaded at runtime) | **Asynchronous** (parsed & linked before execution) |
| **Static vs Dynamic** | Dynamic (can call `require()` inside `if` blocks) | Static (`import` must be top-level; `import()` for dynamic) |
| **Tree Shaking** | Hard/limited (dynamic exports) | **Yes** (bundlers eliminate unused exports) |
| **Bindings** | Exports are **copies** of values | Exports are **live read-only bindings** |
| **Top-Level `await`** | Not supported | **Supported** |
| **File / Config** | `.cjs` or default `.js` | `.mjs` or `"type": "module"` in `package.json` |
| **Directory Globals** | `__dirname`, `__filename` exist | Use `import.meta.dirname` (Node 20.11+) or `fileURLToPath(import.meta.url)` |

---

## Live Bindings vs. Value Copies (Key Difference)
In CommonJS, exporting a primitive copies its value at export time. In ESM, `import` creates a live reference—if the exporting module updates the variable, the importer sees the new value.

---

## Code Examples

```javascript
// --- CommonJS (math.cjs) ---
let count = 0;
function increment() { count++; }
module.exports = { count, increment };

// --- CommonJS Consumer ---
const { count, increment } = require("./math.cjs");
increment();
console.log(count); // 0 (copied primitive value at require time!)
```

```javascript
// --- ES Module (math.mjs) ---
export let count = 0;
export function increment() { count++; }

// --- ESM Consumer ---
import { count, increment } from "./math.mjs";
increment();
console.log(count); // 1 (live binding reflects updated value!)

// Dynamic import in ESM (or CJS)
async function loadPlugin(enabled) {
  if (enabled) {
    const mod = await import("./plugin.mjs");
    mod.init();
  }
}
```
