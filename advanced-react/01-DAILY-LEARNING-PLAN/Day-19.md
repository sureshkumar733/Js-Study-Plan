# Day 19 - Error Boundaries, Reset Keys & Async Error Bridging

> **Phase:** Phase 3: Component Design, Resilience & Perf | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Isolate runtime crashes with granular `<ErrorBoundary>` components, support automatic recovery via `resetKeys`, and bridge async/event errors into Error Boundaries.

## 2. Documentation to Read
- [Error Boundaries, Portals & Accessible Modals](../05-COMPONENT-DESIGN-AND-PATTERNS/02-Error-Boundaries-Portals-And-Resilience.md)

## 3. Hands-On React + TS Practice (`src/days/day-19/`)
1. Build a reusable `<ErrorBoundary fallback={(reset) => ...} resetKeys={[selectedTab]}>` class component.
2. Render a 2-widget dashboard:
   - Widget A has a **"Trigger Render Crash"** button (`throw new Error('Boom!')` during render).
   - Widget B continues working normally (isolated blast radius!).
   - Clicking **"Try Again"** (`reset()`) or changing `selectedTab` (`resetKeys`) recovers Widget A.
3. Build a `useAsyncError()` hook (`const throwError = useAsyncError()`) using `setState(() => { throw err; })` so an async `fetch` failure inside an effect/handler is caught by the nearest `<ErrorBoundary>`.

## 4. Interview Practice Questions
1. Why must Error Boundaries still be Class components (in React 18/19)?
2. Which 3 types of errors do Error Boundaries **not** catch?
3. How do you recover an Error Boundary when the user navigates or changes a selected ID?

<details>
<summary>Quick Answers</summary>

1. There is no hook equivalent for `getDerivedStateFromError` or `componentDidCatch` yet.
2. Event handler errors, asynchronous code (`setTimeout`, `Promise`), and errors thrown inside the Error Boundary itself (plus SSR).
3. Pass `resetKeys={[id]}` and reset `hasError: false` in `componentDidUpdate` when any `resetKey` changes.
</details>
