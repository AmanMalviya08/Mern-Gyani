# 31. What changed in Express 5 for Async Errors?

## Overview

In **Express 4**, if an `async` route handler or middleware threw an error (or returned a rejected Promise) without an explicit `try/catch` calling `next(err)`, Express did **not** catch it—causing the request to hang and triggering an `UnhandledPromiseRejection` in Node.js. Developers had to wrap every async route with a helper like `express-async-handler` or `asyncHandler(fn)`.

In **Express 5** (released as stable `express@5`), **rejected Promises returned by `async` route handlers and middleware are automatically caught and forwarded to `next(err)`**, routing straight to your centralized error-handling middleware!

---

## Other Notable Express 5 Changes
- Requires **Node.js 18+**.
- Removed deprecated methods (`req.param()`, `res.json(status, obj)` -> use `res.status(status).json(obj)`).
- Stricter path matching syntax (using updated `path-to-regexp`).
- `req.query` is now a read-only getter (immutable by default) and uses the `'simple'` parser by default.

---

## Code Example (Express 4 vs. Express 5)

```javascript
// --- Express 4: Needed manual try/catch or wrapper ---
const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);

app.get("/v4/orders", asyncHandler(async (req, res) => {
  const orders = await db.orders.findAll(); // If this rejects, asyncHandler calls next(err)
  res.json(orders);
}));

// --- Express 5: Clean async/await with automatic error forwarding ---
app.get("/v5/orders", async (req, res) => {
  // If db.orders.findAll() throws/rejects, Express 5 automatically calls next(err)!
  const orders = await db.orders.findAll();
  res.json(orders);
});

// Centralized error handler still catches it
app.use((err, req, res, next) => {
  res.status(err.statusCode || 500).json({ error: err.message });
});
```
