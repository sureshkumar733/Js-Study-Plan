# Concurrent React, Transitions, Suspense & External Stores

## 1. Urgent vs Non-Urgent Updates
Not all state updates have equal priority:
- **Urgent:** Typing in an input, clicking a button, hovering. Must feel instantaneous (< 16ms).
- **Non-urgent (Transitions):** Filtering 10,000 rows, switching tabs that render heavy charts, navigating routes.

### `useTransition`
Marks a state update as low-priority and interruptible:
```tsx
const [isPending, startTransition] = useTransition();

function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
  setQuery(e.target.value); // Urgent: updates input immediately
  startTransition(() => {
    setFilteredQuery(e.target.value); // Non-urgent: interruptible
  });
}
```
- If the user types again while React is rendering `filteredQuery`, React **abandons** the stale WIP tree and restarts with the latest input.
- `isPending` lets you show subtle inline feedback without hiding the current UI.

### `useDeferredValue`
Use when you **don't own** the state setter (e.g., a value comes from props):
```tsx
const deferredQuery = useDeferredValue(query);
const isStale = query !== deferredQuery;
```
- React first renders with the old `deferredQuery` (fast), then schedules a background re-render with the new `deferredQuery`.
- Combine with `React.memo` on the heavy child consuming `deferredQuery` so the fast pass skips re-rendering the heavy tree!

---

## 2. `Suspense` & `use()`
`Suspense` declaratively handles loading states for lazy code (`React.lazy`) and Suspense-enabled data fetching:
```tsx
<Suspense fallback={<Skeleton />}>
  <HeavyChart />
</Suspense>
```
- **Nested Suspense boundaries** prevent one slow widget from blocking the entire page.
- **Transition + Suspense:** Wrapping a tab switch in `startTransition` keeps the **old** tab visible (with `isPending`) instead of flashing the `<Skeleton />` fallback.
- **React 19 `use(promiseOrContext)`:** Can be called conditionally (unlike `useContext` or other hooks) to unwrap a Promise inside render (suspending until resolved) or read Context conditionally.

---

## 3. `useSyncExternalStore` & Tearing
In concurrent rendering, React can yield mid-render. If an external store (Redux, Zustand, `window.innerWidth`, `localStorage`) mutates during a yield, different components in the same render pass could read different versions of the store (**tearing**).

`useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?)` solves this:
```tsx
function useMediaQuery(query: string): boolean {
  const subscribe = useCallback(
    (onStoreChange: () => void) => {
      const mql = window.matchMedia(query);
      mql.addEventListener('change', onStoreChange);
      return () => mql.removeEventListener('change', onStoreChange);
    },
    [query]
  );

  const getSnapshot = () => window.matchMedia(query).matches;
  return useSyncExternalStore(subscribe, getSnapshot, () => false);
}
```
- **Critical rule:** `getSnapshot` must return a **cached/immutable** value (or primitive) if the store hasn't changed; returning a new `{}` every call causes an infinite loop!
