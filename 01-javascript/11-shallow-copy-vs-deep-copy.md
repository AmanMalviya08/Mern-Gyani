# 11. What is the difference between a Shallow Copy and a Deep Copy?

## Overview

- **Shallow Copy**: Creates a new top-level object/array, but **nested objects/arrays are still shared by reference** with the original. Mutating a nested property in the copy mutates the original too.
- **Deep Copy**: Recursively duplicates the object and **all nested objects/arrays**, creating completely independent copies with no shared references.

---

## Common Ways to Copy

| Method | Type | Pros / Limitations |
| :--- | :--- | :--- |
| `{ ...obj }`, `[...arr]`, `Object.assign({}, obj)`, `arr.slice()` | **Shallow** | Fast, built-in; nested references remain shared |
| `structuredClone(obj)` | **Deep** | Built-in (Node 17+ & modern browsers); handles circular refs, `Date`, `Map`, `Set`; **fails on functions & DOM nodes** |
| `JSON.parse(JSON.stringify(obj))` | **Deep** | Simple; **drops functions, `undefined`, `Symbol`**, converts `Date` to string, fails on circular refs |
| Custom recursive clone / `lodash.cloneDeep` | **Deep** | Full control over edge cases |

---

## Code Examples

```javascript
const original = {
  name: "Team Alpha",
  meta: { lead: "Sara", count: 5 },
};

// 1. Shallow Copy (spread operator)
const shallow = { ...original };
shallow.name = "Team Beta";       // Top-level change does NOT affect original
shallow.meta.lead = "John";       // Nested change DOES affect original!

console.log(original.name);       // "Team Alpha"
console.log(original.meta.lead);  // "John" (mutated!)

// 2. Deep Copy using structuredClone (Recommended in modern JS)
const original2 = {
  createdAt: new Date("2026-01-01"),
  tags: new Set(["js", "node"]),
  nested: { score: 10 },
};
original2.self = original2; // Circular reference!

const deep = structuredClone(original2);
deep.nested.score = 99;

console.log(original2.nested.score); // 10 (unaffected)
console.log(deep.createdAt instanceof Date); // true
console.log(deep.tags instanceof Set);       // true

// 3. Custom Deep Clone (handles circular references via WeakMap)
function deepClone(value, seen = new WeakMap()) {
  if (value === null || typeof value !== "object") {
    return value;
  }
  if (value instanceof Date) return new Date(value);
  if (value instanceof RegExp) return new RegExp(value);
  if (seen.has(value)) return seen.get(value);

  const clone = Array.isArray(value) ? [] : {};
  seen.set(value, clone);

  for (const key of Reflect.ownKeys(value)) {
    clone[key] = deepClone(value[key], seen);
  }
  return clone;
}
```
