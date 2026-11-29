# Async/Await, Fetch API, and AbortController

## 1. How async/await Works Under the Hood

`async` functions always return a Promise. `await expr` suspends the `async` function and schedules its continuation in the microtask queue when `expr` settles.

## 2. Sequential vs Parallel Execution

Awaiting inside a `for...of` loop runs sequentially. Kick off independent promises together with `Promise.all` for parallel execution.

## 3. Fetch API Gotchas

`fetch()` only rejects on network failure or abort—NOT on HTTP 404/500! Always check `if (!res.ok) throw new Error(...)` before calling `res.json()`.

## 4. Request Cancellation with AbortController

Pass `controller.signal` to `fetch(url, { signal })` and call `controller.abort()` in cleanup/unmount or before starting a newer request to prevent race conditions.

## Reference Example

```js
const controller = new AbortController();
setTimeout(() => controller.abort(), 3000);
// fetch('/api/data', { signal: controller.signal })
```
