# 02 - Code Splitting, Virtualization & Asset Optimization

## 1. Bundle & Code Splitting

- **Route-Based Splitting:** Load `/settings` or `/analytics` only when navigated to (`React.lazy(() => import('./Settings'))`).
- **Component-Based Splitting:** Lazy-load heavy modals, rich-text editors, or chart libraries (`echarts`, `monaco-editor`) on interaction.
- **Resource Hints:**
  - `preconnect`: Warm up DNS + TCP + TLS to critical API/CDN origins.
  - `preload`: High-priority fetch for current page (hero image, critical font).
  - `prefetch`: Low-priority fetch for *likely next* navigation (hovering a link).

---

## 2. List Virtualization (Windowing)

When rendering 1,000–100,000 items, rendering all DOM nodes causes high memory and slow layout.
**How Windowing Works:**
1. Measure container height (`viewportHeight`) and `scrollTop`.
2. Render only visible items + a small **overscan** buffer (e.g., 5 items above & below).
3. Use a spacer container with `height: totalItems * rowHeight` (or estimated heights + `ResizeObserver` for dynamic rows) and position visible items via `transform: translateY(...)`.

**Fixed vs Dynamic Heights:**
- *Fixed:* O(1) math (`startIndex = Math.floor(scrollTop / rowHeight)`).
- *Dynamic:* Maintain a prefix-sum array of measured heights (`ResizeObserver`), use binary search to find `startIndex`.

---

## 3. Asset Optimization Checklist

- **Images:** Modern formats (`AVIF` → `WebP` → `JPEG`), responsive `srcset` + `sizes`, `loading="lazy"` for below-the-fold images, BlurHash/LQIP placeholders.
- **Fonts:** `WOFF2` only, subset to needed character ranges (`unicode-range`), `font-display: swap`.
- **Web Workers:** Offload CPU-heavy work (CSV/JSON parsing, fuzzy search over 50k items, image compression, syntax highlighting) off the main thread.
