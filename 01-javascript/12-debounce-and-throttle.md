# 12. Explain Debounce and Throttle. Write a Debounce Function.

## Overview

Both **debounce** and **throttle** are rate-limiting techniques (implemented with closures and timers) to control how often an expensive function runs during rapid-fire events (typing, scrolling, resizing, clicking).

| Technique | Behavior | Best For |
| :--- | :--- | :--- |
| **Debounce** | Delays execution until **N ms after the last event**. Resets timer on every call. | Search input autocomplete, form validation, window resize end |
| **Throttle** | Ensures the function runs **at most once every N ms**, regardless of how many times triggered. | Scroll position tracking, mousemove, button spam prevention, game loops |

---

## Code Examples

### 1. Debounce Implementation (with `this` & `cancel`)
```javascript
function debounce(fn, delay = 300) {
  let timerId;

  function debounced(...args) {
    const context = this;
    clearTimeout(timerId);
    timerId = setTimeout(() => {
      fn.apply(context, args);
    }, delay);
  }

  debounced.cancel = () => {
    clearTimeout(timerId);
  };

  return debounced;
}

// Usage
const searchAPI = debounce((query) => {
  console.log("Fetching results for:", query);
}, 300);

searchAPI("r");
searchAPI("re");
searchAPI("rea");
searchAPI("react"); // Only "react" triggers after 300ms of inactivity
```

### 2. Throttle Implementation
```javascript
function throttle(fn, limit = 200) {
  let inThrottle = false;

  return function (...args) {
    if (inThrottle) return;

    fn.apply(this, args);
    inThrottle = true;

    setTimeout(() => {
      inThrottle = false;
    }, limit);
  };
}

// Usage: fires immediately, then ignores calls for 200ms
const onScroll = throttle(() => {
  console.log("Scroll position updated");
}, 200);
```
