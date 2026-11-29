# Classes, Inheritance, and Mixins

## 1. ES6 Class Internals

`class` is syntactic sugar over constructor functions and prototypes, with added safeguards: classes are not hoisted (TDZ), run in strict mode, and throw if called without `new`.

## 2. extends, super, and Method Overriding

`class Child extends Parent` links both `Child.prototype` -> `Parent.prototype` and `Child` -> `Parent` (for static methods). Derived constructors must call `super()` before accessing `this`.

## 3. Private Fields (#) and Static Members

`#field` provides true runtime encapsulation (not accessible via bracket notation or subclasses). `static` methods belong to the constructor itself.

## 4. Composition Over Inheritance & Mixins

Use factory functions or mixins (`const Serializable = (Base) => class extends Base { ... }`) to share behavior without deep inheritance hierarchies.

## Reference Example

```js
class Counter {
  #count = 0;
  inc() { return ++this.#count; }
}
console.log(new Counter().inc());
```
