# Functional Programming, Currying, and Composition

## 1. Pure Functions and Referential Transparency

Pure functions always produce the same output for the same inputs and have no side effects, making them predictable, testable, and cacheable.

## 2. Currying and Partial Application

Currying transforms `f(a, b, c)` into `f(a)(b)(c)`. Partial application fixes a subset of arguments and returns a function expecting the rest.

## 3. compose and pipe

`compose(f, g)(x)` evaluates right-to-left `f(g(x))`; `pipe(f, g)(x)` evaluates left-to-right `g(f(x))` using `reduce` / `reduceRight`.

## 4. Memoization and Infinite Currying

Memoization caches function results by serialized arguments. Infinite currying (`sum(1)(2)(3)()`) uses closures and returns a function until terminated.

## Reference Example

```js
const pipe = (...fns) => (x) => fns.reduce((v, fn) => fn(v), x);
const double = (n) => n * 2;
const inc = (n) => n + 1;
console.log(pipe(inc, double)(3)); // 8
```
