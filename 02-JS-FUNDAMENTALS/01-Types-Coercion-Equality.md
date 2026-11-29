# Types, Coercion, and Equality

## 1. Primitive vs Reference Types

JavaScript has 7 primitive types (`string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, `null`) and object/reference types (`Object`, `Array`, `Function`, `Date`, `Map`, `Set`). Primitives are immutable and passed by value; objects are mutable and their references are passed by value.

## 2. typeof Quirks and Type Checking

`typeof null === 'object'` is a historical bug from JS v1. `typeof [] === 'object'` (use `Array.isArray()`), `typeof NaN === 'number'` (use `Number.isNaN()`), and `typeof fn === 'function'`. Use `Object.prototype.toString.call(val)` for exact internal `[[Class]]` inspection.

## 3. Implicit vs Explicit Type Coercion

Implicit coercion happens via abstract operations `ToPrimitive`, `ToNumber`, `ToString`, and `ToBoolean`. Falsy values are `false`, `0`, `-0`, `0n`, `''`, `null`, `undefined`, and `NaN`. Everything else (including `[]`, `{}`, `'0'`, `'false'`) is truthy.

## 4. Loose (==) vs Strict (===) Equality & Object.is

`===` checks type and value without coercion (`NaN !== NaN`, `+0 === -0`). `==` coerces operands following the Abstract Equality Comparison algorithm (`null == undefined` is `true`, `[] == ![]` is `true`). `Object.is(a, b)` treats `NaN` as equal to `NaN` and `+0` as different from `-0`.

## Reference Example

```js
const a = [1, 2];
const b = a;
b.push(3);
console.log(a); // [1, 2, 3]
console.log([] == ![]); // true
```
