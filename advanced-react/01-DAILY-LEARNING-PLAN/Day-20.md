# Day 20 - Profiler, `React.memo`, `useMemo`/`useCallback` & Composition

> **Phase:** Phase 3: Component Design, Resilience & Perf | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Use the React DevTools Profiler to find real bottlenecks, fix them first with **component composition** (`children` / moving state down), and apply `React.memo` + `useCallback`/`useMemo` only where needed.

## 2. Documentation to Read
- [Profiling, Memoization & Re-render Control](../06-PERFORMANCE-AND-RENDERING/01-Profiling-Memoization-And-Re-render-Control.md)

## 3. Hands-On React + TS Practice (`src/days/day-20/`)
1. Build a deliberately slow dashboard with:
   - A fast-changing input/mouse-tracker state at the top
   - An `<ExpensiveChart />` (simulated 30ms synchronous loop) that re-renders on every keystroke
2. **Fix #1 (Composition — zero `memo`):** Move the input state into `<SearchHeader />` or pass `<ExpensiveChart />` as `children` to a wrapper. Profile and verify `<ExpensiveChart />` no longer re-renders!
3. **Fix #2 (`React.memo` + `useCallback`):** When `<ExpensiveChart onSelect={handleSelect} />` *must* be a sibling receiving a callback, wrap `<ExpensiveChart>` in `React.memo` and stabilize `handleSelect` with `useCallback`. Break it intentionally with an inline `style={{ color: 'red' }}` prop to see how inline objects defeat `React.memo`.

## 4. Interview Practice Questions
1. Why can wrapping every component in `React.memo` and every function in `useCallback` actually hurt or waste effort?
2. How does passing `<ExpensiveChild />` via `children` prevent it from re-rendering when the wrapper's state changes?
3. What does React Compiler change about manual `useMemo`/`useCallback`?

<details>
<summary>Quick Answers</summary>

1. It adds memory/comparison overhead on every render and makes code noisier, while often failing anyway if any prop is an inline object/array.
2. The `children` React element object is created in the *parent* component, so its reference is unchanged when the wrapper's local state updates—React bails out automatically.
3. React Compiler automatically memoizes components and values at compile time, reducing manual `useMemo`/`useCallback` boilerplate, though clean state colocation still matters.
</details>
