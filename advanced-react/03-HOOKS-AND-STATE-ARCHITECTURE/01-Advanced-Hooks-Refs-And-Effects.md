# Advanced Hooks: Effects, Refs & Imperative Handles

## 1. `useEffect` Mental Model: Synchronization, Not Lifecycle
`useEffect` is for **synchronizing** a component with an external system (network, DOM API, WebSocket, timer)—not for "running code on mount" or deriving state.

### Stale Closures
Every render has its own closure over `props` and `state`. An effect with `[]` dependencies captures the **initial** render's values forever:
```tsx
// BUG: count is always 0 inside setInterval
useEffect(() => {
  const id = setInterval(() => setCount(count + 1), 1000);
  return () => clearInterval(id);
}, []);

// FIX: Functional updater removes dependency on count
useEffect(() => {
  const id = setInterval(() => setCount((c) => c + 1), 1000);
  return () => clearInterval(id);
}, []);
```

### Race Conditions in Async Effects
If `query` changes `"a"` → `"ab"`, and `"a"` resolves *after* `"ab"`, the UI shows stale results.
Always clean up using **`AbortController`** (for `fetch`) and/or a boolean `ignore` flag:
```tsx
useEffect(() => {
  const controller = new AbortController();
  let ignore = false;

  fetch(`/api/search?q=${encodeURIComponent(query)}`, { signal: controller.signal })
    .then((r) => r.json())
    .then((data) => {
      if (!ignore) setResults(data);
    })
    .catch((err) => {
      if (err.name !== 'AbortError') setError(err);
    });

  return () => {
    ignore = true;
    controller.abort();
  };
}, [query]);
```

---

## 2. `useEffect` vs `useLayoutEffect` vs `useInsertionEffect`

| Hook | Timing | Blocks Paint? | Use Case |
|------|--------|---------------|----------|
| `useInsertionEffect` | Before DOM mutations | Yes | CSS-in-JS libraries injecting `<style>` tags |
| `useLayoutEffect` | After DOM mutations, **before browser paint** | Yes | Measuring DOM (`getBoundingClientRect`), positioning tooltips/popovers without flicker |
| `useEffect` | After browser paint (asynchronous) | No | Data fetching, subscriptions, logging, timers |

---

## 3. `useRef`, `useImperativeHandle` & Callback Refs
- **`useRef`:** Mutable container `{ current }` that persists across renders without triggering re-renders. Use for DOM refs, timer IDs, previous values, or latest callback refs.
- **`useImperativeHandle`:** Exposes a **minimal, controlled API** to a parent instead of leaking the entire DOM node:
```tsx
export interface FocusableHandle {
  focus: () => void;
  clear: () => void;
}

const CustomInput = forwardRef<FocusableHandle, Props>((props, ref) => {
  const inputRef = useRef<HTMLInputElement>(null);

  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current?.focus(),
    clear: () => {
      if (inputRef.current) inputRef.current.value = '';
    },
  }), []);

  return <input ref={inputRef} {...props} />;
});
```
*(Note: In React 19, `ref` can be passed directly as a normal prop without `forwardRef`.)*

- **Callback Refs (`ref={(node) => ...}`):** Called when a DOM node mounts/unmounts (even conditionally!). Ideal for measuring an element as soon as it appears, or attaching `ResizeObserver` reliably.
