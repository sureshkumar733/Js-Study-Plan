# Day 04 - HTTP Caching, Resilience & Offline-First

> **Phase:** Phase 2: State, Data & Networking | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Configure `Cache-Control` and `ETag` headers properly, prevent race conditions with `AbortController`, and design offline-first flows with Service Workers + IndexedDB.

## 2. Documentation to Read
- [HTTP, Browser & CDN Caching](../05-NETWORKING-AND-CACHING/01-HTTP-Browser-And-CDN-Caching.md)
- [Request Resilience, Service Workers & Offline](../05-NETWORKING-AND-CACHING/02-Request-Resilience-Service-Workers-And-Offline.md)

## 3. Hands-On Design Drill (30 mins)
Design the caching & offline strategy for a **Field-Worker Inspection App** (flaky mobile internet):
1. Choose `Cache-Control` headers for `index.html` vs `app.[hash].js`.
2. Diagram how an offline form submission is queued in `IndexedDB` and synced when online.

## 4. Interview Practice Questions
1. Why should `index.html` use `no-cache` while `app.[hash].js` uses `max-age=31536000, immutable`?
2. How does `stale-while-revalidate` improve perceived performance?
3. Why shouldn't you blindly retry a failed `POST /checkout` request?

<details>
<summary>Quick Answers</summary>

1. `index.html` must always revalidate via `ETag` so users get references to newly deployed hashed JS bundles; hashed JS files never change for a given hash so they can be cached forever.
2. It returns the cached response immediately (0ms wait) while fetching a fresh copy in the background for subsequent reads.
3. `POST` is not idempotent—retrying could double-charge the user unless an `Idempotency-Key` is enforced by the server.
</details>
