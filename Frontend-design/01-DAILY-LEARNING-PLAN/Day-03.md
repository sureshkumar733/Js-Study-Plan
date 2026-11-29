# Day 03 - State Modeling, Optimistic UI & Real-Time

> **Phase:** Phase 2: State, Data & Networking | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Design normalized client stores, separate Server/UI/URL state, implement Optimistic UI with rollbacks, and choose between Polling, SSE, and WebSockets.

## 2. Documentation to Read
- [State Modeling, Normalization & FSM](../04-STATE-AND-DATA-LAYER/01-State-Modeling-Normalization-And-FSM.md)
- [Optimistic UI, Pagination & Real-Time](../04-STATE-AND-DATA-LAYER/02-Optimistic-UI-Pagination-And-Real-Time.md)

## 3. Hands-On Design Drill (30 mins)
Given a nested API response of `Orders` → `Items` → `Product` + `Customer`:
1. Write a **normalized** TypeScript `Store` interface (`Record<string, ...>`).
2. Sketch the 4 steps of an optimistic "Cancel Order" mutation with rollback.

## 4. Interview Practice Questions
1. Why does Offset pagination break on live social feeds?
2. When is **SSE** a better choice than **WebSockets**?
3. What is **Jitter** in WebSocket exponential backoff, and why do we add it?

<details>
<summary>Quick Answers</summary>

1. Inserting new items at the top shifts row offsets, causing the next page request to return duplicate items. Cursor pagination is immune to this.
2. When updates are strictly server-to-client (notifications, live scores, AI token streaming)—SSE works over standard HTTP/2 and auto-reconnects natively.
3. Random delay added to backoff timers so thousands of disconnected clients don't all reconnect at the exact same millisecond (thundering herd).
</details>
