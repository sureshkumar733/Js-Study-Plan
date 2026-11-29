# 02 - Request Resilience, Service Workers & Offline-First

## 1. Handling Race Conditions & Request Resilience

### Race Conditions (`AbortController`)
If a user types `"re"` then `"react"`, the `"re"` response might arrive *after* `"react"` and overwrite the UI.
- **Fix 1:** Cancel in-flight request with `AbortController` when a new query starts.
- **Fix 2:** Track a monotonically increasing `requestId` and ignore stale responses (`if (id !== latestId) return;`).

### Request Deduplication & Retries
- **Deduplication:** If 3 components mount simultaneously and request `/api/user`, the data layer (SWR/React Query) shares 1 in-flight Promise.
- **Retries:** Only retry **idempotent** requests (`GET`, `PUT`, `DELETE`) on transient errors (`429`, `502`, `503`, `504`, network failure)—never blindly retry `POST /payment` without an `Idempotency-Key` header.
- **Exponential Backoff + Jitter:** `delay = min(cap, base * 2^attempt) + randomJitter`.

---

## 2. Service Workers & Offline-First Architecture

A **Service Worker** is a programmable network proxy running in a separate worker thread.

### Common Caching Strategies
1. **Cache-First (Cache Falling Back to Network):** Best for static hashed assets, fonts, app shell.
2. **Network-First (Network Falling Back to Cache):** Best for live feeds, user profiles where freshness matters.
3. **Stale-While-Revalidate (SWR):** Return cached response immediately for speed, fetch update in background for next time.

### Offline Mutations (Background Sync + IndexedDB)
1. User submits a message/action while `navigator.onLine === false` (or request fails).
2. Store the mutation payload in **IndexedDB** (`outbox` table) with a client-generated `clientMutationId` (for server idempotency).
3. Listen to `window.addEventListener('online', ...)` or Service Worker **Background Sync** (`sync` event) to flush the queue in order.
