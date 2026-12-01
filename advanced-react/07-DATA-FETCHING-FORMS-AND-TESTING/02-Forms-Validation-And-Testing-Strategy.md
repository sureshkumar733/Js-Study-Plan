# Forms, Validation & React Testing Strategy

## 1. Controlled vs Uncontrolled Forms at Scale
- **Controlled (Formik / React state):** Every keystroke triggers a React re-render of the form tree. Fine for small/medium forms; can lag on 50+ fields or rapid typing unless isolated.
- **Uncontrolled + Refs (React Hook Form):** Registers inputs via `ref`s and reads values on submit/blur, isolating re-renders only to subscribed fields (`useWatch`).
- **Schema Validation (Yup / Zod):** Centralize rules outside components and infer TypeScript types directly from the schema (`z.infer<typeof schema>`).

---

## 2. Testing React Apps (React Testing Library Philosophy)
> *"The more your tests resemble the way your software is used, the more confidence they can give you."*

### Query Priority (Accessibility-First)
1. `getByRole('button', { name: /submit/i })` (Best — tests semantics & a11y)
2. `getByLabelText(/email/i)`
3. `getByText(/welcome/i)`
4. `getByTestId(...)` (Last resort only)

### Rules for High-Signal Tests
- Use **`@testing-library/user-event`** (`const user = userEvent.setup(); await user.click(...)`) instead of `fireEvent`, because `userEvent` simulates full browser event sequences (focus, keydown, input, keyup).
- **Never test implementation details** (internal state names, hook call counts, CSS classes unless functional).
- **Async UI:** Use `findBy*` (built-in `waitFor`) for elements appearing after fetch, and `waitForElementToBeRemoved` for spinners.
- **Network Mocking:** Prefer **MSW (Mock Service Worker)** over mocking `global.fetch` so your actual fetch/abort/JSON parsing code runs during tests.
