# Day 21 - `React.lazy`, List Virtualization & Memory Leaks

> **Phase:** Phase 3: Component Design, Resilience & Perf | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Keep bundle size small with `React.lazy`, render 50,000+ rows at 60fps with **custom virtualization**, and prevent common React memory leaks.

## 2. Documentation to Read
- [Code Splitting, List Virtualization & Memory Leaks](../06-PERFORMANCE-AND-RENDERING/02-Code-Splitting-Virtualization-And-Web-Vitals.md)

## 3. Hands-On React + TS Practice (`src/days/day-21/`)
1. **Build a Fixed-Height Virtualized List from Scratch** (`<VirtualList<T> />`):
   - Props: `items: T[]`, `itemHeight: number`, `containerHeight: number`, `overscan?: number`, `renderItem: (item: T, index: number) => React.ReactNode`.
   - Render **50,000 items** smoothly while keeping only ~20 DOM nodes mounted in DevTools Elements!
2. **Code Splitting + Hover Prefetch:**
   - Lazy-load a heavy `<HeavyReport />` component with `React.lazy` + `<Suspense>` and prefetch the chunk on `onMouseEnter` of the toggle button.

## 4. Interview Practice Questions
1. Walk through the math for fixed-height list virtualization (`startIndex`, `endIndex`, `offsetY`).
2. Why use `transform: translateY(...)` instead of `top: ...px` for positioning the virtualized window?
3. Name 3 common sources of memory leaks in React SPAs.

<details>
<summary>Quick Answers</summary>

1. `startIndex = max(0, floor(scrollTop / itemHeight) - overscan)`, `visibleCount = ceil(containerHeight / itemHeight) + overscan * 2`, `offsetY = startIndex * itemHeight`.
2. `transform` runs on the GPU compositor thread without triggering browser layout/reflow, keeping scrolling at 60fps.
3. Unremoved `window`/`document` event listeners, uncleared `setInterval`s, and unclosed `IntersectionObserver` / `ResizeObserver` / WebSockets.
</details>
