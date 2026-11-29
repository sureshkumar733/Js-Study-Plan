# The `this` Keyword and Binding Rules

## 1. Default and Implicit Binding

In strict mode, standalone function calls have `this === undefined` (sloppy mode: `globalThis`). In `obj.method()`, `this` is `obj` (the object before the dot at call time).

## 2. Explicit Binding (call, apply, bind)

`fn.call(ctx, a, b)`, `fn.apply(ctx, [a, b])`, and `const bound = fn.bind(ctx)` explicitly set `this`. Hard binding via `bind` cannot be overridden by `call` or `apply`.

## 3. new Binding and Precedence

`new Fn()` creates a fresh object, links its prototype, binds `this` to it, and returns it. Precedence: `new` > explicit (`bind`/`call`/`apply`) > implicit (`obj.fn()`) > default.

## 4. Arrow Functions and Lexical this

Arrow functions have no `this` binding of their own; they capture `this` lexically from the enclosing scope and ignore `call`/`apply`/`bind`.

## Reference Example

```js
const user = {
  name: 'Sam',
  greet() { return this.name; },
  arrow: () => this?.name,
};
console.log(user.greet()); // 'Sam'
```
