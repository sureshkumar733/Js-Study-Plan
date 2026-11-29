# Maps, Sets, JSON, and Phase 1 Review

## 1. Map vs Plain Object

`Map` accepts any key type (objects, functions, primitives), preserves insertion order, has `.size`, and is directly iterable. Use `Object` for static records/JSON; use `Map` for dynamic dictionaries.

## 2. Set and WeakMap / WeakSet Overview

`Set` stores unique values using SameValueZero. `WeakMap` and `WeakSet` hold weak references to object keys/values, allowing garbage collection when no other references exist.

## 3. JSON Serialization Rules

`JSON.stringify` drops `undefined`, functions, and Symbol keys, converts `NaN`/`Infinity` to `null`, and throws on `BigInt` or circular references. Know `replacer`, `space`, and `toJSON()`.

## 4. Phase 1 Consolidation

Review types, coercion, scope, arrays, objects, and ES6 collections together before moving into JavaScript engine internals.

## Reference Example

```js
const map = new Map();
const keyObj = { id: 1 };
map.set(keyObj, 'active');
console.log(map.get(keyObj), new Set([1, 2, 2, 3]).size);
```
