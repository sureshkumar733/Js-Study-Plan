# Day 22 - Server State: SWR Caching, Deduplication & `staleTime`

> **Phase:** Phase 4: Server State, Forms, Testing & Security | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Understand why server state is fundamentally different from client state, and implement **caching, request deduplication, and stale-while-revalidate** in a custom `useQuery` hook.

## 2. Documentation to Read
- [Server State, Caching (SWR) & Optimistic UI](../07-DATA-FETCHING-FORMS-AND-TESTING/01-Server-State-TanStack-Query-And-Caching.md)

## 3. Hands-On React + TS Practice (`src/days/day-22/`)
1. Build a mini `useQuery<T>({ queryKey, queryFn, staleTime = 5000 })` backed by a module-level `Map`:
   - **Cache Hit (Fresh):** If `Date.now() - entry.updatedAt < staleTime`, return cached data with **0 network calls**.
   - **Stale-While-Revalidate:** If stale, return cached `data` immediately (`isFetching: true`) and update in the background.
   - **Deduplication:** Store in-flight `Promise`s in a `pendingMap`. Mount 3 components with the same `queryKey` simultaneously and verify `queryFn` only runs **once**.

## 4. Interview Practice Questions
1. What is the difference between `staleTime` and `gcTime` (formerly `cacheTime`) in TanStack Query?
2. How does request deduplication work when multiple components mount with the same query key?
3. Why shouldn't you put fetched API data into Redux/Context manually if you can use a server-state cache?

<details>
<summary>Quick Answers</summary>

1. `staleTime` controls when cached data is considered stale and triggers a background refetch. `gcTime` controls how long *inactive* (unmounted) cache entries remain in memory before deletion.
2. The query client stores the in-flight Promise by serialized key; subsequent callers attach `.then()` to the same Promise instead of firing a second `fetch`.
3. Manual Redux/Context lacks built-in deduplication, background revalidation, window-focus refetching, stale-while-revalidate, and garbage collection.
</details>
