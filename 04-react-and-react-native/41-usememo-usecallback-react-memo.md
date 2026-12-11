# 41. How do `useMemo`, `useCallback`, and `React.memo` differ?

## Overview

All three are **memoization** tools in React to avoid unnecessary work during re-renders, but they memoize **different things**:

| API | What It Memoizes | Purpose |
| :--- | :--- | :--- |
| **`React.memo(Component)`** | A **Component's rendered output** | Skips re-rendering the child if its `props` haven't shallowly changed |
| **`useMemo(() => value, deps)`** | A **computed value** (or object/array reference) | Avoids re-running expensive calculations on every render |
| **`useCallback(fn, deps)`** | A **function reference** | Keeps the same function identity across renders (useful when passing callbacks to `React.memo` children or `useEffect` deps) |

> `useCallback(fn, deps)` is equivalent to `useMemo(() => fn, deps)`.

---

## Code Example

```jsx
import React, { useState, useMemo, useCallback } from "react";

// 1. React.memo: skips re-render unless `items` or `onSelect` reference changes
const ExpensiveList = React.memo(function ExpensiveList({ items, onSelect }) {
  console.log("ExpensiveList rendered");
  return (
    <ul>
      {items.map((item) => (
        <li key={item.id} onClick={() => onSelect(item.id)}>
          {item.name}
        </li>
      ))}
    </ul>
  );
});

export function Dashboard({ rawItems }) {
  const [filter, setFilter] = useState("");
  const [darkMode, setDarkMode] = useState(false);

  // 2. useMemo: only recalculates filtered list when rawItems or filter changes (not when darkMode toggles!)
  const filteredItems = useMemo(() => {
    return rawItems.filter((item) =>
      item.name.toLowerCase().includes(filter.toLowerCase())
    );
  }, [rawItems, filter]);

  // 3. useCallback: preserves function identity so ExpensiveList doesn't re-render on darkMode toggle
  const handleSelect = useCallback((id) => {
    console.log("Selected item:", id);
  }, []);

  return (
    <div className={darkMode ? "dark" : "light"}>
      <button onClick={() => setDarkMode((d) => !d)}>Toggle Theme</button>
      <input value={filter} onChange={(e) => setFilter(e.target.value)} />
      <ExpensiveList items={filteredItems} onSelect={handleSelect} />
    </div>
  );
}
```
