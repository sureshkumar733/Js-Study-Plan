# Case Study 5: Collaborative Kanban Board / Editor

> **Prompt:** Design a collaborative Kanban board (like Trello/Linear) or block editor (like Notion) with drag-and-drop and live multi-user updates.

## R — Requirements
- **Functional:** Columns & cards, drag-and-drop reordering within/across columns, inline card edits, real-time presence (avatars/cursors), undo/redo.
- **Non-Functional:** Instant local drag feel (0ms lag), conflict-free concurrent edits, keyboard-accessible drag-and-drop.

## A — Architecture
- **State + Undo Stack:** Normalized store + Command pattern (`past[]`, `present`, `future[]`) for Undo/Redo.
- **Real-Time Sync:** WebSockets for broadcasting card moves/edits & ephemeral presence (`cursor`, `editingCardId`).

## D — Data Model (Fractional Indexing!)
```ts
interface Card {
  id: string;
  columnId: string;
  title: string;
  position: number; // Fractional index (e.g., 1000, 2000, 1500) instead of 0,1,2!
}
```
- **Why Fractional Indexing?** Moving a card between `pos: 1000` and `pos: 2000` sets `pos: 1500`—only **1 card** updates instead of re-indexing 50 cards! (When precision gets tight, rebalance on server).

## I — Interface / API
- `PATCH /api/cards/:id/move` → `{ targetColumnId, newPosition, version }`
- WS broadcast: `{ type: 'card.moved', cardId, targetColumnId, newPosition, actorId }`

## O — Optimizations & Deep Dive
1. **Optimistic Drag-and-Drop:** Move card immediately in local state; if server rejects (e.g., stale `version` / permission error), rollback and notify.
2. **Conflict Resolution:** For card fields (title vs description), use **field-level** Last-Write-Wins (LWW) with timestamps/versions so User A editing title doesn't overwrite User B editing assignee. (For simultaneous rich-text typing in the same paragraph, mention **CRDTs like Yjs** or **OT**).
3. **Drag-and-Drop Performance & A11y:** Use Pointer Events + `transform: translate3d(...)` for 60fps dragging; provide keyboard move shortcuts (`Space` to pick up, `Arrow` keys to move, `aria-live` announcing `"Moved card X to Done"`).
4. **Presence Throttling:** Throttle cursor/presence broadcasts to 50–100ms and expire stale cursors after 10s.
