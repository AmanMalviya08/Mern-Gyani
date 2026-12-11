# 39. What is the difference between `state` and `props`?

## Overview

| Aspect | `props` (Properties) | `state` |
| :--- | :--- | :--- |
| **Ownership** | Passed **down** from parent to child | Owned and managed **internally** by the component |
| **Mutability** | **Read-only (immutable)** inside the child | **Mutable** via `setState` / `useState` setter |
| **Triggers Re-render?** | Yes, when parent passes new prop values | Yes, when state setter updates to a new value (`Object.is`) |
| **Purpose** | Configuring a component & passing callbacks | Tracking dynamic UI data over time (inputs, toggles, fetched data) |

---

## Code Example

```jsx
import { useState } from "react";

// Child receives `count` and `onIncrement` as read-only props
function CounterDisplay({ title, count, onIncrement }) {
  // title = "New"; // Never mutate props!
  return (
    <div>
      <h3>{title}: {count}</h3>
      <button onClick={onIncrement}>+1</button>
    </div>
  );
}

// Parent owns the `count` state and passes it down as props
export function CounterContainer() {
  const [count, setCount] = useState(0);

  return (
    <CounterDisplay
      title="Clicks"
      count={count}
      onIncrement={() => setCount((c) => c + 1)}
    />
  );
}
```
