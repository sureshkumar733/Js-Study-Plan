# Day 12 - Context Performance: Splitting & Avoiding Cascades

> **Phase:** Phase 2: Advanced TypeScript & State Architecture | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Diagnose Context-induced re-render cascades and fix them by splitting State/Dispatch contexts and memoizing provider values.

## 2. Documentation to Read
- [State Machines, Reducers & Context Performance](../03-HOOKS-AND-STATE-ARCHITECTURE/02-State-Machines-Reducers-And-Context-Perf.md)

## 3. Hands-On React + TS Practice (`src/days/day-12/`)
1. Build a small app with:
   - `<Header />` (displays `user.name`)
   - `<CounterDisplay />` (displays `count`)
   - `<IncrementButton />` (only calls `dispatch({ type: 'INC' })`)
   - Each component shows a live render count badge (`renders: N`).
2. **Step 1 (Broken):** Put `{ state, dispatch }` in a single `AppContext` without `useMemo`. Click Increment and watch `<Header />` and `<IncrementButton />` re-render unnecessarily.
3. **Step 2 (Fixed):** Split into `StateContext` and `DispatchContext` (plus separate `UserContext` if needed), and wrap `<IncrementButton />` with `React.memo`. Verify `<IncrementButton />` and `<Header />` stay at `renders: 1` when `count` increments!

## 4. Interview Practice Questions
1. Why does `dispatch` from `useReducer` not need to be in a `useMemo`?
2. If a component doesn't read `state.count` but calls `useContext(AppContext)`, does it still re-render when `count` changes?
3. When is Context *not* the right tool for state management?

<details>
<summary>Quick Answers</summary>

1. React guarantees `dispatch` has a stable identity across renders for the lifetime of the component.
2. Yes. Context triggers a re-render in *every* consumer whenever the provider's `value` reference changes, regardless of which properties the consumer reads.
3. For high-frequency updates (mouse position, typing, rapid ticks) or large stores where many unrelated components subscribe to different slices—use an external selector store instead.
</details>
