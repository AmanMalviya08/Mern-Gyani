# 36. What is the difference between `PUT` and `PATCH`, and between status codes `401` and `403`?

## Part 1: `PUT` vs. `PATCH`

| Feature | `PUT` | `PATCH` |
| :--- | :--- | :--- |
| **Semantics** | **Full replacement** of the target resource | **Partial update** of specific fields |
| **Payload** | Must send the **entire** resource representation (omitted fields may be reset to `null`/defaults) | Only sends the fields to change |
| **Idempotency** | **Idempotent** (calling N times yields the exact same state) | Not guaranteed idempotent (e.g., `{ "op": "increment" }`), though simple field updates are |

```javascript
// Existing User: { id: 1, name: "Alice", email: "alice@ex.com", role: "user" }

// PUT /users/1 -> replaces entire resource
app.put("/users/:id", async (req, res) => {
  const { name, email, role } = req.body; // Expects full object
  const updated = await db.users.replace(req.params.id, { name, email, role });
  res.json(updated);
});

// PATCH /users/1 -> updates only provided fields, e.g. { "name": "Alice Cooper" }
app.patch("/users/:id", async (req, res) => {
  const updated = await db.users.updateFields(req.params.id, req.body);
  res.json(updated);
});
```

---

## Part 2: `401 Unauthorized` vs. `403 Forbidden`

| Status Code | Meaning | Real-World Analogy | When to Return |
| :--- | :--- | :--- | :--- |
| **`401 Unauthorized`** | **Unauthenticated** ("Who are you?") | Trying to enter a building without an ID badge | Missing, malformed, or expired JWT/session |
| **`403 Forbidden`** | **Authenticated, but not authorized** ("I know who you are, but you can't do this") | Your ID badge works at the front door, but not for the server room | Logged-in `"user"` trying to access `/admin/delete-all` |

```javascript
// 401: No valid token
if (!req.user) {
  return res.status(401).json({ error: "Please log in first" });
}

// 403: Valid user, wrong role
if (req.user.role !== "admin") {
  return res.status(403).json({ error: "Admin access required" });
}
```
