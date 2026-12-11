# 8. How do `Promise.all`, `Promise.allSettled`, `Promise.race`, and `Promise.any` differ?

## Overview

All four are Promise combinators that take an iterable of promises and return a single Promise, but they differ in **when they resolve or reject** (short-circuiting behavior).

| Combinator | Resolves When | Rejects When | Resolved Value |
| :--- | :--- | :--- | :--- |
| `Promise.all` | **All** promises fulfill | **Any** promise rejects (fail-fast) | Array of values in input order |
| `Promise.allSettled` | **All** promises settle (fulfill or reject) | Never rejects | Array of `{ status: "fulfilled", value }` or `{ status: "rejected", reason }` |
| `Promise.race` | **First** promise settles (fulfills or rejects) | **First** promise to settle rejects | Value of first settled promise |
| `Promise.any` | **First** promise fulfills | **All** promises reject | Value of first fulfilled promise (or `AggregateError` if all reject) |

---

## When to Use Each
- **`Promise.all`**: Dependent parallel requests where you need *all* results (e.g., loading user profile + permissions before rendering).
- **`Promise.allSettled`**: Independent parallel tasks where partial failure is okay (e.g., sending notifications to 5 channels, logging which succeeded/failed).
- **`Promise.race`**: Implementing a timeout for an async operation (`Promise.race([fetchData(), timeout(3000)])`).
- **`Promise.any`**: Querying multiple redundant mirrors/CDNs and taking the fastest successful response.

---

## Code Examples

```javascript
const p1 = Promise.resolve("User Data");
const p2 = new Promise((_, reject) => setTimeout(() => reject(new Error("Posts failed")), 50));
const p3 = new Promise((resolve) => setTimeout(() => resolve("Comments Data"), 100));

async function demoCombinators() {
  // 1. Promise.all (fail-fast)
  try {
    await Promise.all([p1, p2, p3]);
  } catch (err) {
    console.log("Promise.all rejected:", err.message); // "Posts failed"
  }

  // 2. Promise.allSettled (waits for everything)
  const settled = await Promise.allSettled([p1, p2, p3]);
  console.log("Promise.allSettled:", settled);
  /*
    [
      { status: 'fulfilled', value: 'User Data' },
      { status: 'rejected', reason: Error: Posts failed },
      { status: 'fulfilled', value: 'Comments Data' }
    ]
  */

  // 3. Promise.race (first to settle—even if it rejects!)
  const fastFail = new Promise((_, rej) => setTimeout(() => rej(new Error("Timeout")), 20));
  const slowOk = new Promise((res) => setTimeout(() => res("Done"), 100));

  try {
    await Promise.race([fastFail, slowOk]);
  } catch (err) {
    console.log("Promise.race rejected:", err.message); // "Timeout"
  }

  // 4. Promise.any (first to fulfill; ignores rejections unless ALL reject)
  const firstSuccess = await Promise.any([fastFail, slowOk]);
  console.log("Promise.any fulfilled:", firstSuccess); // "Done"

  // All reject -> AggregateError
  try {
    await Promise.any([Promise.reject("Err 1"), Promise.reject("Err 2")]);
  } catch (err) {
    console.log(err instanceof AggregateError); // true
    console.log("Errors:", err.errors);         // ["Err 1", "Err 2"]
  }
}

demoCombinators();
```
