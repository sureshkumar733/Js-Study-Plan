# Case Study 1: Typeahead / Autocomplete Search

> **Prompt:** Design an autocomplete search bar (like Google Search or Amazon product search) as a reusable frontend component.

## R — Requirements
- **Functional:** User types query → show top 5–10 suggestions; highlight matching text; keyboard navigation (`ArrowUp`, `ArrowDown`, `Enter`, `Escape`); click/select item.
- **Non-Functional:** Fast perceived latency (<100ms for cached, <300ms network); mobile & desktop; WCAG AA accessible; handle slow/flaky networks.

## A — Architecture
```
[ SearchInput ] <---> [ useTypeahead Controller ] <---> [ LRU Cache (Map) ]
       |                         |
       v                         v
[ ResultsDropdown ]      [ Fetcher + AbortController ] ---> GET /api/search?q=...
```

## D — Data Model
```ts
interface AutocompleteState<T> {
  query: string;
  status: 'idle' | 'loading' | 'success' | 'error';
  results: T[];
  activeIndex: number; // -1 when nothing highlighted
  isOpen: boolean;
}
// Cache: Map<string, { data: T[]; expiresAt: number }> (LRU eviction at max 50-100 keys)
```

## I — Interface / API
- **HTTP:** `GET /api/search?q=react&limit=8` → `{ items: Suggestion[], nextCursor?: string }`
- **Component API:** `<Autocomplete value onChange onSelect fetchSuggestions renderItem debounceMs={250} minChars={2} />`

## O — Optimizations & Deep Dive
1. **Debouncing (200–300ms):** Prevents firing an API call on every keystroke.
2. **Race Conditions:** Use `AbortController` to cancel previous in-flight requests, or track `latestRequestId` so stale responses never overwrite newer ones.
3. **Caching (LRU + Prefix):** Cache query results in an in-memory `Map` (delete & re-insert on hit for LRU). Bonus: if `"rea"` returned 0 results, `"reac"` likely also has 0 (unless fuzzy).
4. **Accessibility:** `role="combobox"`, `aria-expanded`, `aria-controls="results-list"`, `aria-activedescendant={activeItemId}`, `role="listbox"` + `role="option"`.
5. **Security:** Highlight matches using React text splitting (`<span>` + `<mark>`), **never** `dangerouslySetInnerHTML` / `innerHTML` (prevents XSS).
