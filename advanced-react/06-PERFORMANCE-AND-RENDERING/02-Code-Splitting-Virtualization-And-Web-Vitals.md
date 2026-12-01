# Code Splitting, List Virtualization & Memory Leaks

## 1. Code Splitting (`React.lazy` & `Suspense`)
Split heavy routes, modals, charts, or rich-text editors out of the main bundle:
```tsx
const AnalyticsChart = React.lazy(() => import('./AnalyticsChart'));

function Dashboard() {
  return (
    <Suspense fallback={<ChartSkeleton />}>
      <AnalyticsChart />
    </Suspense>
  );
}
```
- **Prefetch on hover/focus:** Call `import('./AnalyticsChart')` in `onMouseEnter` on the tab/nav link so the chunk is already cached before the user clicks.

---

## 2. List Virtualization (Windowing)
Rendering 10,000+ DOM nodes kills initial mount, memory, and scroll FPS.
Virtualization renders **only the visible viewport + small overscan buffer** (~20–30 DOM nodes total).

### Core Fixed-Height Virtualization Math
Given `scrollTop`, `containerHeight`, `itemHeight`, `totalCount`, and `overscan = 5`:
```ts
const startIndex = Math.max(0, Math.floor(scrollTop / itemHeight) - overscan);
const visibleCount = Math.ceil(containerHeight / itemHeight) + overscan * 2;
const endIndex = Math.min(totalCount - 1, startIndex + visibleCount);
const offsetY = startIndex * itemHeight;
const totalHeight = totalCount * itemHeight;
```
- Outer container: `height: containerHeight; overflow-y: auto; position: relative;`
- Spacer div: `height: totalHeight;`
- Inner window: `transform: translateY(${offsetY}px);`

For variable-height rows in production, use `@tanstack/react-virtual`.

---

## 3. Common React Memory Leaks
1. **Unremoved global listeners:** `window.addEventListener('resize', ...)` without `removeEventListener` in cleanup.
2. **Uncleared timers/intervals:** `setInterval` / `setTimeout` without `clearInterval` / `clearTimeout`.
3. **Uncanceled observers/subscriptions:** `IntersectionObserver`, `ResizeObserver`, WebSockets without `.disconnect()` / `.close()`.
4. **Detached DOM references** held in closures or module-level Maps.
