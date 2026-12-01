# Day 11 - `useReducer` + Finite State Machines (FSM)

> **Phase:** Phase 2: Advanced TypeScript & State Architecture | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Replace tangled `isLoading`/`isError`/`step` booleans with an explicit **Finite State Machine** using `useReducer` and TypeScript discriminated unions.

## 2. Documentation to Read
- [State Machines, Reducers & Context Performance](../03-HOOKS-AND-STATE-ARCHITECTURE/02-State-Machines-Reducers-And-Context-Perf.md)

## 3. Hands-On React + TS Practice (`src/days/day-11/`)
1. Build a **Multi-Step Checkout / Payment Wizard** modeled as an FSM:
   - States: `'cart' | 'shipping' | 'submitting' | 'confirmed' | 'failed'` (each with only the data valid in that state!).
   - Actions: `NEXT`, `BACK`, `SUBMIT`, `SUCCEED`, `FAIL`, `RETRY`.
2. Enforce valid transitions inside `reducer(state, action)` (e.g., `SUBMIT` only works from `'shipping'`, `RETRY` only from `'failed'`), with a `never` exhaustiveness check.
3. Render the UI by `switch (state.status)` so TypeScript narrows `state.orderId` in `'confirmed'` and `state.error` in `'failed'` automatically.

## 4. Interview Practice Questions
1. Why is an FSM better than `const [isLoading, setIsLoading] = useState(false)` + `const [error, setError] = useState(null)`?
2. How does the `never` exhaustiveness check help in a `useReducer` switch?
3. Can `useReducer` prevent invalid transitions like submitting twice?

<details>
<summary>Quick Answers</summary>

1. Booleans allow impossible states (e.g., `isLoading: true` and `error: 'Failed'` simultaneously). A discriminated union makes impossible states unrepresentable.
2. If you add a new action to the union and forget to handle it in the reducer, TypeScript fails to compile on `const _: never = action`.
3. Yes—if `state.status === 'submitting'`, the reducer simply ignores `SUBMIT` actions and returns `state` unchanged.
</details>
