# 16. JavaScript Polyfills and Design Patterns

## Part 1: Essential JavaScript Polyfills

A **polyfill** is a piece of code that implements a modern JavaScript feature or built-in method on older environments that do not natively support it—or a classic interview exercise to test how well you understand `this`, prototypes, closures, and edge cases.

---

### 1. `Array.prototype.myMap`
- Iterates over the array, skips sparse holes (`i in this`), passes `(element, index, array)` to `callback`, and returns a new array of the same length.

```javascript
Array.prototype.myMap = function (callback, thisArg) {
  if (typeof callback !== "function") {
    throw new TypeError(`${callback} is not a function`);
  }

  const result = new Array(this.length);
  for (let i = 0; i < this.length; i++) {
    if (i in this) {
      result[i] = callback.call(thisArg, this[i], i, this);
    }
  }
  return result;
};

// Example
console.log([1, 2, 3].myMap((x) => x * 2)); // [2, 4, 6]
```

---

### 2. `Array.prototype.myFilter`
- Returns a new array containing only elements for which `callback` returns a truthy value.

```javascript
Array.prototype.myFilter = function (callback, thisArg) {
  if (typeof callback !== "function") {
    throw new TypeError(`${callback} is not a function`);
  }

  const result = [];
  for (let i = 0; i < this.length; i++) {
    if (i in this && callback.call(thisArg, this[i], i, this)) {
      result.push(this[i]);
    }
  }
  return result;
};

// Example
console.log([10, 25, 30, 5].myFilter((x) => x >= 20)); // [25, 30]
```

---

### 3. `Array.prototype.myReduce`
- Key edge cases:
  - If `initialValue` is **not** provided, the first existing element becomes the initial accumulator and iteration starts at the next index.
  - If the array is empty and no `initialValue` is provided, throw a `TypeError`.

```javascript
Array.prototype.myReduce = function (callback, initialValue) {
  if (typeof callback !== "function") {
    throw new TypeError(`${callback} is not a function`);
  }

  const hasInitial = arguments.length >= 2;
  let accumulator = initialValue;
  let startIndex = 0;

  if (!hasInitial) {
    while (startIndex < this.length && !(startIndex in this)) {
      startIndex++;
    }
    if (startIndex >= this.length) {
      throw new TypeError("Reduce of empty array with no initial value");
    }
    accumulator = this[startIndex++];
  }

  for (let i = startIndex; i < this.length; i++) {
    if (i in this) {
      accumulator = callback(accumulator, this[i], i, this);
    }
  }
  return accumulator;
};

// Example
console.log([1, 2, 3, 4].myReduce((acc, curr) => acc + curr, 0)); // 10
```

---

### 4. `Array.prototype.myFlat` (with `depth`)
```javascript
Array.prototype.myFlat = function (depth = 1) {
  const result = [];

  for (let i = 0; i < this.length; i++) {
    if (!(i in this)) continue;
    const item = this[i];
    if (Array.isArray(item) && depth > 0) {
      result.push(...item.myFlat(depth - 1));
    } else {
      result.push(item);
    }
  }
  return result;
};

// Example
console.log([1, [2, [3, [4]]]].myFlat(2)); // [1, 2, 3, [4]]
```

---

### 5. `Function.prototype.myCall`, `myApply`, and `myBind`

```javascript
Function.prototype.myCall = function (context, ...args) {
  const ctx = context == null ? globalThis : Object(context);
  const fnKey = Symbol("fn");
  ctx[fnKey] = this;
  const result = ctx[fnKey](...args);
  delete ctx[fnKey];
  return result;
};

Function.prototype.myApply = function (context, args = []) {
  const ctx = context == null ? globalThis : Object(context);
  const fnKey = Symbol("fn");
  ctx[fnKey] = this;
  const result = Array.isArray(args) ? ctx[fnKey](...args) : ctx[fnKey]();
  delete ctx[fnKey];
  return result;
};

Function.prototype.myBind = function (context, ...presetArgs) {
  const fn = this;
  return function boundFn(...laterArgs) {
    // Support calling bound function with `new`
    const isNew = this instanceof boundFn;
    return fn.apply(isNew ? this : context, [...presetArgs, ...laterArgs]);
  };
};
```

---

### 6. `Promise.myAll` & `Promise.myAllSettled`

```javascript
Promise.myAll = function (iterable) {
  return new Promise((resolve, reject) => {
    const items = Array.from(iterable);
    if (items.length === 0) return resolve([]);

    const results = new Array(items.length);
    let completed = 0;

    items.forEach((item, index) => {
      Promise.resolve(item).then(
        (value) => {
          results[index] = value;
          completed++;
          if (completed === items.length) resolve(results);
        },
        (err) => reject(err) // Fail-fast on first rejection
      );
    });
  });
};

Promise.myAllSettled = function (iterable) {
  const items = Array.from(iterable);
  return Promise.all(
    items.map((item) =>
      Promise.resolve(item).then(
        (value) => ({ status: "fulfilled", value }),
        (reason) => ({ status: "rejected", reason })
      )
    )
  );
};
```

---

## Part 2: Common JavaScript Design & Coding Patterns

### 1. Singleton Pattern
Ensures a class/module has **only one shared instance** (e.g., database pool, config store, Socket.IO client).

```javascript
class ConfigStore {
  static #instance = null;

  constructor(initial = {}) {
    if (ConfigStore.#instance) {
      return ConfigStore.#instance;
    }
    this.settings = { ...initial };
    ConfigStore.#instance = this;
  }

  get(key) {
    return this.settings[key];
  }
}

const a = new ConfigStore({ env: "prod" });
const b = new ConfigStore({ env: "dev" });
console.log(a === b);        // true
console.log(b.get("env"));   // "prod"
```

---

### 2. Factory Pattern
Encapsulates object creation logic so callers don't couple directly to concrete classes.

```javascript
function createNotifier(channel) {
  switch (channel) {
    case "email":
      return { send: (msg) => console.log(`[EMAIL]: ${msg}`) };
    case "sms":
      return { send: (msg) => console.log(`[SMS]: ${msg}`) };
    default:
      throw new Error(`Unsupported channel: ${channel}`);
  }
}

const notifier = createNotifier("email");
notifier.send("Welcome!");
```

---

### 3. Observer / Pub-Sub Pattern
Decouples event producers from consumers (`on`, `off`, `emit`, `once`).

```javascript
class EventBus {
  #events = new Map();

  on(event, listener) {
    if (!this.#events.has(event)) this.#events.set(event, new Set());
    this.#events.get(event).add(listener);
    return () => this.off(event, listener); // Unsubscribe helper
  }

  off(event, listener) {
    this.#events.get(event)?.delete(listener);
  }

  emit(event, payload) {
    this.#events.get(event)?.forEach((fn) => fn(payload));
  }
}

const bus = new EventBus();
const unsubscribe = bus.on("order:paid", (order) => console.log("Receipt sent for", order.id));
bus.emit("order:paid", { id: 101 });
unsubscribe();
```

---

### 4. Middleware / Pipeline Pattern
Composes sequential functions where each step decides whether to pass control to `next()` (used by Express, Redux, Koa).

```javascript
function createPipeline() {
  const stack = [];

  return {
    use(fn) {
      stack.push(fn);
    },
    async run(context) {
      let index = -1;
      async function dispatch(i) {
        if (i <= index) throw new Error("next() called multiple times");
        index = i;
        const fn = stack[i];
        if (!fn) return;
        await fn(context, () => dispatch(i + 1));
      }
      await dispatch(0);
    },
  };
}

const app = createPipeline();
app.use(async (ctx, next) => {
  ctx.logs.push("start");
  await next();
  ctx.logs.push("end");
});
app.use(async (ctx) => {
  ctx.logs.push("handler");
});
```

---

### 5. Currying & Partial Application
Transforms `f(a, b, c)` into `f(a)(b)(c)` so you can pre-configure reusable functions.

```javascript
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return (...moreArgs) => curried.apply(this, [...args, ...moreArgs]);
  };
}

const multiply = (a, b, c) => a * b * c;
const curriedMultiply = curry(multiply);

console.log(curriedMultiply(2)(3)(4)); // 24
console.log(curriedMultiply(2, 3)(4)); // 24
```

---

### 6. Async Retry with Exponential Backoff
Resilience pattern for flaky network/API calls.

```javascript
async function retryWithBackoff(fn, retries = 3, baseDelayMs = 200) {
  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (attempt === retries) throw err;
      const delay = baseDelayMs * 2 ** attempt;
      await new Promise((res) => setTimeout(res, delay));
    }
  }
}
```
