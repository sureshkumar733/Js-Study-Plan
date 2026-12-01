# Day 29 - Machine Coding #3: Toast Manager & Undo/Redo Stack (60-Min Timed)

> **Phase:** Phase 5: Machine Coding & Final Mock | **Target Time:** 1.5 hours (60m build + 30m review)

## 1. Today's Learning Goal
Build two high-frequency senior/mid React coding problems: an imperative **Pub-Sub Toast Manager** (Portal) and an **Undo/Redo History Stack**.

## 2. Documentation to Read
- [3-Year React + TypeScript Interview Checklist & Mocks](../08-CAPSTONE-AND-INTERVIEW-PREP/01-3-Year-React-Interview-Checklist-And-Mocks.md)

## 3. Hands-On React + TS Practice (`src/days/day-29/`) — **Timer: 60 Mins**
1. **Part A — Pub-Sub Toast Manager (30m):**
   - Create `toast.success('Saved!')` / `toast.error('Failed')` callable from **anywhere** (even outside React components!).
   - `<ToastContainer />` subscribes via `useSyncExternalStore` or listener set, renders via `createPortal`, auto-dismisses after 3s, and **pauses timer on hover**.
2. **Part B — Generic `useHistory<T>(initial)` Undo/Redo Hook (30m):**
   - State: `{ past: T[]; present: T; future: T[] }`.
   - Actions: `set(next)`, `undo()`, `redo()`, `canUndo`, `canRedo`.
   - Wire it to a mini drawing/note/counter editor with `Ctrl+Z` / `Ctrl+Y` keyboard shortcuts.

## 4. Self-Review Checklist
- [ ] Timers cleared cleanly when toasts are manually dismissed or unmounted?
- [ ] `set(next)` clears `future` stack when branching from an undone state?
