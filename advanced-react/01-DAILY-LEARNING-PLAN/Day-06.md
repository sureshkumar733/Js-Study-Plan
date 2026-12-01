# Day 06 - Concurrent React: `useTransition`, `useDeferredValue` & `Suspense`

> **Phase:** Phase 1: React Internals & Concurrency | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Keep typing and interactions 60fps during heavy renders using `useTransition`, `useDeferredValue`, and `Suspense`.

## 2. Documentation to Read
- [Concurrent React, Transitions, Suspense & External Stores](../02-REACT-INTERNALS-AND-CONCURRENCY/02-Concurrent-React-And-Transitions.md)

## 3. Hands-On React + TS Practice (`src/days/day-06/`)
1. Generate 10,000 items (`{ id: number; name: string; category: string }`).
2. Build a filterable list where typing in the search `<input>` feels **instantaneous**:
   - **Version A:** Use `useTransition` (`isPending` shows `"Updating..."` subtly without blocking typing).
   - **Version B:** Use `useDeferredValue(query)` + `React.memo` on `<HeavyList query={deferredQuery} />` (dim the list slightly while `query !== deferredQuery`).
3. Build a 3-tab view where one tab is `React.lazy` inside `<Suspense>`. Wrap tab switching in `startTransition` so the old tab stays visible instead of flashing a fallback spinner.

## 4. Interview Practice Questions
1. When should you use `useTransition` vs `useDeferredValue`?
2. How is `useTransition` different from `setTimeout` / debouncing?
3. Why does `useDeferredValue` often need `React.memo` on the child component?

<details>
<summary>Quick Answers</summary>

1. Use `useTransition` when you own the `setState` call. Use `useDeferredValue` when you receive a value from props or another hook and can't wrap the setter.
2. Debouncing delays execution by a fixed time (e.g., 300ms) even on fast devices. `useTransition` starts immediately in the background and yields to urgent input, adapting to the user's CPU.
3. During the urgent first pass, React re-renders the parent with the new `query` and old `deferredQuery`. Without `React.memo`, the heavy child would still re-render synchronously on the urgent pass.
</details>
