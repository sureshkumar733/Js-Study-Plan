# Frontend System Design and Performance

## 1. Core Web Vitals (LCP, INP, CLS)

Largest Contentful Paint (loading), Interaction to Next Paint (responsiveness), Cumulative Layout Shift (visual stability).

## 2. Designing Common Frontend Features

Autocomplete/Typeahead (debounce + AbortController + cache), Infinite Scroll (IntersectionObserver + virtualization), Toast/Modal managers.

## 3. Caching, Bundle Splitting, and Asset Optimization

HTTP caching headers, code splitting (`import()`), tree shaking, and image lazy loading.

## 4. Accessibility (a11y) and Security Essentials

Semantic HTML, keyboard navigation, ARIA attributes, XSS prevention (`textContent`, CSP), and CSRF protections.

## Reference Example

```js
// Typeahead cancellation sketch
let controller;
async function search(query) {
  controller?.abort();
  controller = new AbortController();
  const res = await fetch(`/search?q=${encodeURIComponent(query)}`, { signal: controller.signal });
  return res.json();
}
```
