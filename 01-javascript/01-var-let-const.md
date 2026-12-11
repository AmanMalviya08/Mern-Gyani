# 1. What is the difference between `var`, `let`, and `const`?

## Overview

In JavaScript, `var`, `let`, and `const` are used to declare variables, but they differ in **scope**, **hoisting behavior**, **reassignment**, **redeclaration**, and **global object binding**.

| Feature | `var` | `let` | `const` |
| :--- | :--- | :--- | :--- |
| **Scope** | Function-scoped (or global) | Block-scoped (`{ ... }`) | Block-scoped (`{ ... }`) |
| **Hoisting** | Hoisted and initialized to `undefined` | Hoisted, uninitialized (TDZ) | Hoisted, uninitialized (TDZ) |
| **Redeclaration** | Allowed in the same scope | Not allowed (`SyntaxError`) | Not allowed (`SyntaxError`) |
| **Reassignment** | Allowed | Allowed | Not allowed (`TypeError`) |
| **Initialization** | Optional | Optional | Required at declaration |
| **Global Object (`window`/`globalThis`)** | Attaches property in global script scope | Does not attach to `window` | Does not attach to `window` |

---

## Detailed Explanation

### 1. Scope
- **`var`** is **function-scoped**. If declared inside an `if`, `for`, or `{}` block, it leaks outside that block to the enclosing function (or global scope).
- **`let` and `const`** are **block-scoped**. They only exist within the nearest enclosing `{ ... }` block (loops, conditionals, functions, or standalone blocks).

### 2. Hoisting & Temporal Dead Zone (TDZ)
- **`var`** declarations are hoisted to the top of their function/global scope and initialized with `undefined`, so accessing them before the declaration line returns `undefined`.
- **`let` and `const`** are hoisted to the top of their block, **but remain uninitialized** until execution reaches their declaration. Accessing them earlier throws a `ReferenceError` (the Temporal Dead Zone).

### 3. Reassignment vs. Mutability (`const`)
- `const` prevents **reassignment of the variable binding**, not mutation of the value itself.
- If a `const` holds an object or array, its properties or elements can still be modified unless frozen with `Object.freeze()` (shallow) or deep-frozen.

---

## Code Examples

```javascript
// 1. Scope difference
function scopeExample() {
  if (true) {
    var a = 1;
    let b = 2;
    const c = 3;
  }
  console.log(a); // 1 (leaks out of if-block)
  // console.log(b); // ReferenceError: b is not defined
  // console.log(c); // ReferenceError: c is not defined
}
scopeExample();

// 2. Classic loop closure trap with var vs let
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log("var i:", i), 10);
}
// Output: 3, 3, 3 (all callbacks share the same function-scoped `i`)

for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log("let j:", j), 10);
}
// Output: 0, 1, 2 (each iteration gets a fresh block-scoped `j`)

// 3. const prevents reassignment, not object mutation
const user = { name: "Alice" };
user.name = "Bob"; // Allowed: mutating object property
console.log(user); // { name: "Bob" }

// user = { name: "Charlie" }; // TypeError: Assignment to constant variable.

// 4. Redeclaration
var x = 10;
var x = 20; // Allowed

let y = 10;
// let y = 20; // SyntaxError: Identifier 'y' has already been declared
```

---

## Best Practices
- Default to **`const`** for all variables whose binding shouldn't change.
- Use **`let`** only when you need to reassign a variable (e.g., loop counters, accumulators).
- Avoid **`var`** in modern JavaScript.
