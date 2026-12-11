# 43. What is a Stale Closure in Hooks, and how do you fix it?

## Overview

A **stale closure** happens when a hook callback (`useEffect`, `setInterval`, `useCallback`, event listener) captures a variable (`state` or `props`) from an **older render** and continues reading that outdated value even after state has updated.

---

## Why It Happens
Every render in a React functional component has its own snapshot of `state` and `props`. If `useEffect(..., [])` runs only on mount, its closure permanently sees `count === 0` from the first render.

---

## 3 Ways to Fix Stale Closures
1. **Functional State Updates (`setCount(prev => prev + 1)`)**: Doesn't need `count` in the closure or dependency array.
2. **Include Dependencies in the Dependency Array**: Let `useEffect` / `useCallback` re-subscribe with fresh values (remembering to return a cleanup function).
3. **`useRef` for Latest Value**: Store the latest state/callback in a ref when you cannot re-register an effect/interval.

---

## Code Example

```jsx
import { useEffect, useRef, useState } from "react";

export function StaleClosureDemo() {
  const [count, setCount] = useState(0);

  // BUG: Stale closure! `count` is always 0 inside this interval
  useEffect(() => {
    const id = setInterval(() => {
      // console.log("Stale count:", count); // Always logs 0!
      // setCount(count + 1);                // Stuck at 1 forever!
    }, 1000);
    return () => clearInterval(id);
  }, []);

  // FIX 1: Functional updater (best for updating state based on previous state)
  useEffect(() => {
    const id = setInterval(() => {
      setCount((prev) => prev + 1);
    }, 1000);
    return () => clearInterval(id);
  }, []);

  // FIX 2: useRef when you need to READ the latest state inside a non-restarting listener
  const latestCountRef = useRef(count);
  latestCountRef.current = count;

  useEffect(() => {
    const onKeyDown = (e) => {
      if (e.key === "Enter") {
        console.log("Always fresh count:", latestCountRef.current);
      }
    };
    window.addEventListener("keydown", onKeyDown);
    return () => window.removeEventListener("keydown", onKeyDown);
  }, []);

  return <div>Count: {count}</div>;
}
```
