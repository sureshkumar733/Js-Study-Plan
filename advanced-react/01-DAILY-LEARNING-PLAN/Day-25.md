# Day 25 - Testing React Apps: RTL, Async UI & Custom Hooks

> **Phase:** Phase 4: Server State, Forms, Testing & Security | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Write resilient, accessibility-driven tests using **Vitest + React Testing Library + `userEvent`** without coupling tests to implementation details.

## 2. Documentation to Read
- [Forms, Validation & React Testing Strategy](../07-DATA-FETCHING-FORMS-AND-TESTING/02-Forms-Validation-And-Testing-Strategy.md)

## 3. Hands-On React + TS Practice (`src/days/day-25/`)
1. Set up Vitest + `@testing-library/react` + `@testing-library/user-event` in your practice project (if not already installed).
2. Write integration tests for **Day 15 `<Tabs />`**:
   - Query by `getByRole('tab', { name: ... })` and `getByRole('tabpanel')`.
   - Test clicking tabs and pressing `ArrowRight` / `ArrowLeft` with `userEvent.keyboard`.
3. Write async tests for **Day 23 Optimistic UI**:
   - Verify immediate optimistic update on click.
   - Mock a rejected API call and assert using `findByText` / `waitFor` that the UI rolls back and displays the error message.
4. Test a custom hook (`day-10` `useLocalStorage`) using `renderHook` + `act`.

## 4. Interview Practice Questions
1. Why prefer `getByRole` over `getByTestId`?
2. What is the difference between `getBy*`, `queryBy*`, and `findBy*`?
3. Why use `userEvent` instead of `fireEvent`?

<details>
<summary>Quick Answers</summary>

1. `getByRole` verifies that the element has proper semantic HTML/ARIA roles for screen readers and keyboard users.
2. `getBy*` throws if not found (sync); `queryBy*` returns `null` (use for asserting absence); `findBy*` returns a Promise that retries until found (async).
3. `userEvent` simulates full real-user interactions (pointer down, focus, keydown, input, change) rather than dispatching a single synthetic DOM event.
</details>
