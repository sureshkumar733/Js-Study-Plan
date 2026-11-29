# 02 - Optimistic UI, Pagination & Real-Time Protocols

## 1. Optimistic UI Updates & Rollback

Update the UI immediately on user action (e.g., liking a post, sending a chat message), then reconcile with the server:
1. Snapshot previous state (`prevPost`).
2. Apply optimistic update (`liked: true, count: count + 1`, or temp message with `status: 'sending'`).
3. Send API request.
4. **On success:** Replace temp ID/data with server response.
5. **On failure:** Rollback to `prevPost` and show a retry/toast error.

---

## 2. Pagination: Offset vs Cursor

| Feature | Offset (`?page=2&limit=20`) | Cursor (`?cursor=xyz&limit=20`) |
|---------|-----------------------------|--------------------------------|
| **Jump to page N** | Yes (`page=5`) | No (sequential next/prev) |
| **New items inserted at top** | **Breaks** (shifts rows → duplicate items!) | **Safe** (cursor points to exact item/timestamp) |
| **Backend DB perf at depth** | Slow (`OFFSET 100000` scans rows) | Fast (`WHERE id < cursor LIMIT 20`) |
| **Best For** | Admin tables, search results | Infinite feeds, chat history, timelines |

---

## 3. Real-Time Protocols Comparison

| Protocol | Direction | Transport | Pros | Cons | Best For |
|----------|-----------|-----------|------|------|----------|
| **Short Polling** | Client → Server (interval) | HTTP | Dead simple, stateless | Wasted requests, high latency | Infrequent status checks |
| **Long Polling** | Client → Server (held open) | HTTP | Works everywhere | Server holds connections, reconnect overhead | Legacy fallback |
| **SSE (Server-Sent Events)** | Server → Client (1-way) | HTTP | Auto-reconnects, lightweight, works over HTTP/2 | Text-only, 1-way (send via POST) | Live feeds, notifications, AI token streaming, stock tickers |
| **WebSockets** | Bi-directional (2-way) | WS (`ws://`) | Low latency, binary + text | Stateful servers, manual heartbeat & reconnect | Chat apps, multiplayer, collaborative editing |

**WebSocket Resilience Checklist:**
- **Heartbeat (Ping/Pong):** Detect silent dead connections.
- **Exponential Backoff + Jitter:** Reconnect at `1s, 2s, 4s, 8s...` (+ random jitter) so 100k clients don't DDoS the server on restart.
- **Sequence IDs / Dedup:** Handle out-of-order or duplicate frames on reconnect.
