# 10. What is the difference between `==` and `===`?

## Overview

- **`==` (Loose / Abstract Equality)**: Compares two values for equality **after performing type coercion** if their types differ.
- **`===` (Strict Equality)**: Compares both **value and type** without any type coercion. If the types differ, it immediately returns `false`.

---

## Key Rules & Edge Cases

1. **Same Type**: Both `==` and `===` behave identically.
2. **Objects / Arrays / Functions**: Both compare **references** (memory addresses), not contents (`{} === {}` is `false`).
3. **`NaN`**: `NaN === NaN` and `NaN == NaN` are both `false`. Use `Number.isNaN(x)` or `Object.is(NaN, NaN)` (`true`).
4. **`+0` vs `-0`**: `+0 === -0` is `true`, whereas `Object.is(+0, -0)` is `false`.
5. **`null` and `undefined`**: `null == undefined` is `true`, while `null === undefined` is `false`. Neither `null` nor `undefined` equals `0`, `""`, or `false` with `==`.

---

## Code Examples

```javascript
// Strict Equality (===) - predictable, no coercion
console.log(5 === "5");           // false
console.log(true === 1);          // false
console.log(null === undefined);  // false
console.log(0 === false);         // false

// Loose Equality (==) - performs type coercion
console.log(5 == "5");            // true  ("5" -> 5)
console.log(true == 1);           // true  (true -> 1)
console.log("" == 0);             // true  ("" -> 0)
console.log(null == undefined);   // true  (special spec rule)
console.log(null == 0);           // false (null only == undefined)
console.log([] == ![]);           // true! (![] is false -> 0; [] -> "" -> 0)

// Reference comparison for objects
const a = { id: 1 };
const b = { id: 1 };
const c = a;
console.log(a === b); // false (different objects in memory)
console.log(a === c); // true  (same reference)

// NaN edge case
console.log(NaN === NaN);        // false
console.log(Number.isNaN(NaN));  // true
console.log(Object.is(NaN, NaN));// true
```

---

## Best Practice
Always use **`===`** (and `!==`) by default. The only common intentional use of `==` is `value == null` to check for both `null` and `undefined` at once.
