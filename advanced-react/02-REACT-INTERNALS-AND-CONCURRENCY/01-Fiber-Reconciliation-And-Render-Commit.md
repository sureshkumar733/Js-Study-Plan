# Fiber Architecture, Reconciliation & Render vs Commit

## 1. Why Fiber Exists
Before React 16 (Stack Reconciler), rendering was synchronous and recursive — once started, it could not be paused until the entire tree finished, causing dropped frames on large updates.

**Fiber** represents each React element as a mutable JS object (a unit of work) linked in a singly-linked tree (`child`, `sibling`, `return`). Because traversal is iterative rather than call-stack recursive, React can **pause, abort, prioritize, or reuse** work across frames.

### Double Buffering (`current` vs `workInProgress`)
- **`current` tree:** Represents what is currently on screen.
- **`workInProgress` (WIP) tree:** Built off-screen during the Render Phase.
- Once WIP finishes, React swaps the root pointer (`root.current = wip`) in a single atomic step during the **Commit Phase**.

---

## 2. Two Phases of a React Update

| Phase | Interruptible? | What Happens | Side Effects Allowed? |
|-------|---------------|--------------|----------------------|
| **Render Phase** | Yes (in Concurrent React) | Calls component functions, diffs elements, builds WIP Fiber tree & effect list | **No!** Must be pure. Can run multiple times or be discarded |
| **Commit Phase** | No (always synchronous) | Applies DOM mutations, updates `ref`s, runs `useLayoutEffect` synchronously, schedules `useEffect` | **Yes** |

> **Why StrictMode double-invokes in Dev:** React intentionally calls render functions, state updaters, and `useEffect` setup/cleanup twice in development to expose impure renders and missing effect cleanups.

---

## 3. Reconciliation & Keys
React diffs trees in $O(n)$ using two heuristics:
1. **Different element types** (`<div>` → `<span>`, or `<CompA />` → `<CompB />`) tear down the entire subtree and remount from scratch (destroying state and DOM nodes).
2. **`key` prop** identifies stable identity across renders in lists (or forces a full reset on a single component when `key` changes).

### Why `key={index}` Breaks
When items are inserted at the top, deleted, or reordered, `index` shifts:
- React matches old index `0` with new index `0`, **preserving stale uncontrolled DOM state** (like `<input>` values, checkboxes, or component local state) on the wrong item.
- **Rule:** Use a stable, unique ID from data (`item.id`). Use `index` *only* for static lists that never reorder, filter, or mutate.
- **Pro Pattern:** Changing `key={userId}` on `<ProfileForm key={userId} />` is the cleanest way to reset all internal state when switching users without a `useEffect`.

---

## 4. Automatic Batching (React 18+)
React 18+ batches all state updates—even inside `setTimeout`, `Promise.then`, and native event listeners—into a single re-render.
- Use `flushSync(() => setState(...))` only when you strictly need the DOM updated immediately (e.g., scrolling to a newly added item right before measuring).
