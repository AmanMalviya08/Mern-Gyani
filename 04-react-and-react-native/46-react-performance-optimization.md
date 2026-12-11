# 46. How do you improve the performance of a slow React app?

## Overview

Always **profile first** using **React DevTools Profiler** (to find wasted re-renders and slow commits) and Chrome **Performance** tab (to find main-thread JS bottlenecks), then apply targeted optimizations:

---

## Key Optimization Techniques

1. **Colocate State & Split Components**:
   - Move fast-changing state (like a search input or hover state) down into smaller leaf components instead of keeping it at the top of a giant tree.
2. **List Virtualization (Windowing)**:
   - For long lists/tables (1,000+ rows), use `@tanstack/react-virtual` or `react-window` so only visible DOM nodes are mounted.
3. **Code Splitting & Lazy Loading**:
   - Use `React.lazy()` + `<Suspense>` for heavy routes, charts, or modals to shrink initial JS bundle size.
4. **Memoization (Targeted, Not Everywhere)**:
   - Use `React.memo`, `useMemo`, and `useCallback` on genuinely expensive subtrees/computations.
5. **Concurrent Rendering (`useTransition` / `useDeferredValue`)**:
   - Mark heavy non-urgent updates (filtering a huge list) as transitions so typing stays responsive.
6. **Avoid Unnecessary Context Re-renders**:
   - Split large Contexts (e.g., `StateContext` vs `DispatchContext`) and memoize provider values.
7. **Debounce Expensive Handlers & Optimize Images**:
   - Debounce search API calls; lazy-load images (`loading="lazy"`).

---

## Code Example (`React.lazy` + `useTransition`)

```jsx
import React, { Suspense, useState, useTransition } from "react";

// 1. Route/Component Code Splitting
const HeavyChart = React.lazy(() => import("./HeavyChart"));

export function AnalyticsPage({ bigDataset }) {
  const [query, setQuery] = useState("");
  const [filtered, setFiltered] = useState(bigDataset);
  const [isPending, startTransition] = useTransition();

  const handleSearch = (e) => {
    const nextQuery = e.target.value;
    setQuery(nextQuery); // Urgent: keep input snappy

    // Non-urgent: defer heavy filtering so UI doesn't freeze
    startTransition(() => {
      setFiltered(
        bigDataset.filter((row) => row.name.includes(nextQuery))
      );
    });
  };

  return (
    <div>
      <input value={query} onChange={handleSearch} placeholder="Filter..." />
      {isPending && <span>Updating...</span>}
      <Suspense fallback={<div>Loading chart...</div>}>
        <HeavyChart data={filtered} />
      </Suspense>
    </div>
  );
}
```
