# Day 03 - `useEffect` Lifecycle, Stale Closures & Race Conditions

> **Phase:** Phase 1: React Internals & Concurrency | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Master `useEffect` as synchronization (not lifecycle), eliminate stale closures, and prevent out-of-order async race conditions.

## 2. Documentation to Read
- [Advanced Hooks: Effects, Refs & Imperative Handles](../03-HOOKS-AND-STATE-ARCHITECTURE/01-Advanced-Hooks-Refs-And-Effects.md)

## 3. Hands-On React + TS Practice (`src/days/day-03/`)
1. Build a **Search Race-Condition Simulator**:
   - Create a mock `searchApi(query: string, signal: AbortSignal): Promise<string[]>` with **random latency** (100ms–1500ms) so earlier requests can resolve *after* later ones.
   - First, observe the race condition without cleanup when typing `"react"` fast.
   - Fix it with `AbortController` + an `ignore` boolean flag in `useEffect` cleanup.
2. Build a **Stale Closure Timer**:
   - Implement a `useInterval(callback: () => void, delay: number | null)` hook that always calls the latest `callback` without resetting the interval on every render (store latest callback in a `useRef`).

## 4. Interview Practice Questions
1. Why does an empty dependency array `[]` cause stale closures?
2. Why isn't `ignore = true` alone enough if you can also pass `AbortController.signal`?
3. How do you keep a `setInterval` running smoothly while still reading the latest state?

<details>
<summary>Quick Answers</summary>

1. Each render creates a new closure. `[]` runs the effect only on mount, so it forever references the initial render's variables.
2. `ignore` prevents stale `setState`, while `AbortController` actually cancels the in-flight HTTP request, saving bandwidth and server work.
3. Either use functional state updates `setCount(c => c + 1)` or store the latest callback in a `useRef` updated via `useLayoutEffect`/`useEffect`.
</details>
