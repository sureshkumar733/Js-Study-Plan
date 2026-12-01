# Day 16 - Controlled vs Uncontrolled (`useControllableState`)

> **Phase:** Phase 3: Component Design, Resilience & Perf | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Build reusable UI primitives that seamlessly support **both controlled and uncontrolled** modes—just like Radix UI and MUI.

## 2. Documentation to Read
- [Compound Components, Controllable State & Headless Hooks](../05-COMPONENT-DESIGN-AND-PATTERNS/01-Compound-Components-Render-Props-And-Slots.md)

## 3. Hands-On React + TS Practice (`src/days/day-16/`)
1. Implement `useControllableState<T>({ value, defaultValue, onChange })`.
   - Bonus: Add a dev-mode warning if a component switches from uncontrolled (`value === undefined`) to controlled (`value !== undefined`) across renders.
2. Build `<Accordion>` (or `<ToggleSwitch>`) using `useControllableState`:
   - Render **Uncontrolled** instance: `<Accordion defaultOpenId="q1">...</Accordion>`
   - Render **Controlled** instance: `<Accordion openId={openId} onOpenChange={setOpenId}>...</Accordion>` with an external "Open Q2" button in the parent.

## 4. Interview Practice Questions
1. What is the difference between a controlled and an uncontrolled component?
2. Why does React warn when an `<input>` switches from `value={undefined}` to `value="abc"`?
3. How does `useControllableState` handle `onChange` in uncontrolled mode?

<details>
<summary>Quick Answers</summary>

1. Controlled: parent owns state via `value` + `onChange`. Uncontrolled: component owns internal state via `defaultValue` + optional `onChange` notification.
2. Switching `value` from `undefined` to a string changes it from uncontrolled to controlled mid-lifecycle, which can cause state loss or desync.
3. It updates its own internal `useState` *and* still calls `onChange?.(next)` so the parent can observe changes.
</details>
