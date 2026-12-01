# Day 05 - `useRef`, `useImperativeHandle` & Callback Refs

> **Phase:** Phase 1: React Internals & Concurrency | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Use `useImperativeHandle` to expose minimal imperative APIs safely, and use **callback refs** to react to dynamic DOM mount/unmount.

## 2. Documentation to Read
- [Advanced Hooks: Effects, Refs & Imperative Handles](../03-HOOKS-AND-STATE-ARCHITECTURE/01-Advanced-Hooks-Refs-And-Effects.md)

## 3. Hands-On React + TS Practice (`src/days/day-05/`)
1. Build `<OtpOrSearchInput />` exposing a typed `InputHandle` (`{ focus: () => void; shake: () => void; clear: () => void }`) via `useImperativeHandle`.
   - Parent has buttons ("Focus", "Shake on Error", "Clear") that call those methods without accessing the raw `<input>` DOM node.
2. Build a **Callback Ref `ResizeObserver` Hook** (`useMeasure<T extends HTMLElement>()`):
   - Use a `useCallback((node: T | null) => { ... }, [])` callback ref instead of `useRef` + `useEffect`, so it works even when the measured element is conditionally toggled on/off!

## 4. Interview Practice Questions
1. Why does `useImperativeHandle` exist if you can just forward the DOM `ref` directly?
2. Why is a callback ref better than `useRef` + `useEffect` for conditional DOM nodes?
3. How did React 19 change `forwardRef`?

<details>
<summary>Quick Answers</summary>

1. Encapsulation: it prevents parents from calling arbitrary DOM methods or mutating styles, exposing only an intentional contract.
2. `useEffect` with `[]` won't re-run when a `ref.current` changes from `null` to a DOM node later (e.g., conditional render). A callback ref is invoked immediately whenever the node attaches or detaches.
3. React 19 passes `ref` as a regular prop to function components, making `forwardRef` unnecessary in new code.
</details>
