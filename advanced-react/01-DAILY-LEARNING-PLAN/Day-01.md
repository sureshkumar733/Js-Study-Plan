# Day 01 - Fiber Architecture, Reconciliation & Keys

> **Phase:** Phase 1: React Internals & Concurrency | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Understand how React's **Fiber** reconciler diffs trees in $O(n)$, why `key` identity controls state preservation, and how changing `key` can cleanly reset a component.

## 2. Documentation to Read
- [Fiber Architecture, Reconciliation & Render vs Commit](../02-REACT-INTERNALS-AND-CONCURRENCY/01-Fiber-Reconciliation-And-Render-Commit.md)

## 3. Hands-On React + TS Practice (`src/days/day-01/`)
1. Create a list of items (`{ id: string; label: string }[]`) where each row renders an **uncontrolled** `<input defaultValue="" />` and a local render counter (`useRef`).
2. Render two side-by-side lists:
   - **Left:** uses `key={index}`
   - **Right:** uses `key={item.id}`
3. Add an **"Add to Top"** and **"Reverse List"** button. Type text into the first row's input, then click **Add to Top** and observe the stale DOM input bug on the left vs correct behavior on the right.
4. Add a `<UserProfileForm key={selectedUserId} userId={selectedUserId} />` switcher that resets form state purely via `key` without `useEffect`.

## 4. Interview Practice Questions
1. Why did React replace the Stack Reconciler with Fiber?
2. What are `current` and `workInProgress` trees?
3. When is `key={index}` actually safe, and when does it cause bugs?

<details>
<summary>Quick Answers</summary>

1. Stack Reconciler was synchronous and recursive, blocking the main thread on large trees. Fiber uses an iterative linked-list tree (`child`, `sibling`, `return`) so React can pause, abort, or prioritize work.
2. `current` is the Fiber tree currently on screen; `workInProgress` is built off-screen during Render and swapped atomically in Commit.
3. Safe only for static lists that never reorder, filter, or insert/delete in the middle. Otherwise it pairs old state/DOM with the wrong item.
</details>
