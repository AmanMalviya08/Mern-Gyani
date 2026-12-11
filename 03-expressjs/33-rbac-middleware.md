# 33. How would you implement Role-Based Access Control (RBAC) as Middleware?

## Overview

**Role-Based Access Control (RBAC)** restricts route access based on the authenticated user's role (e.g., `"admin"`, `"editor"`, `"user"`).

In Express, RBAC is cleanly implemented as a **two-step middleware chain**:
1. **`authenticate`**: Verifies the JWT/session and attaches `req.user` (e.g., `{ id, role }`). Returns `401 Unauthorized` if missing/invalid.
2. **`authorize(...allowedRoles)`**: A **higher-order middleware factory** that checks if `req.user.role` is included in `allowedRoles`. Returns `403 Forbidden` if not permitted.

---

## Code Example

```javascript
const express = require("express");
const jwt = require("jsonwebtoken");
const app = express();

// 1. Authentication Middleware (Who are you?) -> 401 if unauthenticated
function authenticate(req, res, next) {
  const authHeader = req.headers.authorization;
  if (!authHeader?.startsWith("Bearer ")) {
    return res.status(401).json({ error: "Authentication required" });
  }

  try {
    const token = authHeader.split(" ")[1];
    req.user = jwt.verify(token, process.env.JWT_SECRET); // { sub, role }
    next();
  } catch {
    return res.status(401).json({ error: "Invalid or expired token" });
  }
}

// 2. Authorization Middleware Factory (Are you allowed?) -> 403 if forbidden
function authorize(...allowedRoles) {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({ error: "Authentication required" });
    }
    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        error: "Forbidden: insufficient permissions",
      });
    }
    next();
  };
}

// 3. Usage on Routes
app.get("/public/health", (req, res) => res.json({ ok: true }));

app.get(
  "/admin/analytics",
  authenticate,
  authorize("admin", "superadmin"),
  (req, res) => {
    res.json({ revenue: 125000 });
  }
);

app.post(
  "/articles",
  authenticate,
  authorize("editor", "admin"),
  (req, res) => {
    res.status(201).json({ createdBy: req.user.sub });
  }
);
```

> **Tip**: For finer-grained systems, extend this to **Permission-Based Access Control** (map roles -> permissions like `["users:read", "orders:refund"]` and check `requirePermission("orders:refund")`).
