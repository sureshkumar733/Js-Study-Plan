# Day 24 - Advanced Forms: Dynamic Arrays & Uncontrolled Perf

> **Phase:** Phase 4: Server State, Forms, Testing & Security | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Handle complex dynamic form arrays, cross-field validation, and high-performance uncontrolled inputs without keystroke lag.

## 2. Documentation to Read
- [Forms, Validation & React Testing Strategy](../07-DATA-FETCHING-FORMS-AND-TESTING/02-Forms-Validation-And-Testing-Strategy.md)

## 3. Hands-On React + TS Practice (`src/days/day-24/`)
1. Build a **Dynamic Invoice / Team Invite Form** (either with `react-hook-form` + `zod`, or pure React `FormData` + custom validation):
   - Fields: `projectName`, `password` + `confirmPassword` (cross-field match validation), and a **dynamic array** of `members: { email: string; role: 'admin' | 'member' }[]` with Add / Remove row buttons.
   - Use **stable `id` keys** (not array `index`!) for dynamic rows so removing row 0 doesn't corrupt row 1's input/error state.
   - Add a render counter on the form root to verify typing in an uncontrolled field doesn't re-render the entire form on every keystroke.

## 4. Interview Practice Questions
1. Why is React Hook Form faster than Formik/controlled state on large forms?
2. Why does using `key={index}` break dynamic form field arrays when you delete an item from the middle?
3. How do you validate "Confirm Password matches Password" in Yup or Zod?

<details>
<summary>Quick Answers</summary>

1. React Hook Form uses uncontrolled inputs via `ref`s, avoiding React state updates and full-tree re-renders on every keystroke.
2. Deleting index `0` shifts index `1` to `0`, so React reuses index `0`'s DOM input/state for the second item. Always use a unique `field.id`.
3. In Zod: `.refine((data) => data.password === data.confirmPassword, { path: ['confirmPassword'], message: '...' })`. In Yup: `Yup.ref('password')`.
</details>
