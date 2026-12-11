# 45. What are Controlled and Uncontrolled Components?

## Overview

In React forms, **Controlled** and **Uncontrolled** refer to *who owns the form input's state*:

| Aspect | Controlled Component | Uncontrolled Component |
| :--- | :--- | :--- |
| **Source of Truth** | **React state** (`value` + `onChange`) | **The DOM** itself (accessed via `useRef` or `FormData`) |
| **Validation / Formatting** | Instant on every keystroke | Typically on form submit |
| **Re-renders** | Re-renders on every keystroke | Zero re-renders while typing |
| **Best For** | Dynamic validation, conditional fields, formatting (credit cards, search) | Simple forms, file inputs (`<input type="file" />` is always uncontrolled), large forms with performance libs (`react-hook-form`) |

---

## Code Example

```jsx
import { useRef, useState } from "react";

// 1. Controlled Component: React state drives the input value
export function ControlledForm() {
  const [email, setEmail] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log("Controlled submit:", email);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Email"
      />
      <button type="submit" disabled={!email.includes("@")}>
        Submit
      </button>
    </form>
  );
}

// 2. Uncontrolled Component: DOM holds the value; read via ref/FormData on submit
export function UncontrolledForm() {
  const nameRef = useRef(null);

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log("Uncontrolled submit:", nameRef.current.value);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} defaultValue="Alice" placeholder="Name" />
      <button type="submit">Submit</button>
    </form>
  );
}
```
