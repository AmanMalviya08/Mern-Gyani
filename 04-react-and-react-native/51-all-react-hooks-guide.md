# 51. Complete Guide to All React Hooks

React Hooks (introduced in React 16.8, expanded in React 18 & 19) let function components use state, lifecycle effects, refs, context, concurrent transitions, and form actions.

---

## 1. State Hooks

### `useState`
Manages local component state.
```jsx
const [count, setCount] = useState(0);
// Functional update (safe when depending on previous state)
setCount((prev) => prev + 1);
```

### `useReducer`
Manages complex state transitions with a reducer `(state, action) => newState` (great when next state depends on previous state or multiple sub-values).
```jsx
function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };
    case "reset":
      return { count: 0 };
    default:
      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });
  return <button onClick={() => dispatch({ type: "increment" })}>{state.count}</button>;
}
```

---

## 2. Effect & Lifecycle Hooks

| Hook | When It Runs | Use Case |
| :--- | :--- | :--- |
| **`useEffect`** | **After** browser paint (asynchronous) | API calls, subscriptions, timers, event listeners |
| **`useLayoutEffect`** | **Before** browser paint (synchronously after DOM mutation) | Measuring DOM layout/scroll/width to prevent visual flicker |
| **`useInsertionEffect`** | **Before** any DOM mutations (for CSS-in-JS libraries) | Injecting `<style>` tags before layout reads |

```jsx
useLayoutEffect(() => {
  const rect = boxRef.current.getBoundingClientRect();
  setWidth(rect.width); // Runs before user sees the frame
}, []);
```

---

## 3. Context Hook

### `useContext`
Subscribes to a React Context value without prop drilling.
```jsx
const theme = useContext(ThemeContext);
```

---

## 4. Ref & Imperative Hooks

### `useRef`
Holds a mutable `.current` value across renders without triggering re-renders (DOM refs, timer IDs, previous values).

### `useImperativeHandle`
Customizes the ref value exposed to a parent component when using `ref` / `forwardRef`.
```jsx
const CustomInput = forwardRef((props, ref) => {
  const inputRef = useRef(null);
  useImperativeHandle(ref, () => ({
    focusInput: () => inputRef.current.focus(),
  }));
  return <input ref={inputRef} {...props} />;
});
```

---

## 5. Performance & Memoization Hooks

- **`useMemo(() => compute(a, b), [a, b])`**: Caches a computed **value** between renders.
- **`useCallback(fn, [deps])`**: Caches a **function reference** between renders.

---

## 6. React 18 Concurrent & Utility Hooks

### `useTransition`
Marks state updates as non-urgent so urgent updates (typing, clicking) stay responsive.
```jsx
const [isPending, startTransition] = useTransition();
startTransition(() => setFilteredList(heavyFilter(query)));
```

### `useDeferredValue`
Defers re-rendering a non-urgent part of the UI by keeping the previous value until urgent work finishes.
```jsx
const deferredQuery = useDeferredValue(query);
```

### `useId`
Generates unique, SSR-safe IDs for accessibility attributes (`htmlFor`, `aria-describedby`).
```jsx
const id = useId();
return (
  <>
    <label htmlFor={id}>Email</label>
    <input id={id} type="email" />
  </>
);
```

### `useSyncExternalStore`
Safely subscribes to external non-React stores (Redux, Zustand, `window.innerWidth`) without tearing in concurrent rendering.
```jsx
const isOnline = useSyncExternalStore(
  (cb) => {
    window.addEventListener("online", cb);
    window.addEventListener("offline", cb);
    return () => {
      window.removeEventListener("online", cb);
      window.removeEventListener("offline", cb);
    };
  },
  () => navigator.onLine
);
```

### `useDebugValue`
Displays a custom label for custom hooks inside React DevTools.

---

## 7. React 19 Hooks (Actions, Forms & Optimistic UI)

### `useActionState`
Manages async form/action state (`[state, formAction, isPending]`).
```jsx
const [error, submitAction, isPending] = useActionState(async (prevState, formData) => {
  const res = await saveProfile(formData.get("name"));
  return res.error || null;
}, null);
```

### `useFormStatus` (from `react-dom`)
Reads the pending state of the parent `<form>` inside a child submit button.
```jsx
import { useFormStatus } from "react-dom";
function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? "Saving..." : "Save"}</button>;
}
```

### `useOptimistic`
Shows optimistic UI immediately while an async mutation is in flight, rolling back automatically when settled.
```jsx
const [optimisticLikes, addOptimisticLike] = useOptimistic(
  likes,
  (current, delta) => current + delta
);
```

### `use` (API / Hook-like)
Reads a Promise (suspending with `<Suspense>`) or Context conditionally (unlike `useContext`, `use()` can be called inside `if` blocks).

---

## 8. Custom Hooks
A reusable function starting with `use` that composes built-in hooks.

```jsx
function useDebounce(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);
  return debounced;
}
```
