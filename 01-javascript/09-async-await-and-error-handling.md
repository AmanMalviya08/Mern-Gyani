# 9. How does `async`/`await` work, and how do you handle errors with it?

## Overview

`async`/`await` is syntactic sugar built on top of **Promises** (and generators under the hood) that lets you write asynchronous code in a clean, synchronous-looking style.

- An **`async` function** always returns a **Promise**. If it returns a non-promise value, JS wraps it in `Promise.resolve(value)`. If it throws an error, it returns a rejected Promise.
- **`await`** pauses execution *inside that `async` function* until the awaited Promise settles, without blocking the main thread. When the Promise fulfills, the rest of the function resumes as a microtask.

---

## Error Handling Patterns

1. **`try / catch / finally`**: Standard way to handle errors in `async`/`await`.
2. **`.catch()` on the returned Promise**: Useful at the top-level caller or for one-liners.
3. **Wrapper / Tuple pattern (`[err, data]`)**: Avoids nested `try/catch` blocks.
4. **Express / Middleware wrapper**: Forward rejected promises to `next(err)` (built-in in Express 5).

---

## Common Pitfall: Sequential vs. Parallel `await`
Using `await` in a loop or back-to-back for independent requests runs them **sequentially** instead of **in parallel**. Use `Promise.all()` for independent tasks.

---

## Code Examples

```javascript
function fetchUser(id) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (id <= 0) reject(new Error("Invalid user ID"));
      else resolve({ id, name: "Maya" });
    }, 100);
  });
}

// 1. try / catch / finally
async function loadUser(id) {
  try {
    const user = await fetchUser(id);
    console.log("Loaded:", user);
    return user;
  } catch (error) {
    console.error("Failed to load user:", error.message);
    throw error; // Re-throw if caller should also know
  } finally {
    console.log("Cleanup / hide loading spinner");
  }
}

// 2. Parallel execution (GOOD) vs Sequential (SLOW)
async function loadDashboard() {
  // Runs both concurrently (~100ms total instead of 200ms)
  const [user1, user2] = await Promise.all([fetchUser(1), fetchUser(2)]);
  return { user1, user2 };
}

// 3. Go-style [error, data] helper to avoid nested try/catch
async function to(promise) {
  try {
    const data = await promise;
    return [null, data];
  } catch (err) {
    return [err, null];
  }
}

async function main() {
  const [err, user] = await to(fetchUser(-1));
  if (err) {
    console.log("Handled cleanly:", err.message);
    return;
  }
  console.log(user);
}

main();
```
