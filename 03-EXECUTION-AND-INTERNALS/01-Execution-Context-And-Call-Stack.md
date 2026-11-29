# Execution Context and Call Stack

## 1. Global and Function Execution Contexts

An Execution Context (EC) is the environment where JS code is evaluated. The Global EC is created first; each function invocation pushes a new Function EC onto the Call Stack.

## 2. Creation Phase vs Execution Phase

During Creation Phase, JS sets up VariableEnvironment, LexicalEnvironment, `this` binding, and hoists declarations. During Execution Phase, it assigns values and executes statements line by line.

## 3. The Call Stack (LIFO)

JS is single-threaded with one Call Stack. Pushing too many frames without a base case causes `RangeError: Maximum call stack size exceeded`.

## 4. Tracing Nested Function Calls

Practice drawing stack frames with local bindings and return addresses as functions call and return.

## Reference Example

```js
function first() {
  const x = 10;
  return second(x) + 1;
}
function second(n) {
  return n * 2;
}
console.log(first()); // 21
```
