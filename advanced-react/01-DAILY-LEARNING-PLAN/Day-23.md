# Day 23 - Optimistic UI Updates, Rollbacks & Infinite Scroll

> **Phase:** Phase 4: Server State, Forms, Testing & Security | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Deliver instant-feeling mutations with **Optimistic UI + automatic rollback** on failure, and implement **IntersectionObserver** infinite scrolling.

## 2. Documentation to Read
- [Server State, Caching (SWR) & Optimistic UI](../07-DATA-FETCHING-FORMS-AND-TESTING/01-Server-State-TanStack-Query-And-Caching.md)

## 3. Hands-On React + TS Practice (`src/days/day-23/`)
1. **Optimistic Like / Todo Toggle:**
   - Mock an API `toggleLike(id)` that takes 800ms and has a **"Simulate 50% Failure"** toggle.
   - Clicking Like updates the UI **immediately** (0ms), disables or tracks pending state, and **rolls back** to the exact previous snapshot + shows an error banner if the API rejects.
2. **Cursor-Based Infinite Scroll:**
   - Build a `useIntersectionObserver` hook attached to a bottom `<div ref={sentinelRef} />` that loads the next page of items automatically when scrolled into view (with `hasNextPage` and `isFetchingNextPage` guards).

## 4. Interview Practice Questions
1. What are the 3 steps of an optimistic update in TanStack Query (`onMutate`, `onError`, `onSettled`)?
2. Why is **cursor-based pagination** preferred over `offset/limit` for infinite feeds?
3. What bug occurs if you don't guard `IntersectionObserver` with `isFetchingNextPage`?

<details>
<summary>Quick Answers</summary>

1. `onMutate`: cancel outgoing refetches, snapshot previous cache, apply optimistic update. `onError`: roll back to snapshot. `onSettled`: invalidate query to sync true server state.
2. Offset pagination causes duplicate or skipped items when new items are inserted at the top of the feed while the user scrolls. Cursor pagination anchors to a stable ID/timestamp.
3. Rapidly scrolling or layout shifts can trigger multiple concurrent requests for the same next page.
</details>
