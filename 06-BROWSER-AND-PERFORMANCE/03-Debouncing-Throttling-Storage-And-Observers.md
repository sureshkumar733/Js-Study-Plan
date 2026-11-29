# Debouncing, Throttling, Web Storage, and Observers

## 1. Debouncing Internals and Implementation

Debouncing delays execution until `delay` ms have elapsed since the last call (ideal for search inputs, resize end).

## 2. Throttling Internals and Implementation

Throttling ensures a function runs at most once every `limit` ms (ideal for scroll/mousemove tracking).

## 3. localStorage, sessionStorage, and Cookies

`localStorage` (~5–10MB, persistent, synchronous string store), `sessionStorage` (tab-scoped), Cookies (~4KB, sent with HTTP requests, `HttpOnly`/`Secure`/`SameSite`).

## 4. IntersectionObserver and MutationObserver

`IntersectionObserver` asynchronously detects element visibility (lazy loading, infinite scroll) without scroll-listener layout thrashing.

## Reference Example

```js
function debounce(fn, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}
```
