# 30. How do you build Centralized Error Handling in Express?

## Overview

Instead of duplicating `res.status(...).json(...)` error formatting in every controller, Express supports a **centralized error-handling middleware** with **4 parameters**: `(err, req, res, next)`.

It must be registered **after all routes and regular middlewares** (`app.use(errorHandler)`).

---

## Best-Practice Architecture
1. **Custom `AppError` Class**: Distinguishes **operational errors** (expected: validation failure, 404 not found, unauthorized) from **programming bugs** (unexpected: `TypeError`, DB crash).
2. **Async Error Forwarding**: Wrap async routes (in Express 4) or rely on Express 5's built-in async error forwarding so rejected promises reach `next(err)`.
3. **404 Catch-All Middleware**: Placed right before the error handler to turn unmatched routes into a `404 AppError`.
4. **Central Error Middleware**: Logs full stack traces internally, returns sanitized JSON to the client (hiding stack traces in `production`).

---

## Code Example

```javascript
const express = require("express");
const app = express();

// 1. Custom Operational Error class
class AppError extends Error {
  constructor(message, statusCode = 500, code = "INTERNAL_ERROR") {
    super(message);
    this.statusCode = statusCode;
    this.code = code;
    this.isOperational = true;
    Error.captureStackTrace(this, this.constructor);
  }
}

// 2. Example route throwing an operational error
app.get("/users/:id", async (req, res, next) => {
  try {
    const user = null; // Simulated DB miss
    if (!user) {
      throw new AppError("User not found", 404, "USER_NOT_FOUND");
    }
    res.json(user);
  } catch (err) {
    next(err); // Forward to centralized error handler
  }
});

// 3. 404 Handler for unmatched routes
app.use((req, res, next) => {
  next(new AppError(`Route ${req.originalUrl} not found`, 404, "NOT_FOUND"));
});

// 4. Centralized Error-Handling Middleware (MUST have 4 arguments!)
app.use((err, req, res, next) => {
  const statusCode = err.statusCode || 500;
  const isProd = process.env.NODE_ENV === "production";

  console.error("[ERROR]", err);

  res.status(statusCode).json({
    success: false,
    code: err.code || "INTERNAL_ERROR",
    message: err.isOperational || !isProd ? err.message : "Something went wrong",
    ...(isProd ? {} : { stack: err.stack }),
  });
});
```
