# Iterators, Generators, Symbols, and Proxy

## 1. Iteration Protocols (Iterable & Iterator)

An iterable implements `[Symbol.iterator]()` returning an iterator with `.next() -> { value, done }`. Powers `for...of`, spread `...`, and destructuring.

## 2. Generators (function* and yield)

Generators pause and resume execution, maintaining their stack frame state between `.next()` calls. Useful for lazy sequences and custom iterables.

## 3. Symbols and Well-Known Symbols

`Symbol()` creates unique property keys hidden from `Object.keys` and `for...in`. Well-known symbols (`Symbol.iterator`, `Symbol.toPrimitive`) customize language behavior.

## 4. Proxy and Reflect

`new Proxy(target, handler)` intercepts fundamental operations (`get`, `set`, `has`, `apply`). `Reflect` provides the default forwarding methods.

## Reference Example

```js
function* range(start, end) {
  for (let i = start; i <= end; i++) yield i;
}
console.log([...range(1, 4)]); // [1, 2, 3, 4]
```
