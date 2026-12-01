# Day 28 - Machine Coding #2: Virtualized Sortable/Filterable Data Grid (60-Min Timed)

> **Phase:** Phase 5: Machine Coding & Final Mock | **Target Time:** 1.5 hours (60m build + 30m review)

## 1. Today's Learning Goal
Combine **TypeScript Generics + Virtualization + Memoized Sorting/Filtering** in a 60-minute timed machine coding build.

## 2. Documentation to Read
- [3-Year React + TypeScript Interview Checklist & Mocks](../08-CAPSTONE-AND-INTERVIEW-PREP/01-3-Year-React-Interview-Checklist-And-Mocks.md)

## 3. Hands-On React + TS Practice (`src/days/day-28/`) — **Timer: 60 Mins**
Build `<DataGrid<T> />` handling **20,000 rows**:
1. Generic `columns: Column<T>[]` with `sortable?: boolean` and custom `render`.
2. **Multi-state column sorting** (`asc` → `desc` → `none`) + global search filter using `useDeferredValue` so typing stays 60fps.
3. **Fixed-height row virtualization** so only visible rows are in the DOM.
4. **Row selection** (individual + "Select All Filtered") using a `Set<T['id']>` for $O(1)$ lookup.

## 4. Self-Review Checklist
- [ ] Smooth 60fps scrolling on 20,000 rows?
- [ ] `Set` used instead of `array.includes()` for selection?
- [ ] `useMemo` used for sorting/filtering 20k rows?
