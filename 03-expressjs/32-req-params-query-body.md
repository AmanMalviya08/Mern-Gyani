# 32. How do `req.params`, `req.query`, and `req.body` differ?

## Overview

All three properties on Express's `req` object extract data sent by the client, but from **different parts of the HTTP request**:

| Property | Where Data Comes From | Example Request | Use Case |
| :--- | :--- | :--- | :--- |
| `req.params` | **URL Path parameters** (named route segments `:id`) | `GET /users/42/posts/9` | Identifying a specific resource |
| `req.query` | **URL Query string** (after `?`) | `GET /users?role=admin&page=2` | Filtering, sorting, pagination, search |
| `req.body` | **HTTP Request Body** (requires body-parser middleware like `express.json()`) | `POST /users` with JSON payload | Creating/updating resources (complex/sensitive payloads) |

---

## Code Example

```javascript
const express = require("express");
const app = express();

// Required to populate req.body for JSON payloads
app.use(express.json());

// Example: PATCH /api/users/42?notify=true
// Body: { "name": "Aarav", "role": "editor" }
app.patch("/api/users/:userId", (req, res) => {
  const { userId } = req.params;     // "42" (always strings!)
  const { notify } = req.query;      // "true" (strings/arrays from URL)
  const { name, role } = req.body;   // "Aarav", "editor" (parsed JSON types)

  res.json({
    userId,
    notify: notify === "true",
    updatedFields: { name, role },
  });
});
```

### Important Notes
- `req.params` and `req.query` values are **strings** by default—validate and coerce them (e.g., with Zod or `Number()`).
- Never pass sensitive data (passwords, tokens) in `req.query` or `req.params` because URLs are logged in browser history, proxies, and server access logs—use `req.body` or headers.
