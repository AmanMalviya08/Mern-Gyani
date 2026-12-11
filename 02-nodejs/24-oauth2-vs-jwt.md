# 24. How is OAuth2 different from JWT? (Plus OAuth 1.0 vs OAuth 2.0)

## Overview

Comparing **OAuth2** and **JWT** is comparing an **authorization framework/protocol** to a **token format**:

- **OAuth 2.0** is an **authorization protocol/framework** that defines *how* a third-party app gets delegated permission to access a user's resources (e.g., "Sign in with Google" or letting an app read your GitHub repos) without sharing the user's password.
- **JWT (JSON Web Token)** is a **data/token format** (`header.payload.signature`) used to securely represent claims between two parties.

> They are **not mutually exclusive**—OAuth2 (and OpenID Connect on top of OAuth2) frequently uses JWTs as the format for its `access_token` or `id_token`.

---

## OAuth 2.0 vs. JWT

| Aspect | OAuth 2.0 | JWT |
| :--- | :--- | :--- |
| **What is it?** | Authorization **protocol / workflow** | Self-contained **token format** |
| **Roles / Flow** | Resource Owner, Client, Authorization Server, Resource Server (Authorization Code + PKCE flow, etc.) | Header, Payload (claims), Signature |
| **Token Format** | Opaque string *or* JWT (OAuth2 doesn't mandate a format) | Always base64url-encoded JSON with signature/encryption |
| **Authentication?** | OAuth2 is for **authorization**; **OIDC (OpenID Connect)** adds authentication (`id_token` is a JWT) | Often used as bearer token for stateless authentication |

---

## OAuth 1.0 vs. OAuth 2.0

OAuth 2.0 is a **complete redesign** of OAuth 1.0 (not backward compatible), created to simplify client implementation and support mobile, SPA, and server-to-server apps.

| Aspect | OAuth 1.0 / 1.0a | OAuth 2.0 |
| :--- | :--- | :--- |
| **Security Mechanism** | **Cryptographic request signing** on every API call (HMAC-SHA1 / RSA-SHA1 with nonce + timestamp) | **Bearer tokens over HTTPS/TLS** (relies on TLS for transport security) |
| **HTTPS Requirement** | Worked over plain HTTP because every request was signed | **Requires HTTPS** (bearer tokens can be replayed if intercepted) |
| **Complexity** | Complex signature base string construction & parameter normalization (error-prone) | Simple `Authorization: Bearer <token>` header |
| **Client Support** | Primarily web apps | Web, Mobile (PKCE), SPAs, IoT/Device Flow, Machine-to-Machine (`client_credentials`) |
| **Token Lifecycle** | Long-lived tokens, no built-in refresh flow | Short-lived **access tokens** + **refresh tokens** |
| **Separation of Roles** | Combined auth & resource server | Clear separation between **Authorization Server** and **Resource Server** |

---

## Code Examples

### 1. OAuth 1.0a Style (Signing Every Request) vs. OAuth 2.0 Style (Bearer Token)
```javascript
const crypto = require("crypto");

// OAuth 1.0a: Every API request must be cryptographically signed with consumer & token secrets
function signOAuth1Request(method, url, params, consumerSecret, tokenSecret) {
  const sortedParams = Object.keys(params)
    .sort()
    .map((k) => `${encodeURIComponent(k)}=${encodeURIComponent(params[k])}`)
    .join("&");

  const baseString = [
    method.toUpperCase(),
    encodeURIComponent(url),
    encodeURIComponent(sortedParams),
  ].join("&");

  const signingKey = `${encodeURIComponent(consumerSecret)}&${encodeURIComponent(tokenSecret)}`;
  return crypto.createHmac("sha1", signingKey).update(baseString).digest("base64");
}

// OAuth 2.0: Simply send the Bearer token over HTTPS
async function callApiWithOAuth2(accessToken) {
  const res = await fetch("https://api.example.com/v1/profile", {
    headers: {
      Authorization: `Bearer ${accessToken}`,
    },
  });
  return res.json();
}
```

### 2. OAuth2 Authorization Code Flow Issuing a JWT

```javascript
// Conceptual OAuth2 Authorization Code Exchange -> Returns Access Token (often a JWT)
async function handleOAuthCallback(authCode) {
  // 1. Exchange authorization code for OAuth2 tokens at provider (e.g., Google)
  const tokenRes = await fetch("https://oauth2.googleapis.com/token", {
    method: "POST",
    headers: { "Content-Type": "application/x-www-form-urlencoded" },
    body: new URLSearchParams({
      code: authCode,
      client_id: process.env.GOOGLE_CLIENT_ID,
      client_secret: process.env.GOOGLE_CLIENT_SECRET,
      redirect_uri: "http://localhost:3000/auth/google/callback",
      grant_type: "authorization_code",
    }),
  });

  const { access_token, id_token } = await tokenRes.json();
  // `id_token` is a JWT containing user claims (email, sub, name)
  // `access_token` may be an opaque token or a JWT for calling Google APIs
  return { access_token, id_token };
}
```
