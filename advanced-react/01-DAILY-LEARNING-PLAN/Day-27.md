# Day 27 - Machine Coding #1: Typeahead Autocomplete (60-Min Timed)

> **Phase:** Phase 5: Machine Coding & Final Mock | **Target Time:** 1.5 hours (60m build + 30m review)

## 1. Today's Learning Goal
Complete a classic 3-year React **60-minute machine coding** round: a debounced, cached, keyboard-accessible Typeahead Autocomplete.

## 2. Documentation to Read
- [3-Year React + TypeScript Interview Checklist & Mocks](../08-CAPSTONE-AND-INTERVIEW-PREP/01-3-Year-React-Interview-Checklist-And-Mocks.md)

## 3. Hands-On React + TS Practice (`src/days/day-27/`) — **Timer: 60 Mins**
Build `<Typeahead<T> />` with:
1. **Debounced search** (300ms) + **`AbortController`** to cancel stale requests.
2. **In-memory LRU / Map cache** so re-typing a previous query returns instantly without a network call.
3. **Keyboard Navigation:** `ArrowDown`, `ArrowUp`, `Enter` to select, `Escape` to close.
4. **Match Highlighting:** Bold the matching substring safely (without `dangerouslySetInnerHTML`).
5. **ARIA Combobox:** `role="combobox"`, `aria-expanded`, `aria-activedescendant`, `role="listbox"`, `role="option"`.
6. Clean empty, loading, and error states.

## 4. Self-Review Checklist
- [ ] Zero race conditions when typing fast?
- [ ] Works 100% with keyboard only?
- [ ] Strict TypeScript with generics (no `any`)?
