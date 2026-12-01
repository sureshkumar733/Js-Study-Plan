# Day 02 - Render vs Commit Phase, Batching & StrictMode

> **Phase:** Phase 1: React Internals & Concurrency | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Distinguish the **Render Phase** (pure, interruptible) from the **Commit Phase** (synchronous DOM mutations), and understand React 18+ automatic batching and `StrictMode`.

## 2. Documentation to Read
- [Fiber Architecture, Reconciliation & Render vs Commit](../02-REACT-INTERNALS-AND-CONCURRENCY/01-Fiber-Reconciliation-And-Render-Commit.md)

## 3. Hands-On React + TS Practice (`src/days/day-02/`)
1. Build a **Batching Lab**:
   - A button that triggers 3 `setState` calls inside a `setTimeout` and `fetch().then(...)`. Log render count to prove React 18 batches them into **1 render**.
   - Add a second button using `flushSync` from `react-dom` to force synchronous DOM updates and scroll to a newly appended chat message immediately.
2. Build a **StrictMode Purity Demo**:
   - Intentionally mutate a shared array during render (outside `useEffect`) and observe how `StrictMode` double-rendering in dev surfaces the bug (duplicate items). Then fix it to be pure.

## 4. Interview Practice Questions
1. Why must the Render Phase be pure with no side effects?
2. How does React 18+ batching differ from React 17?
3. When should you use `flushSync`?

<details>
<summary>Quick Answers</summary>

1. In Concurrent React, Render can be paused, restarted, or discarded. Side effects in render would run multiple times or leak for discarded trees.
2. React 17 only batched inside React event handlers. React 18+ batches all updates, including `setTimeout`, `Promise`, and native DOM listeners.
3. Rarely—only when you need to read updated DOM layout immediately after `setState` (e.g., `scrollIntoView` on a newly added element).
</details>
