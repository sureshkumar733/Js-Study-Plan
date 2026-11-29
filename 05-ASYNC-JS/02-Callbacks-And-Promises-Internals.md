# Callbacks and Promise Internals

## 1. Callbacks, Inversion of Control, and Callback Hell

Nested callbacks hurt readability and hand control flow to third-party code (calling too early, too late, or multiple times).

## 2. Promise States and Immutability

A Promise is `pending`, `fulfilled` (with a value), or `rejected` (with a reason). Once settled, its state and value are immutable.

## 3. Chaining and Value/Error Propagation

`.then(onFulfilled, onRejected)` always returns a new Promise. Returning a value resolves the next promise; throwing or returning a rejected promise skips to the nearest `.catch()`.

## 4. Building a Minimal Promise Polyfill

Track `state`, `value`, `onFulfilledCallbacks`, `onRejectedCallbacks`, and schedule reactions as microtasks (`queueMicrotask`).

## Reference Example

```js
Promise.resolve(1)
  .then((x) => x + 1)
  .then((x) => { throw new Error('boom'); })
  .catch((err) => err.message)
  .then(console.log); // 'boom'
```
