# call, apply, bind, and Custom Polyfills

## 1. How call, apply, and bind Work

`call` and `apply` invoke the function immediately with a given `this`. `bind` returns a new function with bound `this` and optional preset arguments (partial application).

## 2. Implementing myCall and myApply

Attach the function temporarily to `Object(context)` using a `Symbol()` key to avoid collisions, invoke it, delete the symbol property, and return the result.

## 3. Implementing myBind (Including new Support)

A complete `myBind` handles partial arguments AND detects if the bound function is called with `new` (`this instanceof boundFn`), preserving prototype inheritance.

## 4. Array Polyfills: myMap, myFilter, myReduce

Writing polyfills cements understanding of `thisArg`, sparse arrays (`i in this`), and edge cases like empty array `reduce` without `initialValue`.

## Reference Example

```js
Function.prototype.myCall = function (ctx, ...args) {
  const target = ctx == null ? globalThis : Object(ctx);
  const key = Symbol();
  target[key] = this;
  const res = target[key](...args);
  delete target[key];
  return res;
};
```
