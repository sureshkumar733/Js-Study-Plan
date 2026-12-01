# Advanced React + TypeScript 30-Day Mastery System

A structured 1-month (30-day) learning and hands-on coding system covering every advanced React and TypeScript concept expected of a **3+ year experienced React developer**.

## Navigation

- **Master Roadmap:** [00-MASTER-ROADMAP.md](00-MASTER-ROADMAP.md)
- **Daily Learning Plan (30 Days):** [01-DAILY-LEARNING-PLAN/Day-01.md](01-DAILY-LEARNING-PLAN/Day-01.md)
- **Progress Tracker:** [09-TRACKERS/PROGRESS-TRACKER.md](09-TRACKERS/PROGRESS-TRACKER.md)
- **Weak Areas Tracker:** [09-TRACKERS/WEAK-AREAS-TRACKER.md](09-TRACKERS/WEAK-AREAS-TRACKER.md)

### Topic-Wise Documentation Folders

- [02-REACT-INTERNALS-AND-CONCURRENCY](02-REACT-INTERNALS-AND-CONCURRENCY/01-Fiber-Reconciliation-And-Render-Commit.md) — Fiber Architecture, Reconciliation, Keys, Render vs Commit, Batching, `useTransition`, `useDeferredValue`, `Suspense`, `useSyncExternalStore`
- [03-HOOKS-AND-STATE-ARCHITECTURE](03-HOOKS-AND-STATE-ARCHITECTURE/01-Advanced-Hooks-Refs-And-Effects.md) — Effect Lifecycle, Race Conditions, `useLayoutEffect`, `useImperativeHandle`, `useReducer` FSM, Context Splitting & Selectors
- [04-TYPESCRIPT-PATTERNS-FOR-REACT](04-TYPESCRIPT-PATTERNS-FOR-REACT/01-Generic-Components-And-Polymorphism.md) — `ComponentPropsWithoutRef`, Discriminated Union Props, Generics, Polymorphic `as` Prop, Hook Typing, `satisfies`, Type Predicates
- [05-COMPONENT-DESIGN-AND-PATTERNS](05-COMPONENT-DESIGN-AND-PATTERNS/01-Compound-Components-Render-Props-And-Slots.md) — Compound Components, `useControllableState`, Headless Hooks & Prop Getters, Portals, Focus Traps, Error Boundaries
- [06-PERFORMANCE-AND-RENDERING](06-PERFORMANCE-AND-RENDERING/01-Profiling-Memoization-And-Re-render-Control.md) — React DevTools Profiler, `React.memo`, `useMemo`/`useCallback`, Composition Optimization, `React.lazy`, Virtualization, Memory Leaks
- [07-DATA-FETCHING-FORMS-AND-TESTING](07-DATA-FETCHING-FORMS-AND-TESTING/01-Server-State-TanStack-Query-And-Caching.md) — Server State & SWR Caching, Optimistic UI & Rollbacks, Infinite Pagination, Forms & Validation, React Testing Library
- [08-CAPSTONE-AND-INTERVIEW-PREP](08-CAPSTONE-AND-INTERVIEW-PREP/01-3-Year-React-Interview-Checklist-And-Mocks.md) — Machine Coding Rubrics, Debugging Scenarios & Senior/Mid-Level Interview Q&A

## How to Use With Your React + TypeScript Practice Project

1. **Create your base React + TS project** (e.g. `npm create vite@latest react-practice -- --template react-ts`).
2. **Create a folder per day** inside `src/days/`:
   ```text
   src/
   ├── days/
   │   ├── day-01/
   │   ├── day-02/
   │   └── ...
   └── App.tsx   # Simple router/switcher to mount today's day-XX component
   ```
3. **Follow the daily loop (1.5–2 hours/day):**
   - **30 mins:** Read the linked topic doc(s) for the day.
   - **45–60 mins:** Build the `day-XX` hands-on task in your React + TS project without copy-pasting.
   - **15 mins:** Answer the interview questions out loud, then check the Quick Answers.
4. **Update your trackers:** Log completed days in [09-TRACKERS/PROGRESS-TRACKER.md](09-TRACKERS/PROGRESS-TRACKER.md) and gaps in [09-TRACKERS/WEAK-AREAS-TRACKER.md](09-TRACKERS/WEAK-AREAS-TRACKER.md).
