# 13. How do `map`, `filter`, `reduce`, and `forEach` differ?

## Overview

All four are `Array.prototype` higher-order methods that iterate over array elements, but they differ in **return value**, **purpose**, and **chainability**.

| Method | Return Value | Array Length | Purpose | Chainable? |
| :--- | :--- | :--- | :--- | :--- |
| `forEach` | `undefined` | N/A | Side effects (logging, mutating external state) | No |
| `map` | New array | Same as original | Transform each element 1-to-1 | Yes |
| `filter` | New array | `<=` original | Keep elements matching a predicate | Yes |
| `reduce` | Single accumulated value | Reduced to 1 value (number, object, array, etc.) | Aggregate/fold array into one result | Yes (depending on return type) |

> Note: None of them mutate the original array directly (unless your callback explicitly mutates objects inside it). Also, `break` / `continue` do **not** work in any of them—use `for...of`, `some()`, or `every()` if you need early exit.

---

## Code Examples

```javascript
const orders = [
  { id: 1, item: "Laptop", price: 1000, paid: true },
  { id: 2, item: "Mouse", price: 50, paid: false },
  { id: 3, item: "Monitor", price: 300, paid: true },
];

// 1. forEach: side effects only, returns undefined
orders.forEach((order) => {
  console.log(`Order #${order.id}: ${order.item}`);
});

// 2. map: 1-to-1 transformation
const itemNames = orders.map((order) => order.item);
// ["Laptop", "Mouse", "Monitor"]

// 3. filter: keep items passing condition
const paidOrders = orders.filter((order) => order.paid);
// [{ id: 1, ... }, { id: 3, ... }]

// 4. reduce: fold into a single value (sum of paid orders)
const totalRevenue = orders
  .filter((order) => order.paid)
  .reduce((sum, order) => sum + order.price, 0);
// 1300

// 5. reduce to group items by property
const groupedByPaid = orders.reduce((acc, order) => {
  const key = order.paid ? "paid" : "unpaid";
  acc[key] = acc[key] || [];
  acc[key].push(order);
  return acc;
}, {});
```
