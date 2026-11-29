# Shallow vs Deep Copy and Immutability

## 1. Shallow Copy Mechanisms

Spread (`{...obj}`, `[...arr]`), `Object.assign`, and `Array.prototype.slice` only copy top-level references.

## 2. Deep Copy Techniques and Trade-offs

`JSON.parse(JSON.stringify(x))` fails on `Date`, `Map`, `Set`, `RegExp`, `undefined`, functions, and circular refs. `structuredClone(x)` handles circular refs and built-ins (except functions/DOM nodes).

## 3. Writing a Custom deepClone with Circular Reference Support

Use a `WeakMap` to track visited objects, handle `Array`, `Date`, `RegExp`, `Map`, `Set`, and plain objects recursively.

## 4. Immutable Update Patterns

In React/Redux, update nested state without mutation via structural sharing (`{ ...state, user: { ...state.user, name } }`).

## Reference Example

```js
const original = { a: 1, nested: { b: 2 } };
original.self = original;
const copy = structuredClone(original);
console.log(copy.self === copy); // true
```
