# Day 08 - `ComponentPropsWithoutRef` & Discriminated Union Props

> **Phase:** Phase 2: Advanced TypeScript & State Architecture | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Design strict, self-documenting TypeScript component APIs that make invalid prop combinations **impossible to compile**.

## 2. Documentation to Read
- [Generic Components, Discriminated Unions & Polymorphism](../04-TYPESCRIPT-PATTERNS-FOR-REACT/01-Generic-Components-And-Polymorphism.md)

## 3. Hands-On React + TS Practice (`src/days/day-08/`)
1. Build `<ActionControl />` using `ComponentPropsWithoutRef` + a discriminated union:
   - If `kind="link"`, require `href: string` (extending `<a>` props) and forbid `onClick` / `type`.
   - If `kind="button"`, extend `<button>` props and forbid `href`.
2. Build `<Alert />` where:
   - `dismissible: true` **requires** `onDismiss: () => void`
   - `dismissible?: false` **forbids** `onDismiss`
3. Verify in a demo file that invalid usages produce TypeScript errors (comment them out with `@ts-expect-error` to prove the types work!).

## 4. Interview Practice Questions
1. Why prefer `ComponentPropsWithoutRef<'button'>` over `React.HTMLAttributes<HTMLButtonElement>`?
2. How do you make two props mutually exclusive in TypeScript?
3. What is the difference between `React.ReactNode` and `React.JSX.Element` for `children`?

<details>
<summary>Quick Answers</summary>

1. `HTMLAttributes` omits element-specific attributes like `disabled`, `type` on buttons, or `href` on anchors. `ComponentPropsWithoutRef<'button'>` includes all native button props.
2. Use a discriminated union where each branch marks the other branch's exclusive props as `prop?: never`.
3. `ReactNode` accepts strings, numbers, booleans, `null`, arrays, fragments, and elements. `JSX.Element` only accepts a single React element.
</details>
