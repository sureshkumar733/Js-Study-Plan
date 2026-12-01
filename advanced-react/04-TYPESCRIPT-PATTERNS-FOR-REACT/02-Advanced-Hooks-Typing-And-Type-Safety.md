# Advanced Hook Typing, `satisfies` & Runtime Type Safety

## 1. Custom Hook Return Types (`as const` vs Explicit Tuple)
When returning a tuple like `[value, setValue]`, TypeScript infers a widened union array `(T | Dispatch<T>)[]` unless you use `as const` or an explicit tuple type:
```tsx
export function useToggle(initial = false): [boolean, () => void] {
  const [on, setOn] = useState(initial);
  const toggle = useCallback(() => setOn((v) => !v), []);
  return [on, toggle];
}
```
- **Rule of thumb:** Return a **tuple** for 2-element hooks whose names callers will rename (`useToggle`, `useLocalStorage`). Return an **object** for 3+ values (`{ data, error, isLoading, refetch }`).

---

## 2. `satisfies` Operator for Configs & Dictionaries
`satisfies` validates that an object conforms to a type **without widening away literal keys**:
```tsx
type BadgeVariant = 'success' | 'warning' | 'error';

const VARIANT_CLASSES = {
  success: 'bg-green-100 text-green-800',
  warning: 'bg-yellow-100 text-yellow-800',
  error: 'bg-red-100 text-red-800',
} satisfies Record<BadgeVariant, string>;
```

---

## 3. Type Predicates & Runtime Validation
TypeScript types disappear at runtime. Never trust `res.json() as User` blindly for external APIs or `localStorage`.
```tsx
function isUser(data: unknown): data is User {
  return (
    typeof data === 'object' &&
    data !== null &&
    'id' in data &&
    typeof (data as User).id === 'string'
  );
}
```
In production, pair **Zod** (or Valibot/Yup) with `z.infer<typeof UserSchema>` so runtime validation and compile-time types share a single source of truth.

---

## 4. Strict Event & Ref Typing
- Change event: `React.ChangeEvent<HTMLInputElement | HTMLSelectElement>`
- Form submit: `React.FormEvent<HTMLFormElement>`
- Keyboard nav: `React.KeyboardEvent<HTMLElement>`
- DOM Ref: `useRef<HTMLInputElement>(null)` (read-only `.current` for JSX `ref`s) vs Mutable Ref: `useRef<number | null>(null)` (for timer IDs).
