# Server State, Caching (SWR) & Optimistic UI

## 1. Server State vs Client State
| Aspect | Client State (Theme, Modal, Form) | Server State (Users, Orders, Feed) |
|--------|-----------------------------------|------------------------------------|
| Ownership | Local browser | Remote DB (shared, can go stale) |
| Needs Caching / Dedup? | No | Yes |
| Needs Background Refetch? | No | Yes (window focus, reconnect, staleTime) |

---

## 2. How TanStack Query / SWR Works Under the Hood
A production-grade query layer manages:
1. **Query Key Cache (`Map<string, CacheEntry>`):** Serialized key like `['user', id]`.
2. **Request Deduplication:** If 3 components mount simultaneously requesting `['user', 1]`, only **1 network request** fires; all 3 subscribe to the same in-flight Promise.
3. **`staleTime` vs `gcTime` (`cacheTime`):**
   - `staleTime`: How long cached data is considered fresh (no background refetch).
   - `gcTime`: How long unused inactive cache entries stay in memory before garbage collection.
4. **Stale-While-Revalidate:** Serve cached data immediately (`status: 'success'`) while fetching fresh data in the background (`isFetching: true`).

---

## 3. Optimistic UI Updates & Rollback
Update the UI **before** the server responds, and roll back cleanly if the mutation fails:
```tsx
// Conceptual Optimistic Mutation Flow
const previousTodos = cache.get('todos');
// 1. Snapshot & optimistically update
cache.set('todos', [...previousTodos, optimisticTodo]);

try {
  await api.createTodo(newTodo);
  // 2. Revalidate from server to sync real IDs/timestamps
  invalidate('todos');
} catch (err) {
  // 3. Rollback on error + notify user
  cache.set('todos', previousTodos);
  toast.error('Failed to save todo');
}
```
Always guard against **out-of-order concurrent mutations** (e.g., cancel outgoing refetches before optimistic update).
