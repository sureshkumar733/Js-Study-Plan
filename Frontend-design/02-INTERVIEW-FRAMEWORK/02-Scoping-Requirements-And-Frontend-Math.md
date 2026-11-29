# 02 - Scoping Requirements & Frontend Capacity Math

## 1. High-Signal Clarifying Questions (Ask in the First 5 Minutes)

Always pick 4–5 relevant questions from this list:
1. **Users & Devices:** Is this mobile-first, desktop-heavy (e.g., dashboard), or both? Do we need to support low-end devices / slow 3G?
2. **SEO & Initial Load:** Does this page need to be indexed by search engines (public storefront/feed) or is it behind a login (app/dashboard)?
3. **Scale:** How many items are rendered at once? (10 items vs 50,000 rows completely changes the architecture).
4. **Real-Time & Freshness:** Is stale data acceptable for a few seconds, or do we need live updates (SSE/WebSockets)?
5. **Offline & Persistence:** Should it work offline or survive a page refresh (drafts, unsent messages)?
6. **Accessibility & i18n:** Do we need full keyboard navigation, screen reader support, or RTL languages?

---

## 2. Frontend Capacity & Performance Budgets

Backend engineers calculate QPS and database storage. Frontend engineers calculate **frame budgets, payload sizes, and DOM limits**:

### Frame Budget (60fps vs 120fps)
- **60 FPS:** `1000ms / 60 = 16.6ms` per frame (leaving ~10ms for JS + ~6ms for browser Layout/Paint/Composite).
- **120 FPS:** `8.3ms` per frame.
- **Long Task Threshold:** Any JS task > **50ms** blocks the main thread and hurts **INP** (Interaction to Next Paint).

### Network & Bundle Budgets
- **Slow 3G:** ~400 Kbps (~50 KB/s) with ~400ms RTT.
- **Fast 3G / 4G:** ~1.6 Mbps (~200 KB/s).
- **Rule of Thumb:** Keep initial critical JS < **150–200 KB gzipped** for fast TTI/INP on mobile.
- **LCP Target:** < **2.5s** | **INP Target:** < **200ms** | **CLS Target:** < **0.1**.

### DOM & Memory Limits
- **DOM Nodes:** Keep active DOM nodes < **1,500–2,000** for snappy Layout/Recalculate Style. If rendering 10,000+ rows, you **must** use **Virtualization** (only ~20–50 visible nodes in DOM).
- **Web Storage Limits:**
  - `localStorage` / `sessionStorage`: ~**5 MB** per origin (synchronous! Blocks main thread on large reads/writes).
  - `IndexedDB`: Hundreds of MBs to GBs (asynchronous, structured data/blobs).

---

## 3. Quick Interview Cheat Sheet: "Numbers to Quote"

- *"To hit 60fps during scroll, each frame has a 16.6ms budget—so I'll virtualize the list and use `transform` instead of `top/left` to avoid Layout."*
- *"Since `localStorage` is synchronous and capped around 5MB, I'll use `IndexedDB` for offline message/draft caching."*
- *"To keep INP under 200ms, I'll offload heavy CSV/JSON parsing to a Web Worker so the main thread stays responsive."*
