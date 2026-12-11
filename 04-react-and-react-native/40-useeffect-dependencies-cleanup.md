# 40. How does `useEffect` work, including Dependencies and Cleanup?

## Overview

`useEffect` lets you synchronize a React component with an **external system** (network requests, timers, WebSockets, DOM event listeners, browser APIs) **after** React commits the render to the DOM.

---

## Dependency Array Behavior

| Syntax | When Effect Runs |
| :--- | :--- |
| `useEffect(fn)` (no array) | After **every** render |
| `useEffect(fn, [])` (empty array) | Once on **mount** (and cleanup on **unmount**) |
| `useEffect(fn, [a, b])` | On mount + whenever `a` or `b` changes (compared via `Object.is`) |

---

## Cleanup Function
If your effect returns a function `() => { ... }`, React runs it:
1. **Before** re-running the effect when dependencies change.
2. When the component **unmounts**.

This prevents memory leaks, duplicate event listeners, and race conditions (e.g., aborting stale `fetch` requests).

---

## Code Example

```jsx
import { useEffect, useState } from "react";

export function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function loadUser() {
      try {
        const res = await fetch(`/api/users/${userId}`, {
          signal: controller.signal,
        });
        const data = await res.json();
        setUser(data);
      } catch (err) {
        if (err.name !== "AbortError") console.error(err);
      }
    }

    loadUser();

    // Cleanup: aborts in-flight request if userId changes or component unmounts
    return () => {
      controller.abort();
    };
  }, [userId]); // Re-runs whenever `userId` changes

  return <div>{user ? user.name : "Loading..."}</div>;
}
```
