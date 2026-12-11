# 15. In TypeScript, what is the difference between `interface` and `type`, and why use Generics?

## Overview

Both `interface` and `type` (type alias) describe shapes of values in TypeScript, and for most object types they are interchangeable—with a few key differences.

| Feature | `interface` | `type` |
| :--- | :--- | :--- |
| **Primitives, Unions, Tuples** | Cannot represent (`type ID = string \| number`) | Can represent anything (primitives, unions, intersections, tuples, mapped types) |
| **Declaration Merging** | **Yes** (two `interface User` declarations merge automatically) | **No** (duplicate identifier error) |
| **Extending** | `extends` keyword | Intersection `&` |
| **Performance / Errors** | Slightly faster in large codebases; cleaner error messages | Can expand complex nested aliases in errors |

> Rule of thumb: Use `interface` for public object contracts/APIs and class `implements`; use `type` for unions, intersections, tuples, and utility/mapped types.

---

## Why Use Generics?
**Generics** (`<T>`) let you write **reusable, type-safe components, functions, and classes** that work with *any* type while preserving exact type information—instead of losing type safety with `any` or duplicating code for each type.

---

## Code Examples

```typescript
// 1. Interface with Declaration Merging & Extension
interface User {
  id: number;
  name: string;
}

interface User {
  email: string; // Merges with User above!
}

interface Admin extends User {
  role: "admin" | "superadmin";
}

// 2. Type Alias for Unions, Tuples, and Intersections
type ID = string | number;
type Coordinates = [number, number];
type ApiResult<T> = { success: true; data: T } | { success: false; error: string };

// 3. Why Generics? Preserving type safety without `any`
// BAD: loses type info
function identityAny(val: any): any {
  return val;
}

// GOOD: preserves exact input type
function identity<T>(val: T): T {
  return val;
}

const str = identity("hello"); // TypeScript knows `str` is string (literal "hello")
const num = identity<number>(42);

// 4. Practical Generic: API Response Wrapper + Constraints (`extends`)
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const admin: Admin = { id: 1, name: "Raj", email: "raj@dev.io", role: "admin" };
const adminRole = getProperty(admin, "role"); // Type is "admin" | "superadmin"
// getProperty(admin, "missing"); // Compile-time Error!
```
