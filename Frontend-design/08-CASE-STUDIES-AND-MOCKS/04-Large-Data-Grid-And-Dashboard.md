# Case Study 4: Large Enterprise Data Grid & Analytics Dashboard

> **Prompt:** Design a data-heavy dashboard with charts and a table supporting 100,000+ rows, sorting, filtering, and inline editing.

## R — Requirements
- **Functional:** Multi-column sort/filter, column resizing/reordering, row selection, inline cell edit, CSV export, summary KPI charts.
- **Non-Functional:** 60fps scroll & typing (INP < 200ms), handle 100k+ rows without crashing browser memory, shareable filter URLs.

## A — Architecture
- **Rendering:** CSR (auth-gated app).
- **URL State:** Store active filters, sort column/direction, and visible columns in URL query params (`?sort=revenue:desc&status=active`).
- **Off-Thread Processing:** Web Worker for client-side CSV export or filtering if dataset is loaded locally; otherwise **Server-Side** sort/filter/pagination.

## D — Data Model
```ts
interface GridState {
  rowsById: Record<string, RowData>;
  rowIds: string[];
  sort: { field: string; dir: 'asc' | 'desc' }[];
  filters: Record<string, FilterValue>;
  selection: Set<string>;
  columnWidths: Record<string, number>;
}
```

## I — Interface / API
- `POST /api/analytics/query` (complex filter JSON body) → `{ rows: RowData[], totalCount: number, nextCursor?: string }`
- `PATCH /api/records/:id` → `{ field, value }` (for inline edit with optimistic update + validation).

## O — Optimizations & Deep Dive
1. **2D Virtualization:** Virtualize **both rows and columns** (if table has 50+ columns) so only visible cells (~15 rows × 10 cols = 150 cells) exist in the DOM.
2. **Column Resizing:** Update a CSS custom property (`--col-3-width: 180px`) on the grid container instead of re-rendering 150 React cell components on every `mousemove`!
3. **Web Workers:** Run heavy aggregations, fuzzy search, or 100k-row CSV generation inside a Web Worker to keep the main thread at 60fps.
4. **Error Boundaries per Widget:** Wrap each dashboard chart in its own Error Boundary + Skeleton so one failed API doesn't blank the whole dashboard.
5. **Accessibility:** `role="grid"`, arrow-key cell navigation, `aria-sort="ascending"`.
