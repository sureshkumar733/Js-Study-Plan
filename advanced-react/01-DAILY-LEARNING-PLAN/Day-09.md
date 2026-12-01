# Day 09 - Generic Components & Polymorphic `as` Prop

> **Phase:** Phase 2: Advanced TypeScript & State Architecture | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Build type-safe generic UI components (`DataTable<T>`, `Select<T>`) and polymorphic components (`Text<E>`) with full autocomplete for native props.

## 2. Documentation to Read
- [Generic Components, Discriminated Unions & Polymorphism](../04-TYPESCRIPT-PATTERNS-FOR-REACT/01-Generic-Components-And-Polymorphism.md)

## 3. Hands-On React + TS Practice (`src/days/day-09/`)
1. Build a generic `<DataTable<T> />` component:
   - `rows: T[]` (constrained to `{ id: string | number }`)
   - `columns: Column<T>[]` where `key: keyof T` and `render?: (value: T[keyof T], row: T) => React.ReactNode`
   - `onRowClick?: (row: T) => void`
   - Render it twice in `day-09`: once for `User[]` and once for `Order[]`, verifying full type inference on `row` and `col.key`.
2. Build a polymorphic `<Text as="h1" | "p" | "a" | "label">` component where passing `as="a"` unlocks `href` with autocomplete, and passing `as="p"` errors on `href`.

## 4. Interview Practice Questions
1. Why do generic arrow functions in `.tsx` files need `<T,>`?
2. How does `Omit<ComponentPropsWithoutRef<E>, keyof OwnProps | 'as'>` prevent prop collisions in polymorphic components?
3. How do you constrain a generic component so `row.id` is always valid?

<details>
<summary>Quick Answers</summary>

1. Without the trailing comma (or `extends unknown`), the TSX parser interprets `<T>` as an opening JSX tag.
2. If both `OwnProps` and the underlying HTML element define a prop (like `size` or `color`), `Omit` removes the HTML version so `OwnProps` wins without intersection conflicts.
3. Add a constraint: `T extends { id: string | number }`.
</details>
