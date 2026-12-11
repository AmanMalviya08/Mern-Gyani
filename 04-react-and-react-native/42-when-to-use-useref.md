# 42. When would you use `useRef`?

## Overview

`useRef(initialValue)` returns a mutable `{ current: initialValue }` object that **persists for the full lifetime of the component**, and **mutating `.current` does NOT trigger a re-render**.

---

## 3 Primary Use Cases
1. **Accessing DOM Elements** (focusing an input, scrolling, measuring dimensions, integrating third-party DOM libs).
2. **Storing Mutable Values Across Renders Without Re-rendering** (timer IDs, WebSocket instances, `previousValue`, render counters).
3. **Avoiding Stale Closures** (keeping a ref synced to the latest state/callback for async handlers).

---

## Code Examples

```jsx
import { useEffect, useRef, useState } from "react";

export function StopwatchAndFocus() {
  const [seconds, setSeconds] = useState(0);
  const inputRef = useRef(null);   // 1. DOM element reference
  const timerRef = useRef(null);   // 2. Mutable timer ID (no re-render needed)
  const prevSecondsRef = useRef(0); // 3. Track previous value

  useEffect(() => {
    inputRef.current?.focus(); // Focus input on mount
  }, []);

  useEffect(() => {
    prevSecondsRef.current = seconds;
  }, [seconds]);

  const start = () => {
    if (timerRef.current) return;
    timerRef.current = setInterval(() => setSeconds((s) => s + 1), 1000);
  };

  const stop = () => {
    clearInterval(timerRef.current);
    timerRef.current = null;
  };

  return (
    <div>
      <input ref={inputRef} placeholder="Auto-focused on mount" />
      <p>Seconds: {seconds} (Previous: {prevSecondsRef.current})</p>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </div>
  );
}
```
