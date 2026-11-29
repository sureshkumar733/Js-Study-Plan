# 01 - Critical Rendering Path & Core Web Vitals

## 1. Critical Rendering Path (CRP)

```
HTML -> DOM \
             +-> Render Tree -> Layout (Reflow) -> Paint -> Composite
CSS  -> CSSOM /
```

- **Render-Blocking:** `<link rel="stylesheet">` blocks rendering until CSSOM is built. `<script>` without `defer`/`async` blocks HTML parsing.
- **Avoid Layout Thrashing:** Reading layout properties (`offsetHeight`, `getBoundingClientRect()`) immediately after writing styles inside a loop forces synchronous reflows. Batch reads first, then writes (or use `requestAnimationFrame`).
- **Compositor-Only Animations:** Animate `transform` and `opacity` (handled on GPU, skips Layout and Paint). Avoid animating `width`, `height`, `top`, `left`.

---

## 2. Core Web Vitals (CWV) — Targets & Fixes

| Metric | Measures | Good Target | Common Causes | How to Fix |
|--------|----------|-------------|---------------|------------|
| **LCP** (Largest Contentful Paint) | Loading speed of main hero image/text | **< 2.5s** | Slow TTFB, render-blocking JS/CSS, lazy-loaded hero image | SSR/ISR, CDN, `<link rel="preload">` hero image, `fetchpriority="high"`, **never** `loading="lazy"` on LCP image |
| **INP** (Interaction to Next Paint) | Responsiveness to clicks/taps/keys | **< 200ms** | Long JS tasks (>50ms), heavy hydration, synchronous storage | Code splitting, break up tasks (`scheduler.yield()`), Web Workers, virtualize long lists, debounce expensive handlers |
| **CLS** (Cumulative Layout Shift) | Visual stability | **< 0.1** | Images/ads without dimensions, dynamically injected banners, FOIT/FOUT | Set `width`/`height` or CSS `aspect-ratio`, reserve skeleton space, `font-display: swap` + `size-adjust` |
