# Prototypes and the Prototype Chain

## 1. [[Prototype]] vs .prototype

Every object has an internal `[[Prototype]]` link (accessed via `Object.getPrototypeOf(obj)`). Constructor functions have a `.prototype` property that becomes the `[[Prototype]]` of instances created with `new`.

## 2. Property Lookup and Shadowing

Reading `obj.prop` walks `obj` -> `[[Prototype]]` -> ... -> `Object.prototype` -> `null`. Assigning `obj.prop = val` creates/updates an own property on `obj` (unless a setter exists up the chain).

## 3. Object.create and Prototype Manipulation

`Object.create(proto)` creates an object with `[[Prototype]]` set to `proto`. `Object.create(null)` creates a dictionary with no inherited `Object.prototype` methods.

## 4. instanceof and isPrototypeOf

`a instanceof B` checks whether `B.prototype` appears anywhere in `a`'s prototype chain.

## Reference Example

```js
const animal = { speak() { return `${this.name} makes a sound`; } };
const dog = Object.create(animal);
dog.name = 'Rex';
console.log(dog.speak());
```
