# 6. What is the difference between `call`, `apply`, and `bind`?

## Overview

`call`, `apply`, and `bind` are methods on `Function.prototype` used to **explicitly set the `this` context** of a function.

| Method | Invokes Immediately? | How Arguments Are Passed | Return Value |
| :--- | :--- | :--- | :--- |
| `fn.call(thisArg, arg1, arg2)` | **Yes** | Comma-separated list | Result of `fn` |
| `fn.apply(thisArg, [arg1, arg2])` | **Yes** | Single array (or array-like) | Result of `fn` |
| `fn.bind(thisArg, arg1, arg2)` | **No** | Comma-separated (partial application) | A **new function** permanently bound to `thisArg` |

> Mnemonic: **C**all = **C**omma-separated, **A**pply = **A**rray, **B**ind = **B**ound new function.

---

## Code Examples

```javascript
function introduce(greeting, punctuation) {
  return `${greeting}, I am ${this.name} (${this.role})${punctuation}`;
}

const dev = { name: "Aarav", role: "Backend Engineer" };

// 1. call: invokes immediately with individual arguments
console.log(introduce.call(dev, "Hello", "!"));
// "Hello, I am Aarav (Backend Engineer)!"

// 2. apply: invokes immediately with an array of arguments
console.log(introduce.apply(dev, ["Hi", "."]));
// "Hi, I am Aarav (Backend Engineer)."

// 3. bind: returns a new function with `this` (and optionally initial args) locked
const boundIntro = introduce.bind(dev, "Hey");
console.log(boundIntro("!!"));
// "Hey, I am Aarav (Backend Engineer)!!"

// 4. Classic practical use of apply (before spread syntax `...`)
const numbers = [5, 12, 3, 99, 42];
console.log(Math.max.apply(null, numbers)); // 99
console.log(Math.max(...numbers));          // 99 (modern equivalent)

// 5. Practical use of bind: preserving `this` in callbacks
class Button {
  constructor(label) {
    this.label = label;
    this.handleClick = this.handleClick.bind(this);
  }
  handleClick() {
    console.log(`Clicked: ${this.label}`);
  }
}

const btn = new Button("Submit");
const trigger = btn.handleClick;
trigger(); // "Clicked: Submit" (would throw without .bind)
```

---

## Polyfill for `Function.prototype.myBind` (Common Interview Follow-Up)

```javascript
Function.prototype.myBind = function (context, ...presetArgs) {
  const fn = this;
  return function (...laterArgs) {
    return fn.apply(context, [...presetArgs, ...laterArgs]);
  };
};

const customBound = introduce.myBind(dev, "Namaste");
console.log(customBound("!")); // "Namaste, I am Aarav (Backend Engineer)!"
```
