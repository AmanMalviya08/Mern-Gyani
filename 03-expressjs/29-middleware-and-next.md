# 29. What is Middleware, and what does `next()` do?

## Overview

In Express.js, **middleware** is a function that has access to the request object (`req`), response object (`res`), and the `next` function in the application's request-response cycle.

Middleware functions can:
- Execute any code (logging, authentication, parsing bodies).
- Modify `req` and `res` objects (e.g., attaching `req.user`).
- End the request-response cycle (e.g., `res.json(...)`, `res.status(401).send(...)`).
- Call **`next()`** to pass control to the **next middleware** in the stack.

---

## What Does `next()` Do?

- `next()` (no arguments): Moves control to the next matching middleware or route handler. If you neither send a response nor call `next()`, the request **hangs indefinitely**.
- `next(err)` (with an Error): Skips all remaining normal middlewares/routes and jumps straight to the **error-handling middleware** `(err, req, res, next)`.
- `next('route')`: Skips remaining middleware functions in the current `router.METHOD(...)` stack and jumps to the next route.

---

## Code Example

```javascript
const express = require("express");
const app = express();

// 1. Application-level logger middleware
app.use((req, res, next) => {
  const start = Date.now();
  res.on("finish", () => {
    console.log(`${req.method} ${req.originalUrl} -> ${res.statusCode} (${Date.now() - start}ms)`);
  });
  next(); // Pass control to the next middleware
});

// 2. Route-specific auth middleware
function requireApiKey(req, res, next) {
  if (req.headers["x-api-key"] !== "secret123") {
    // Ends cycle here; next() is NOT called
    return res.status(401).json({ error: "Unauthorized" });
  }
  req.client = { id: "app-1" }; // Mutate req for downstream handlers
  next();
}

app.get("/private", requireApiKey, (req, res) => {
  res.json({ message: "Welcome", client: req.client });
});
```
