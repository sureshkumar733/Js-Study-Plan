# 00 - Master Advanced React + TypeScript Roadmap (30 Days)

Your central navigation hub for mastering advanced React 18/19 and TypeScript patterns expected of a **3-year experienced frontend developer**.

## Overview & Schedule

- **Total Duration:** 30 Days (4-Week + 2-Day Capstone Sprint)
- **Daily Target:** 1.5–2 hours/day (Concept Reading + `day-XX` Practice Build + Interview Q&A)
- **Practice Setup:** A single Vite React + TypeScript project with `src/days/day-01/` through `src/days/day-30/`

## Phase-Wise Distribution

| Phase | Days | Focus |
|-------|------|-------|
| Phase 1: React Internals & Concurrency | Days 1–7 | Fiber, Reconciliation, Keys, Render/Commit, `useEffect` Race Conditions, `useLayoutEffect`, `useImperativeHandle`, `useTransition`, `Suspense`, `useSyncExternalStore` |
| Phase 2: Advanced TypeScript & State Architecture | Days 8–14 | Discriminated Union Props, Generics, Polymorphic `as`, Hook Typing, `useReducer` FSM, Context Splitting, Selector Stores |
| Phase 3: Component Design, Resilience & Perf | Days 15–21 | Compound Components, Controllable State, Headless Hooks, Portals/Focus Traps, Error Boundaries, Profiler/Memoization, Virtualization |
| Phase 4: Server State, Forms, Testing & Security | Days 22–26 | Custom SWR/Query Cache, Optimistic UI & Rollbacks, Dynamic Forms, React Testing Library, XSS/Auth Guards |
| Phase 5: Machine Coding & Final Mock | Days 27–30 | Timed 60-Min Machine Coding Builds (Typeahead, Virtual Data Grid, Toast/Undo-Redo) & Final Assessment |

## Master 30-Day Plan

| Day | Phase | Topics | Documentation | Practice Folder (`day-XX`) | Status |
|-----|-------|--------|---------------|----------------------------|--------|
| [Day 01](01-DAILY-LEARNING-PLAN/Day-01.md) | Phase 1 | Fiber Architecture, Reconciliation & Keys | [Fiber & Reconciliation](02-REACT-INTERNALS-AND-CONCURRENCY/01-Fiber-Reconciliation-And-Render-Commit.md) | `day-01`: Index-key bug demo + render counter | [ ] |
| [Day 02](01-DAILY-LEARNING-PLAN/Day-02.md) | Phase 1 | Render vs Commit Phase, Batching & StrictMode | [Fiber & Reconciliation](02-REACT-INTERNALS-AND-CONCURRENCY/01-Fiber-Reconciliation-And-Render-Commit.md) | `day-02`: Pure vs impure render + async batching demo | [ ] |
| [Day 03](01-DAILY-LEARNING-PLAN/Day-03.md) | Phase 1 | `useEffect` Lifecycle, Stale Closures & Race Conditions | [Advanced Hooks & Effects](03-HOOKS-AND-STATE-ARCHITECTURE/01-Advanced-Hooks-Refs-And-Effects.md) | `day-03`: Search-as-you-type with `AbortController` | [ ] |
| [Day 04](01-DAILY-LEARNING-PLAN/Day-04.md) | Phase 1 | `useLayoutEffect`, `useInsertionEffect` & DOM Measurement | [Advanced Hooks & Effects](03-HOOKS-AND-STATE-ARCHITECTURE/01-Advanced-Hooks-Refs-And-Effects.md) | `day-04`: Flicker-free positioned Tooltip/Popover | [ ] |
| [Day 05](01-DAILY-LEARNING-PLAN/Day-05.md) | Phase 1 | `useRef`, `useImperativeHandle` & Callback Refs | [Advanced Hooks & Effects](03-HOOKS-AND-STATE-ARCHITECTURE/01-Advanced-Hooks-Refs-And-Effects.md) | `day-05`: Imperative `FocusableInput` + callback ref measurer | [ ] |
| [Day 06](01-DAILY-LEARNING-PLAN/Day-06.md) | Phase 1 | Concurrent React: `useTransition`, `useDeferredValue`, `Suspense` | [Concurrent React](02-REACT-INTERNALS-AND-CONCURRENCY/02-Concurrent-React-And-Transitions.md) | `day-06`: 10,000-row responsive filterable list | [ ] |
| [Day 07](01-DAILY-LEARNING-PLAN/Day-07.md) | Phase 1 | Week 1 Review & `useSyncExternalStore` | [Concurrent React](02-REACT-INTERNALS-AND-CONCURRENCY/02-Concurrent-React-And-Transitions.md) | `day-07`: External `localStorage` + `matchMedia` store | [ ] |
| [Day 08](01-DAILY-LEARNING-PLAN/Day-08.md) | Phase 2 | `ComponentPropsWithoutRef` & Discriminated Union Props | [Generics & Polymorphism](04-TYPESCRIPT-PATTERNS-FOR-REACT/01-Generic-Components-And-Polymorphism.md) | `day-08`: Strict polymorphic-variant `ActionButton` & `Alert` | [ ] |
| [Day 09](01-DAILY-LEARNING-PLAN/Day-09.md) | Phase 2 | Generic Components & Polymorphic `as` Prop | [Generics & Polymorphism](04-TYPESCRIPT-PATTERNS-FOR-REACT/01-Generic-Components-And-Polymorphism.md) | `day-09`: Generic `DataTable<T>` + `Text<E>` | [ ] |
| [Day 10](01-DAILY-LEARNING-PLAN/Day-10.md) | Phase 2 | Custom Hooks Typing, `satisfies` & Runtime Guards | [Advanced Hooks Typing](04-TYPESCRIPT-PATTERNS-FOR-REACT/02-Advanced-Hooks-Typing-And-Type-Safety.md) | `day-10`: Type-safe `useLocalStorage<T>` + `useFetch<T>` | [ ] |
| [Day 11](01-DAILY-LEARNING-PLAN/Day-11.md) | Phase 2 | `useReducer` + Finite State Machines (FSM) | [State Machines & Context](03-HOOKS-AND-STATE-ARCHITECTURE/02-State-Machines-Reducers-And-Context-Perf.md) | `day-11`: Multi-step Checkout / Async Fetch FSM | [ ] |
| [Day 12](01-DAILY-LEARNING-PLAN/Day-12.md) | Phase 2 | Context Performance: Splitting & Avoiding Cascades | [State Machines & Context](03-HOOKS-AND-STATE-ARCHITECTURE/02-State-Machines-Reducers-And-Context-Perf.md) | `day-12`: Split State/Dispatch Contexts + render check | [ ] |
| [Day 13](01-DAILY-LEARNING-PLAN/Day-13.md) | Phase 2 | Selector-Based External Store (Zustand/RTK Mental Model) | [State Machines & Context](03-HOOKS-AND-STATE-ARCHITECTURE/02-State-Machines-Reducers-And-Context-Perf.md) | `day-13`: Mini `createStore` with `useSyncExternalStore` | [ ] |
| [Day 14](01-DAILY-LEARNING-PLAN/Day-14.md) | Phase 2 | Week 2 Review & Strict TS Refactoring Drill | [WEAK-AREAS-TRACKER](09-TRACKERS/WEAK-AREAS-TRACKER.md) | `day-14`: Refactor `any`-heavy widget into strict TS + FSM | [ ] |
| [Day 15](01-DAILY-LEARNING-PLAN/Day-15.md) | Phase 3 | Compound Components Pattern + Context | [Compound Components & Slots](05-COMPONENT-DESIGN-AND-PATTERNS/01-Compound-Components-Render-Props-And-Slots.md) | `day-15`: `<Tabs>` compound component with keyboard nav | [ ] |
| [Day 16](01-DAILY-LEARNING-PLAN/Day-16.md) | Phase 3 | Controlled vs Uncontrolled (`useControllableState`) | [Compound Components & Slots](05-COMPONENT-DESIGN-AND-PATTERNS/01-Compound-Components-Render-Props-And-Slots.md) | `day-16`: Dual-mode `<Toggle>` / `<Accordion>` | [ ] |
| [Day 17](01-DAILY-LEARNING-PLAN/Day-17.md) | Phase 3 | Headless UI Hooks, Prop Getters & Slots | [Compound Components & Slots](05-COMPONENT-DESIGN-AND-PATTERNS/01-Compound-Components-Render-Props-And-Slots.md) | `day-17`: `useDropdown` headless hook + prop getters | [ ] |
| [Day 18](01-DAILY-LEARNING-PLAN/Day-18.md) | Phase 3 | Portals, Focus Traps & Accessible Modals | [Error Boundaries & Portals](05-COMPONENT-DESIGN-AND-PATTERNS/02-Error-Boundaries-Portals-And-Resilience.md) | `day-18`: Accessible `<Modal>` with `createPortal` + focus trap | [ ] |
| [Day 19](01-DAILY-LEARNING-PLAN/Day-19.md) | Phase 3 | Error Boundaries, Reset Keys & Async Error Bridging | [Error Boundaries & Portals](05-COMPONENT-DESIGN-AND-PATTERNS/02-Error-Boundaries-Portals-And-Resilience.md) | `day-19`: `<ErrorBoundary>` with `resetKeys` + async error hook | [ ] |
| [Day 20](01-DAILY-LEARNING-PLAN/Day-20.md) | Phase 3 | Profiler, `React.memo`, `useMemo`/`useCallback` & Composition | [Profiling & Memoization](06-PERFORMANCE-AND-RENDERING/01-Profiling-Memoization-And-Re-render-Control.md) | `day-20`: Optimize slow dashboard (children composition vs memo) | [ ] |
| [Day 21](01-DAILY-LEARNING-PLAN/Day-21.md) | Phase 3 | `React.lazy`, List Virtualization & Memory Leaks | [Splitting & Virtualization](06-PERFORMANCE-AND-RENDERING/02-Code-Splitting-Virtualization-And-Web-Vitals.md) | `day-21`: Virtualized 50k-row list + lazy-loaded tab | [ ] |
| [Day 22](01-DAILY-LEARNING-PLAN/Day-22.md) | Phase 4 | Server State: SWR Caching, Deduplication & `staleTime` | [Server State & Caching](07-DATA-FETCHING-FORMS-AND-TESTING/01-Server-State-TanStack-Query-And-Caching.md) | `day-22`: Custom `useQuery` hook with in-memory cache | [ ] |
| [Day 23](01-DAILY-LEARNING-PLAN/Day-23.md) | Phase 4 | Optimistic UI Updates, Rollbacks & Infinite Scroll | [Server State & Caching](07-DATA-FETCHING-FORMS-AND-TESTING/01-Server-State-TanStack-Query-And-Caching.md) | `day-23`: Optimistic Todo/Like list with failure rollback | [ ] |
| [Day 24](01-DAILY-LEARNING-PLAN/Day-24.md) | Phase 4 | Advanced Forms: Dynamic Arrays & Uncontrolled Perf | [Forms & Testing](07-DATA-FETCHING-FORMS-AND-TESTING/02-Forms-Validation-And-Testing-Strategy.md) | `day-24`: Multi-field dynamic form with schema validation | [ ] |
| [Day 25](01-DAILY-LEARNING-PLAN/Day-25.md) | Phase 4 | Testing: React Testing Library, Async UI & Hooks | [Forms & Testing](07-DATA-FETCHING-FORMS-AND-TESTING/02-Forms-Validation-And-Testing-Strategy.md) | `day-25`: Unit + integration tests for `day-15` & `day-23` | [ ] |
| [Day 26](01-DAILY-LEARNING-PLAN/Day-26.md) | Phase 4 | Security (XSS), Auth Token Refresh Queue & Route Guards | [Interview Checklist](08-CAPSTONE-AND-INTERVIEW-PREP/01-3-Year-React-Interview-Checklist-And-Mocks.md) | `day-26`: Protected route + queued 401 refresh simulator | [ ] |
| [Day 27](01-DAILY-LEARNING-PLAN/Day-27.md) | Phase 5 | Machine Coding #1: Typeahead Autocomplete | [Interview Checklist](08-CAPSTONE-AND-INTERVIEW-PREP/01-3-Year-React-Interview-Checklist-And-Mocks.md) | `day-27`: 60-min timed build (debounce + cache + ARIA) | [ ] |
| [Day 28](01-DAILY-LEARNING-PLAN/Day-28.md) | Phase 5 | Machine Coding #2: Virtualized Sortable/Filterable Grid | [Interview Checklist](08-CAPSTONE-AND-INTERVIEW-PREP/01-3-Year-React-Interview-Checklist-And-Mocks.md) | `day-28`: 60-min timed build (generic + virtual + sort) | [ ] |
| [Day 29](01-DAILY-LEARNING-PLAN/Day-29.md) | Phase 5 | Machine Coding #3: Toast Manager & Undo/Redo Stack | [Interview Checklist](08-CAPSTONE-AND-INTERVIEW-PREP/01-3-Year-React-Interview-Checklist-And-Mocks.md) | `day-29`: 60-min timed build (pub-sub portal + history FSM) | [ ] |
| [Day 30](01-DAILY-LEARNING-PLAN/Day-30.md) | Phase 5 | Final Mock Interview & Weak Areas Remediation | [WEAK-AREAS-TRACKER](09-TRACKERS/WEAK-AREAS-TRACKER.md) | `day-30`: Timed debugging + architecture & live code review | [ ] |

## 3-Year Developer Readiness Criteria (Day 30)

You are ready for mid/senior React + TypeScript roles when you can:
1. Explain **Fiber, reconciliation, render vs commit phases, and concurrent transitions** accurately without hand-waving.
2. Eliminate **race conditions, stale closures, and unnecessary re-renders** using clean patterns (`AbortController`, composition, split contexts, `useSyncExternalStore`).
3. Author **strict, reusable TypeScript components** using generics, discriminated unions, polymorphic `as` props, and type-safe hooks with zero `any`.
4. Build **accessible, resilient UI primitives** (Compound Components, Portals with focus traps, Error Boundaries, Optimistic UI) under 60-minute machine-coding pressure.
