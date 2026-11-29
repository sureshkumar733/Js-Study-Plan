# Day 10 - Case Studies 3 & 4: Real-Time Chat & Large Data Grid

> **Phase:** Phase 5: Core Case Studies | **Target Time:** 2 hours

## 1. Today's Goal
Master **real-time WebSocket architectures** (offline outbox, dedup, scroll anchoring) and **high-scale UI** (2D virtualization, Web Workers).

## 2. Case Studies to Study & Sketch
1. [Case Study 3: Real-Time Chat App](../08-CASE-STUDIES-AND-MOCKS/03-Real-Time-Chat-App.md)
2. [Case Study 4: Large Enterprise Data Grid & Dashboard](../08-CASE-STUDIES-AND-MOCKS/04-Large-Data-Grid-And-Dashboard.md)

## 3. Focused Drills
- **Drill A (Chat):** Draw the lifecycle of a message from clicking "Send" offline → `IndexedDB` outbox → WS reconnect → `clientTempId` deduplication.
- **Drill B (Grid):** Explain how CSS custom properties (`--col-width`) prevent 150 React cell re-renders during column resizing.
