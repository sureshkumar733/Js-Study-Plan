# Objects, Destructuring, Spread, and Rest

## 1. Object Creation and Property Descriptors

Objects store key-value pairs (string or Symbol keys). Every property has descriptors: `value`, `writable`, `enumerable`, `configurable` (or `get`/`set`). Inspect with `Object.getOwnPropertyDescriptor`.

## 2. Object Static Methods

`Object.keys`, `Object.values`, `Object.entries`, `Object.fromEntries`, `Object.assign`, `Object.freeze` (shallow), `Object.seal`, and `Object.hasOwn(obj, key)` (safer than `obj.hasOwnProperty`).

## 3. Destructuring Patterns

Object and array destructuring support renaming (`{ name: userName }`), default values (`{ role = 'user' }`), nested extraction, and rest properties (`const { id, ...rest } = user`).

## 4. Spread Syntax and Shallow Copying

`{ ...obj }` and `[...arr]` copy own enumerable properties/elements one level deep. Nested objects still share references.

## Reference Example

```js
const user = { id: 1, profile: { name: 'Ada' } };
const { id, profile: { name }, role = 'member' } = user;
console.log(id, name, role);
```
