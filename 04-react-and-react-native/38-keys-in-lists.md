# 38. Why are `key` props important in lists?

## Overview

The `key` prop gives React a **stable, unique identity** for each element in a list across re-renders so reconciliation can tell which items were **added, removed, reordered, or unchanged**.

---

## Why Using Array `index` as `key` Causes Bugs
If you use `index` as `key` and items are inserted at the top, deleted, or sorted:
- React matches items by position (`0`, `1`, `2`) instead of identity.
- Component **local state** (like `<input>` values, checkboxes, animations) stays attached to the wrong item!
- Performance degrades because React needlessly updates every shifted item.

> `index` is only safe as a `key` if the list is **static** (never reordered, filtered, or mutated).

---

## Code Example (Bug with `index` vs. Fix with `item.id`)

```jsx
import { useState } from "react";

export function TodoList() {
  const [items, setItems] = useState([
    { id: "a1", label: "First" },
    { id: "b2", label: "Second" },
  ]);

  const prependItem = () => {
    setItems([{ id: crypto.randomUUID(), label: "New Top Item" }, ...items]);
  };

  return (
    <div>
      <button onClick={prependItem}>Add to Top</button>

      {/* BAD: key={index} shifts state (e.g., typed input) onto the wrong item! */}
      {/* {items.map((item, index) => <Row key={index} label={item.label} />)} */}

      {/* GOOD: stable unique ID preserves each row's own state */}
      {items.map((item) => (
        <Row key={item.id} label={item.label} />
      ))}
    </div>
  );
}

function Row({ label }) {
  const [note, setNote] = useState("");
  return (
    <div>
      <span>{label}: </span>
      <input value={note} onChange={(e) => setNote(e.target.value)} placeholder="Add note..." />
    </div>
  );
}
```
