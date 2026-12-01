# 3-Year React + TypeScript Interview Checklist & Mocks

## 1. What Interviewers Expect at 3 Years Experience
At 3 years, you are expected to go beyond *"how `useState` and `useEffect` work"* and demonstrate:
- **Mental Model of React:** Fiber, render vs commit, batching, concurrent transitions, why keys matter.
- **Bug & Race Condition Prevention:** Stale closures, `AbortController`, memory leaks, infinite `useEffect` loops.
- **TypeScript Fluency:** Generics, discriminated unions, `ComponentPropsWithoutRef`, polymorphic components, zero `any`.
- **Component Architecture:** Compound components, controllable state, headless hooks, Error Boundaries, Portals + focus traps.
- **Performance & Scale:** Profiling first, composition before `memo`, virtualization, code splitting, server-state caching.

---

## 2. Machine Coding Rubric (60-Minute Rounds)
When given a prompt (Typeahead, Data Grid, Kanban, Toast Manager):
1. **Minutes 0–5:** Clarify requirements & edge cases (keyboard nav, empty/error states, caching, debounce).
2. **Minutes 5–15:** Define TypeScript interfaces + state shape (FSM or normalized).
3. **Minutes 15–45:** Build core working flow cleanly (small focused components + custom hook for logic).
4. **Minutes 45–55:** Add polish: `AbortController`, keyboard navigation (`ArrowDown`/`Enter`/`Escape`), ARIA attributes.
5. **Minutes 55–60:** Walk through tradeoffs and what you'd add for production (tests, virtualization, error boundaries).

---

## 3. Top Debugging Scenarios to Practice
1. *"Clicking increment 3 times in a row only increments by 1"* → Batching + non-functional `setCount(count + 1)`.
2. *"Typing fast in search shows results from an older query"* → Missing `AbortController` / `ignore` cleanup in `useEffect`.
3. *"Switching users keeps the previous user's typed input in the form"* → Missing `key={userId}` or state reset.
4. *"Context update lags the whole app"* → Unsplit state/dispatch context or un-memoized `value={{ ... }}`.
5. *"Modal click closes the modal even when clicking inside the dialog"* → Portal event bubbling through React tree; needs `e.stopPropagation()`.
