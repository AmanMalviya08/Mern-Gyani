# 14. What are Event Bubbling, Capturing, and Delegation?

## Overview

When an event (like a `click`) occurs on a nested DOM element, the DOM event lifecycle happens in **3 phases**:

1. **Capturing Phase (Trickling)**: Event travels top-down from `window` -> `document` -> `<html>` -> `<body>` -> parent -> target.
2. **Target Phase**: Event reaches the actual element that was clicked (`event.target`).
3. **Bubbling Phase**: Event bubbles bottom-up from the target back up to `window`.

By default, `addEventListener(type, fn)` registers listeners for the **bubbling phase**. Passing `{ capture: true }` (or `true`) listens during the **capturing phase**.

---

## Event Delegation
**Event Delegation** is a pattern that leverages **bubbling**: instead of attaching separate event listeners to 100 child elements, you attach **one** listener to a common parent and inspect `event.target` (or `event.target.closest(...)`) to handle events from any child—including dynamically added ones.

### Benefits of Event Delegation
- Lower memory footprint (1 listener instead of N).
- Automatically works for dynamically added/removed child elements.
- Cleaner setup and teardown.

---

## Code Examples

```html
<ul id="todo-list">
  <li data-id="1">Learn JS <button class="delete">X</button></li>
  <li data-id="2">Learn Node <button class="delete">X</button></li>
</ul>
```

```javascript
const list = document.getElementById("todo-list");

// 1. Event Delegation: single listener on parent <ul>
list.addEventListener("click", (event) => {
  const deleteBtn = event.target.closest(".delete");
  if (!deleteBtn) return; // Click wasn't on a delete button

  const li = deleteBtn.closest("li");
  console.log("Deleting item:", li.dataset.id);
  li.remove();
});

// 2. Capturing vs Bubbling & stopPropagation
const parent = document.getElementById("parent");
const child = document.getElementById("child");

parent.addEventListener("click", () => console.log("Parent Capture"), true);
parent.addEventListener("click", () => console.log("Parent Bubble"), false);
child.addEventListener("click", (e) => {
  console.log("Child Clicked");
  // e.stopPropagation(); // Stops bubbling up to Parent Bubble
});
// Clicking child logs: "Parent Capture" -> "Child Clicked" -> "Parent Bubble"
```
