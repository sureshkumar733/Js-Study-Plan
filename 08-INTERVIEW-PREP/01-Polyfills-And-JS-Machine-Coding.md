# Polyfills and JavaScript Machine Coding

## 1. Must-Know Polyfills Checklist

`Function.prototype.bind/call/apply`, `Array.prototype.map/filter/reduce/flat`, `Promise.all/allSettled/race/any`, `debounce`, `throttle`, `deepClone`.

## 2. EventEmitter and Pub/Sub Pattern

Implement `on`, `off`, `once`, and `emit` cleanly without memory leaks.

## 3. Concurrency Limiter and LRU Cache

Implement `mapWithConcurrencyLimit(tasks, limit)` and an `O(1)` LRU Cache using `Map` insertion order.

## 4. Machine Coding Best Practices

Clarify requirements, handle edge cases (empty inputs, `this` context, error propagation), and write clean modular code.

## Reference Example

```js
class EventEmitter {
  #events = new Map();
  on(evt, fn) {
    if (!this.#events.has(evt)) this.#events.set(evt, new Set());
    this.#events.get(evt).add(fn);
    return () => this.off(evt, fn);
  }
  off(evt, fn) { this.#events.get(evt)?.delete(fn); }
  emit(evt, ...args) { this.#events.get(evt)?.forEach((fn) => fn(...args)); }
}
```
