# Day 15 - Compound Components Pattern + Context

> **Phase:** Phase 3: Component Design, Resilience & Perf | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Design flexible, inversion-of-control UI APIs using the **Compound Components** pattern with implicit Context and keyboard accessibility.

## 2. Documentation to Read
- [Compound Components, Controllable State & Headless Hooks](../05-COMPONENT-DESIGN-AND-PATTERNS/01-Compound-Components-Render-Props-And-Slots.md)

## 3. Hands-On React + TS Practice (`src/days/day-15/`)
1. Build `<Tabs defaultValue="tab1">` with subcomponents:
   - `<Tabs.List>` (`role="tablist"`)
   - `<Tabs.Trigger value="...">` (`role="tab"`, `aria-selected`)
   - `<Tabs.Panel value="...">` (`role="tabpanel"`)
2. Attach static properties (`Tabs.List = TabsList`, etc.) with clean TypeScript types.
3. Guard `useTabsContext()` so rendering `<Tabs.Trigger>` outside `<Tabs>` throws a descriptive error.
4. Add **ArrowLeft / ArrowRight** keyboard navigation between triggers.

## 4. Interview Practice Questions
1. What problem do Compound Components solve compared to a single `<Tabs items={[...]} />` component?
2. Why use Context instead of `React.Children.map` + `React.cloneElement`?
3. How do you make `<Tabs>` work both controlled (`value` + `onValueChange`) and uncontrolled (`defaultValue`)?

<details>
<summary>Quick Answers</summary>

1. They avoid prop explosion (`renderTab`, `tabClassName`, `iconPosition`) and let consumers freely compose layout, wrappers, and custom elements between subcomponents.
2. `React.Children.map` only injects props into *direct* children—wrapping a `<Tabs.Trigger>` in a `<div>` breaks it. Context works at any nesting depth.
3. Use a `useControllableState` hook (which we'll build tomorrow on Day 16!).
</details>
