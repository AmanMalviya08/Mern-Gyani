# 5. How does `this` behave in Normal Functions and Arrow Functions?

## Overview

The value of `this` depends on **how a function is called** for normal functions, whereas for **arrow functions**, `this` is **lexically bound**—it is inherited from the enclosing scope where the arrow function is defined.

---

## Normal Functions (`function`)
`this` is **dynamic** and determined at call time by 4 rules (in order of precedence):

1. **`new` binding**: `new Foo()` -> `this` is the newly created object.
2. **Explicit binding**: `fn.call(obj)`, `fn.apply(obj)`, `fn.bind(obj)` -> `this` is `obj`.
3. **Implicit binding**: `obj.fn()` -> `this` is `obj` (the object before the dot).
4. **Default binding**: `fn()` -> `this` is `undefined` in strict mode, or `globalThis` (`window`) in non-strict mode.

---

## Arrow Functions (`() => {}`)
- Arrow functions **do not have their own `this`** (nor their own `arguments`, `super`, or `new.target`).
- They capture `this` from their surrounding lexical scope at the time they are created.
- `call`, `apply`, and `bind` **cannot** change `this` inside an arrow function.
- They cannot be used as constructors with `new`.

---

## Code Examples

```javascript
"use strict";

const user = {
  name: "Alice",

  // Normal method: `this` is `user` when called as user.greet()
  greet() {
    console.log("Normal method:", this.name);
  },

  // Arrow function as object method: `this` comes from outer (global/module) scope!
  greetArrow: () => {
    console.log("Arrow method:", this?.name); // undefined
  },

  // Common pattern: arrow function inside a method preserves `this`
  delayedGreet() {
    setTimeout(() => {
      console.log("Arrow in setTimeout:", this.name); // "Alice"
    }, 50);

    setTimeout(function () {
      // In non-strict browser, `this` is window; in strict/Node, `this` is Timeout or undefined
      console.log("Normal fn in setTimeout:", this?.name); // undefined
    }, 50);
  },
};

user.greet();        // "Normal method: Alice"
user.greetArrow();   // "Arrow method: undefined"
user.delayedGreet(); // Arrow: "Alice", Normal: undefined

// Losing implicit binding when detaching a method
const detachedGreet = user.greet;
// detachedGreet(); // TypeError in strict mode: Cannot read properties of undefined (reading 'name')

// Arrow function ignores .call()
const getThis = () => this;
console.log(getThis.call({ name: "Bob" }) === globalThis || getThis.call({ name: "Bob" }) === module?.exports);
```

---

## When to Use Which
- Use **normal functions / methods** for object methods, prototype methods, constructors, and event handlers that need dynamic `this` (like `element.addEventListener("click", function() { this.classList.toggle("active"); })`).
- Use **arrow functions** for callbacks (`map`, `filter`, `setTimeout`, promises) where you want to preserve the surrounding `this`.
