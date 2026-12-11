# 44. When would you choose Context API over Redux?

## Overview

Both **Context API** and **Redux (Redux Toolkit)** share state across components without prop drilling, but they solve different scales of problems.

| Aspect | React Context API | Redux (Redux Toolkit) |
| :--- | :--- | :--- |
| **Best For** | Low-frequency global values (theme, locale, auth user, feature flags) | Complex, frequently updated app state shared across many unrelated components |
| **Re-render Performance** | Any change to Context value re-renders **all** consumers (`useContext`) | **Fine-grained selectors** (`useSelector`) re-render only components whose slice changed |
| **Tooling & Middleware** | None built-in | Time-travel DevTools, middleware, RTK Query caching, structured slices |
| **Bundle / Boilerplate** | Zero extra dependencies | Extra dependency (small with Redux Toolkit) |

---

## When to Choose Context API
- Simple, **infrequently changing** state (Theme, Auth session, Language/i18n).
- Small-to-medium apps where you just want to avoid prop drilling.
- Compound components (e.g., `<Tabs>`, `<Modal>`) sharing local subtree state.

## When to Choose Redux (or Zustand)
- High-frequency updates (real-time dashboards, collaborative editors, shopping carts with complex derived state).
- You need predictable state transitions, middleware, or Redux DevTools debugging.
- Note: For **server state** (API caching, pagination, retries), prefer **TanStack Query (React Query)** or **RTK Query** over manual Redux/Context.

---

## Code Example (Clean Context API Pattern)

```jsx
import { createContext, useContext, useState, useMemo } from "react";

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);

  // Memoize context value so consumers don't re-render needlessly
  const value = useMemo(
    () => ({
      user,
      login: (userData) => setUser(userData),
      logout: () => setUser(null),
    }),
    [user]
  );

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

export function useAuth() {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error("useAuth must be used inside AuthProvider");
  return ctx;
}
```
