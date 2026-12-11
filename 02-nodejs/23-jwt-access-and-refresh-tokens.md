# 23. How does JWT Authentication work with Access and Refresh Tokens?

## Overview

A **JSON Web Token (JWT)** is a compact, URL-safe, digitally signed token (`header.payload.signature`) used for stateless authentication.

Using a **dual-token pattern** (short-lived **Access Token** + long-lived **Refresh Token**) balances security and user experience:

| Token | Lifetime | Storage | Purpose |
| :--- | :--- | :--- | :--- |
| **Access Token** | Short (5–15 min) | In memory (React state) or `Authorization: Bearer <token>` | Authenticates API requests without DB lookup |
| **Refresh Token** | Long (7–30 days) | **`HttpOnly`, `Secure`, `SameSite=Strict` cookie** + hashed in DB/Redis | Obtains new access tokens; supports revocation & rotation |

---

## Authentication Flow
1. **Login**: User submits credentials -> server verifies password -> issues **Access Token** (short-lived) and **Refresh Token** (stored hashed in DB/Redis, sent in `HttpOnly` cookie).
2. **API Request**: Client sends `Authorization: Bearer <accessToken>` -> server verifies signature & expiration (`jwt.verify`).
3. **Token Expiry (`401`)**: Client calls `POST /auth/refresh` (browser automatically sends `HttpOnly` cookie).
4. **Refresh & Rotation**: Server verifies refresh token against DB/Redis, **revokes the old refresh token**, issues a **new** access + refresh token pair (Refresh Token Rotation). If a reused/stolen refresh token is detected, revoke the entire token family!
5. **Logout**: Server deletes refresh token from DB/Redis and clears the cookie.

---

## Code Example (Node.js + `jsonwebtoken`)

```javascript
const jwt = require("jsonwebtoken");
const crypto = require("crypto");

const ACCESS_SECRET = process.env.ACCESS_SECRET || "access-secret";
const REFRESH_SECRET = process.env.REFRESH_SECRET || "refresh-secret";

// Simulated DB store for active refresh token hashes
const refreshStore = new Map();

function issueTokens(user) {
  const accessToken = jwt.sign(
    { sub: user.id, role: user.role },
    ACCESS_SECRET,
    { expiresIn: "15m" }
  );

  const tokenId = crypto.randomUUID();
  const refreshToken = jwt.sign(
    { sub: user.id, jti: tokenId },
    REFRESH_SECRET,
    { expiresIn: "7d" }
  );

  // Store tokenId/hash in DB so it can be revoked
  refreshStore.set(tokenId, { userId: user.id, valid: true });
  return { accessToken, refreshToken };
}

function rotateRefreshToken(oldRefreshToken) {
  const payload = jwt.verify(oldRefreshToken, REFRESH_SECRET);
  const record = refreshStore.get(payload.jti);

  if (!record || !record.valid) {
    // Possible token reuse attack! Revoke all tokens for this user.
    throw new Error("Invalid or reused refresh token");
  }

  // Invalidate old token (one-time use rotation)
  refreshStore.delete(payload.jti);
  return issueTokens({ id: payload.sub, role: "user" });
}
```
