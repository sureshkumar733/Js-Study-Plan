# Day 10 - Custom Hooks Typing, `satisfies` & Runtime Guards

> **Phase:** Phase 2: Advanced TypeScript & State Architecture | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Type custom hooks cleanly, preserve literal types with `satisfies`, and validate untrusted JSON/storage data at runtime using type predicates.

## 2. Documentation to Read
- [Advanced Hook Typing, `satisfies` & Runtime Type Safety](../04-TYPESCRIPT-PATTERNS-FOR-REACT/02-Advanced-Hooks-Typing-And-Type-Safety.md)

## 3. Hands-On React + TS Practice (`src/days/day-10/`)
1. Build `useLocalStorage<T>(key: string, initialValue: T, guard: (val: unknown) => val is T)`:
   - Reads and `JSON.parse`s inside `try/catch`.
   - Uses the runtime type predicate `guard` so corrupted/outdated `localStorage` data safely falls back to `initialValue` instead of crashing the app.
   - Returns `[T, (next: T | ((prev: T) => T)) => void]` as a strict tuple.
2. Build a `STATUS_CONFIG` dictionary using `satisfies Record<Status, { label: string; color: string }>` and verify autocomplete on keys.

## 4. Interview Practice Questions
1. Why is `JSON.parse(str) as User` dangerous in TypeScript?
2. When should a custom hook return a tuple `[a, b]` vs an object `{ a, b }`?
3. What advantage does `satisfies` have over a `: Record<K, V>` type annotation?

<details>
<summary>Quick Answers</summary>

1. TypeScript types are erased at runtime. `as User` is a blind cast—if the API or `localStorage` shape changed, your app crashes at runtime.
2. Tuple for 2 values callers will rename (`useToggle`, `useLocalStorage`); object for 3+ values or optional destructuring (`useQuery`).
3. `satisfies` validates the shape while preserving the exact literal keys and narrow value types for autocomplete.
</details>
