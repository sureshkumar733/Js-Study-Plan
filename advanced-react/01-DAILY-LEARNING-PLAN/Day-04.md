# Day 04 - `useLayoutEffect`, `useInsertionEffect` & DOM Measurement

> **Phase:** Phase 1: React Internals & Concurrency | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Know the exact execution order of `useInsertionEffect`, `useLayoutEffect`, and `useEffect`, and use `useLayoutEffect` for flicker-free DOM measurements.

## 2. Documentation to Read
- [Advanced Hooks: Effects, Refs & Imperative Handles](../03-HOOKS-AND-STATE-ARCHITECTURE/01-Advanced-Hooks-Refs-And-Effects.md)

## 3. Hands-On React + TS Practice (`src/days/day-04/`)
1. Build a **Smart Tooltip / Popover** (`<Tooltip content="..." />`):
   - When hovered/focused, measure the trigger button's `getBoundingClientRect()` and the tooltip's own height.
   - If there isn't enough space above the trigger (`rect.top < tooltipHeight`), flip it below!
   - Toggle between `useEffect` (observe the 1-frame jump/flicker) and `useLayoutEffect` (completely flicker-free).
2. Log the exact execution order of: Render → `useInsertionEffect` → `useLayoutEffect` → `useEffect` (and their cleanups on unmount).

## 4. Interview Practice Questions
1. What is the difference between `useLayoutEffect` and `useEffect`?
2. Why shouldn't you use `useLayoutEffect` for data fetching?
3. What happens when `useLayoutEffect` is used during SSR?

<details>
<summary>Quick Answers</summary>

1. `useLayoutEffect` runs synchronously after DOM mutations but **before** browser paint; `useEffect` runs asynchronously **after** paint.
2. Because it blocks the browser from painting until it finishes, hurting INP/LCP.
3. React logs a warning because there is no DOM on the server. Guard with client-only rendering or `useEffect` when layout measurement isn't needed on initial SSR.
</details>
