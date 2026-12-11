# 37. What is the Virtual DOM, and how does Reconciliation work?

## Overview

- **Virtual DOM (VDOM)**: A lightweight, in-memory JavaScript object tree representing the real DOM (created by `React.createElement` / JSX). Reading/mutating JS objects is orders of magnitude faster than touching the browser's real DOM and triggering layout/paint.
- **Reconciliation**: The algorithm React uses (powered by the **React Fiber** engine) to diff the previous VDOM tree against the new VDOM tree after a state/prop update, and apply only the **minimal necessary mutations** to the real DOM.

---

## How Reconciliation (Diffing) Works
React optimizes tree diffing from $O(n^3)$ to **$O(n)$** using two heuristics:

1. **Different Element Types -> Full Teardown & Rebuild**:
   - Changing `<div>` to `<span>` (or `<ComponentA>` to `<ComponentB>`) destroys the old subtree (unmounts, runs cleanup, resets state) and mounts a brand-new subtree.
2. **Same Element Type -> Update Attributes/Props Only**:
   - `<div className="old" />` -> `<div className="new" />` keeps the exact same DOM node and only updates `className`.
3. **Children Lists & `key` Prop**:
   - React matches children across renders using `key` so insertions/reorders don't destroy and recreate sibling nodes.

---

## Code Example

```jsx
import { useState } from "react";

function ProfileCard({ isEditing }) {
  // Same component type (`input` vs `p` would teardown; same `div` updates in place)
  return (
    <div className={isEditing ? "card editing" : "card"}>
      {isEditing ? (
        <input defaultValue="Alice" />
      ) : (
        <p>Alice</p>
      )}
    </div>
  );
}

// React Fiber splits reconciliation into:
// 1. Render Phase (interruptible): computes VDOM / Fiber diff
// 2. Commit Phase (synchronous): applies minimal DOM mutations + runs effects
```
