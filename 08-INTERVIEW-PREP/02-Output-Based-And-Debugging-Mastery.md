# Output-Based and Debugging Mastery

## 1. Hoisting, Scope, and Closure Traps

Trace `var` vs `let`, function vs variable hoisting precedence, and shadowed variables.

## 2. `this` Binding Traps

Method extraction (`const fn = obj.fn; fn()`), arrow functions inside objects, and callbacks passed to `setTimeout`.

## 3. Event Loop & Promise Microtask Puzzles

Trace nested `Promise.then`, `async/await` suspension points, and `setTimeout(..., 0)` interleaving.

## 4. Coercion and Prototype Traps

Predict `==` coercions, `Object.create` shadowing, and `delete` on inherited vs own properties.

## Reference Example

```js
async function foo() {
  console.log('A');
  await Promise.resolve();
  console.log('B');
}
console.log('C');
foo();
console.log('D');
// Output: C, A, D, B
```
