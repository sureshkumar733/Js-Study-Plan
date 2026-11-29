# 01 - State Modeling, Normalization & Finite State Machines

## 1. Three Categories of Frontend State

| Category | Examples | Where It Should Live |
|----------|----------|----------------------|
| **Server State** | User profile, posts, search results | Query cache (React Query / SWR / Apollo) with `staleTime`, deduplication, background refetch |
| **Client UI State** | Modal open/closed, selected tab, sidebar toggle | Local `useState` or lightweight global store (Zustand/Context) |
| **URL State** | Search query `?q=`, filters `?sort=asc`, page/cursor | URL Search Params (`URLSearchParams`) so links are shareable and Back/Forward works |

---

## 2. State Normalization

Avoid storing deeply nested API responses directly in state if entities are shared or updated in multiple places (e.g., a `User` appears in 10 `Posts` and a `Comment` list).

**Nested (Hard to update):**
```ts
posts: [{ id: 'p1', author: { id: 'u1', name: 'Alice' }, comments: [...] }]
```

**Normalized (O(1) lookup, single source of truth):**
```ts
interface NormalizedStore {
  users: Record<string, User>;       // { u1: { id: 'u1', name: 'Alice' } }
  posts: Record<string, Post>;       // { p1: { id: 'p1', authorId: 'u1', commentIds: ['c1'] } }
  comments: Record<string, Comment>; // { c1: { id: 'c1', text: '...' } }
  feedIds: string[];                 // ['p1', ...] preserves order
}
```
- **Why interviewers love this:** Updating Alice's name updates `users['u1']` once, and every post/comment referencing `'u1'` reflects it immediately without scanning arrays.

---

## 3. Finite State Machines (FSM)

Instead of boolean soup (`isLoading && !isError && isSuccess`), model async/UI flows as explicit states:
```ts
type RequestState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: string };
```
This makes **impossible states unrepresentable** (e.g., `isLoading: true` and `isError: true` at the same time).
