# Closures and Lexical Scoping

## 1. What Is a Closure?

A closure is the combination of a function and the lexical environment within which that function was declared. It allows an inner function to access outer variables even after the outer function has returned.

## 2. How Closures Work in Memory

When an inner function references outer variables, the engine keeps those referenced bindings alive in a heap-allocated closure environment instead of destroying them when the outer stack frame pops.

## 3. Classic Loop Pitfall (var vs let)

`var` creates one shared binding across all loop iterations; `let` creates a fresh lexical binding per iteration.

## 4. Practical Patterns: Memoization, Private State, Once

Closures power data encapsulation, module patterns, `once()` wrappers, currying, and memoization caches.

## Reference Example

```js
function createCounter() {
  let count = 0;
  return () => ++count;
}
const inc = createCounter();
console.log(inc(), inc()); // 1 2
```
