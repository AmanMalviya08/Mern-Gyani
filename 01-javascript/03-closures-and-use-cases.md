# 3. What is a Closure? Give a Real Use Case.

## Overview

A **closure** is a function bundled together with references to its surrounding **lexical environment** (the variables in the scope where the function was created). In JavaScript, closures are created every time a function is created, allowing an inner function to access variables from an outer function **even after the outer function has finished executing**.

---

## How Closures Work
Normally, when a function finishes executing, its local variables are popped off the call stack and garbage-collected. However, if an inner function references those variables and is returned (or passed to a callback, timer, or event listener), the JavaScript engine keeps those referenced variables alive on the heap in a lexical environment record.

---

## Real-World Use Cases
1. **Data Privacy / Encapsulation** (private state without classes or `#` fields)
2. **Memoization / Caching** (remembering previously computed results)
3. **Debounce / Throttle utilities** (storing `timerId` across calls)
4. **Function Factories / Currying** (pre-configuring middleware, loggers, or API clients)
5. **React Hooks** (`useState` / `useEffect` rely heavily on closures)

---

## Code Examples

### 1. Basic Closure (Private Counter)
```javascript
function createCounter(initialValue = 0) {
  let count = initialValue; // Private variable, inaccessible directly from outside

  return {
    increment() {
      count += 1;
      return count;
    },
    decrement() {
      count -= 1;
      return count;
    },
    getValue() {
      return count;
    },
  };
}

const counter = createCounter(10);
console.log(counter.increment()); // 11
console.log(counter.increment()); // 12
console.log(counter.getValue());  // 12
// counter.count is undefined
```

### 2. Real Use Case: Memoization Cache
```javascript
function memoize(fn) {
  const cache = new Map(); // Preserved in closure across calls

  return function (...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) {
      console.log("Returning from cache for:", key);
      return cache.get(key);
    }
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

const expensiveSquare = memoize((n) => {
  // Simulate heavy computation
  return n * n;
});

console.log(expensiveSquare(12)); // Computes -> 144
console.log(expensiveSquare(12)); // Returns from cache -> 144
```

### 3. Real Use Case: Rate-Limited / Once Function
```javascript
function once(fn) {
  let called = false;
  let result;

  return function (...args) {
    if (!called) {
      called = true;
      result = fn.apply(this, args);
    }
    return result;
  };
}

const initializeDB = once(() => {
  console.log("Database connected!");
  return { status: "connected" };
});

initializeDB(); // Logs "Database connected!"
initializeDB(); // Does not log again, returns { status: "connected" }
```
