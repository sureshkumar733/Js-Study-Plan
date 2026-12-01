# Day 13 - Selector-Based External Store (Zustand / RTK Mental Model)

> **Phase:** Phase 2: Advanced TypeScript & State Architecture | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Understand how Zustand and Redux Toolkit achieve **granular slice subscriptions** by building a tiny typed `createStore` with `useSyncExternalStore`.

## 2. Documentation to Read
- [State Machines, Reducers & Context Performance](../03-HOOKS-AND-STATE-ARCHITECTURE/02-State-Machines-Reducers-And-Context-Perf.md)
- [Concurrent React, Transitions, Suspense & External Stores](../02-REACT-INTERNALS-AND-CONCURRENCY/02-Concurrent-React-And-Transitions.md)

## 3. Hands-On React + TS Practice (`src/days/day-13/`)
1. Implement `createStore<T>(initialState: T)`:
   - Holds `state`, `listeners = new Set<() => void>()`, `getState()`, `setState(partial | updater)`, `subscribe(listener)`.
   - Export a `useStore<U>(selector: (state: T) => U): U` hook powered by `useSyncExternalStore(store.subscribe, () => selector(store.getState()))`.
2. Create a store `{ countA: number; countB: number }` and two sibling components:
   - `<WidgetA />` selects `s => s.countA`
   - `<WidgetB />` selects `s => s.countB`
3. Verify with render counters that updating `countA` **never** re-renders `<WidgetB />`!

## 4. Interview Practice Questions
1. How do Zustand and React-Redux avoid re-rendering components when unrelated store slices change?
2. What happens if your selector returns a new object `{ a: state.a, b: state.b }` on every call?
3. When would you choose Zustand over React Context?

<details>
<summary>Quick Answers</summary>

1. They run the `selector(state)` inside `useSyncExternalStore` (or a subscription listener) and compare the selected slice with `Object.is` (or shallow equality), only triggering a React re-render if the selected slice changed.
2. `Object.is(prevObj, nextObj)` is always `false` for new objects, causing extra renders (or an infinite loop in `useSyncExternalStore`). Fix with `useShallow` or separate primitive selectors.
3. When state is shared across distant trees, updated frequently, or mutated outside React (e.g., WebSocket handlers, API interceptors).
</details>
