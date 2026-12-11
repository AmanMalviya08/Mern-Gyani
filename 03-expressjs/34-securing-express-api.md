# 34. How do you secure an Express API (CORS, Helmet, Rate Limiting, Validation)?

## Overview

Securing an Express API requires **defense-in-depth** across HTTP headers, origin policies, abuse prevention, and strict input validation.

---

## Key Security Layers

1. **Helmet (`helmet`)**: Sets secure HTTP response headers (`X-Content-Type-Options: nosniff`, `Strict-Transport-Security`, `Content-Security-Policy`, removes `X-Powered-By`).
2. **CORS (`cors`)**: Restricts which browser origins can read responses from your API. Never use `origin: "*"` together with `credentials: true`.
3. **Rate Limiting (`express-rate-limit`)**: Prevents brute-force logins and DoS attacks by capping requests per IP/user within a time window (use a Redis store in multi-server setups).
4. **Input Validation (`zod` / `joi`)**: Never trust `req.body`, `req.query`, or `req.params`. Validate types, lengths, and strip unknown fields to prevent injection and mass-assignment attacks.
5. **Payload Size Limits**: `express.json({ limit: "100kb" })` prevents memory exhaustion from huge JSON bodies.
6. **Additional Hardening**: Parameterized DB queries (prevent SQL/NoSQL injection), HTTPS only, `HttpOnly` + `Secure` + `SameSite` cookies.

---

## Code Example

```javascript
const express = require("express");
const helmet = require("helmet");
const cors = require("cors");
const rateLimit = require("express-rate-limit");
const { z } = require("zod");

const app = express();

// 1. Security Headers
app.use(helmet());

// 2. Strict CORS allowlist
const allowedOrigins = ["https://app.example.com", "http://localhost:5173"];
app.use(
  cors({
    origin: (origin, callback) => {
      if (!origin || allowedOrigins.includes(origin)) return callback(null, true);
      callback(new Error("Not allowed by CORS"));
    },
    credentials: true,
  })
);

// 3. Body size limit
app.use(express.json({ limit: "100kb" }));

// 4. Rate Limiting (stricter on auth endpoints)
const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100,
  standardHeaders: true,
  legacyHeaders: false,
});
app.use("/api/", apiLimiter);

// 5. Schema Validation Middleware (Zod)
const validate = (schema) => (req, res, next) => {
  const result = schema.safeParse(req.body);
  if (!result.success) {
    return res.status(400).json({ errors: result.error.flatten().fieldErrors });
  }
  req.body = result.data; // Stripped & validated data only!
  next();
};

const loginSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});

app.post("/api/login", validate(loginSchema), (req, res) => {
  res.json({ message: "Validated input", email: req.body.email });
});
```
