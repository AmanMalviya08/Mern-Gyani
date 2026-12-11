# 2. What is Hoisting, and what is the Temporal Dead Zone (TDZ)?

## Overview

- **Hoisting** is JavaScript's behavior of allocating memory for variable and function declarations during the **creation phase** of an execution context before code runs line by line.
- **Temporal Dead Zone (TDZ)** is the period between entering a block scope and the actual line where a `let`, `const`, or `class` declaration is evaluated. Accessing the variable inside the TDZ throws a `ReferenceError`.

---

## How Different Declarations Hoist

1. **Function Declarations (`function foo() {}`)**:
   - Fully hoisted (both the identifier and the function body). You can call them before they appear in the file.
2. **`var` Declarations**:
   - Identifier is hoisted and initialized to `undefined`.
3. **`let` and `const` Declarations**:
   - Identifier is hoisted, **but uninitialized**. It stays in the TDZ until the declaration line executes.
4. **Function Expressions & Arrow Functions (`const foo = () => {}` or `var bar = function() {}`)**:
   - Follow the hoisting rules of the variable keyword (`var`, `let`, or `const`), not function declarations.
5. **`class` Declarations**:
   - Hoisted, but uninitialized (subject to the TDZ).

---

## Why Does the TDZ Exist?
The TDZ catches bugs early—especially with `const`, where having a variable briefly equal `undefined` before becoming a constant would violate the guarantee of immutability of the binding. It also makes default parameter evaluation and `typeof` checks safer.

---

## Code Examples

```javascript
// 1. Function Declaration vs Function Expression
sayHello(); // "Hello!" (works because function declaration is fully hoisted)

function sayHello() {
  console.log("Hello!");
}

// sayBye(); // TypeError: sayBye is not a function (var is undefined)
var sayBye = function () {
  console.log("Bye!");
};

// 2. var hoisting
console.log(count); // undefined (not ReferenceError)
var count = 5;
console.log(count); // 5

// 3. Temporal Dead Zone with let / const
{
  // --- TDZ for `score` starts here ---
  // console.log(score); // ReferenceError: Cannot access 'score' before initialization
  // typeof score;       // ReferenceError! (Even typeof is unsafe in TDZ)
  let score = 100;       // --- TDZ ends here ---
  console.log(score);    // 100
}

// 4. Tricky TDZ example with shadowing
let value = "outer";
function testShadowing() {
  // Inner `let value` is hoisted to this function block, creating a TDZ!
  // console.log(value); // ReferenceError (does NOT fall back to "outer")
  let value = "inner";
  console.log(value); // "inner"
}
testShadowing();

// 5. TDZ in default function parameters
function greet(a = b, b = 2) {
  return [a, b];
}
// greet(); // ReferenceError: Cannot access 'b' before initialization
```
