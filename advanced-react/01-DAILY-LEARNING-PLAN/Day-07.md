# Day 07 - Week 1 Review & `useSyncExternalStore`

> **Phase:** Phase 1: React Internals & Concurrency | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Consolidate Week 1 internals and master `useSyncExternalStore` to subscribe safely to browser/external state without concurrent **tearing**.

## 2. Documentation to Read
- [Concurrent React, Transitions, Suspense & External Stores](../02-REACT-INTERNALS-AND-CONCURRENCY/02-Concurrent-React-And-Transitions.md)
- Review any Week 1 notes in [WEAK-AREAS-TRACKER](../09-TRACKERS/WEAK-AREAS-TRACKER.md)

## 3. Hands-On React + TS Practice (`src/days/day-07/`)
1. Build `useMediaQuery(query: string): boolean` using `useSyncExternalStore`.
2. Build `useOnlineStatus(): boolean` using `useSyncExternalStore` (`navigator.onLine`, `online`/`offline` events).
3. Build a cross-tab `useSyncedStorage(key: string)` hook using `useSyncExternalStore` listening to both the `'storage'` event and a custom event for same-tab updates.
4. Ensure `getSnapshot` returns a primitive or memoized reference (no infinite loops!).

## 4. Interview Practice Questions
1. What is "tearing" in Concurrent React?
2. Why does `useSyncExternalStore` throw an infinite loop if `getSnapshot` returns a fresh object `{}` on every call?
3. What is the third argument (`getServerSnapshot`) used for?

<details>
<summary>Quick Answers</summary>

1. Tearing happens when an external store mutates while React yields mid-render, causing two components in the same render pass to display different versions of the same state.
2. React compares snapshots with `Object.is`. A new object reference every call makes React think the store changed during render, triggering an immediate re-render loop.
3. Provides the initial snapshot during SSR and hydration so client hydration matches server HTML without mismatch errors.
</details>
