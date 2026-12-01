# Day 17 - Headless UI Hooks, Prop Getters & Slots

> **Phase:** Phase 3: Component Design, Resilience & Perf | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Decouple **state, keyboard/ARIA behavior, and event composition** from visual markup using Headless UI hooks and the Prop Getter pattern.

## 2. Documentation to Read
- [Compound Components, Controllable State & Headless Hooks](../05-COMPONENT-DESIGN-AND-PATTERNS/01-Compound-Components-Render-Props-And-Slots.md)

## 3. Hands-On React + TS Practice (`src/days/day-17/`)
1. Build a `useDropdown<T>(options: T[])` headless hook returning:
   - `isOpen`, `selectedItem`, `highlightedIndex`
   - `getTriggerProps(userProps?)` — sets `aria-expanded`, `aria-haspopup`, toggles open, and **composes** `userProps.onClick`.
   - `getMenuProps(userProps?)` — sets `role="listbox"`.
   - `getItemProps(item, index, userProps?)` — sets `role="option"`, `aria-selected`, handles click & hover.
2. Render the **same** `useDropdown` hook with **two completely different UIs** (e.g., a minimal button menu and a styled card picker) to prove total separation of logic and presentation.

## 4. Interview Practice Questions
1. What is a "headless" component/hook in React (e.g., TanStack Table, Downshift)?
2. Why must prop getters compose `userProps.onClick` instead of overwriting it?
3. When would you choose a headless hook over a Compound Component?

<details>
<summary>Quick Answers</summary>

1. A hook or component that provides all state, accessibility (ARIA), and keyboard/event logic without rendering any DOM or CSS itself.
2. If a consumer passes `getTriggerProps({ onClick: trackAnalytics })`, spreading `...userProps` before or after without composing would drop either the consumer's analytics or the dropdown's toggle.
3. Headless hooks give maximum markup freedom (even React Native); Compound Components give a cleaner JSX API when standard HTML structure is expected.
</details>
