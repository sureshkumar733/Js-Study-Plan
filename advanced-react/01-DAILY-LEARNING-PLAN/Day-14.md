# Day 14 - Week 2 Review & Strict TS Refactoring Drill

> **Phase:** Phase 2: Advanced TypeScript & State Architecture | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Consolidate all Week 2 TypeScript and state architecture patterns by refactoring a messy, `any`-filled component into strict TypeScript + FSM.

## 2. Documentation to Read
- Review [WEAK-AREAS-TRACKER](../09-TRACKERS/WEAK-AREAS-TRACKER.md)
- Skim [04-TYPESCRIPT-PATTERNS-FOR-REACT](../04-TYPESCRIPT-PATTERNS-FOR-REACT/01-Generic-Components-And-Polymorphism.md)

## 3. Hands-On React + TS Practice (`src/days/day-14/`)
1. Write a deliberately messy `LegacyUserWidget.tsx` (or ask yourself to list 6 anti-patterns):
   - Uses `any` props, boolean soup (`loading`, `error`, `empty`), un-typed `fetch` cast with `as`, and bloated Context.
2. Refactor it in `RefactoredUserWidget.tsx`:
   - Zero `any` / zero unsafe `as` casts
   - `useReducer` FSM (`idle | loading | success | error`)
   - Runtime type predicate for API data
   - Generic `<SelectList<T> />` subcomponent for picking a user

## 4. Interview Practice Questions
1. How do you type a generic component's `ref` or `children` cleanly?
2. What's your checklist when reviewing a PR with `any` or `useEffect` boolean flags?
3. Explain the difference between `unknown` and `any` in React event/API handling.

<details>
<summary>Quick Answers</summary>

1. Use `ComponentPropsWithoutRef<E>` / `ReactNode`, and in React 19 pass `ref?: React.Ref<HTMLDivElement>` directly as a prop.
2. Replace `any` with generics or `unknown` + type guards; replace boolean flags (`isLoading && isError`) with a discriminated union FSM.
3. `any` disables type checking completely; `unknown` forces you to narrow the type (`typeof`, `in`, type predicate) before accessing properties.
</details>
