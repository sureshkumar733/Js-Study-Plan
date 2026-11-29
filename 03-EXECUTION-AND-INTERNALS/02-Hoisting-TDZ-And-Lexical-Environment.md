# Hoisting, TDZ, and Lexical Environment

## 1. Hoisting Mechanics for var, let, const, and Functions

`var` is hoisted and initialized to `undefined`. `let` and `const` are hoisted to the LexicalEnvironment but left uninitialized. Function declarations are hoisted with their full definition.

## 2. Temporal Dead Zone (TDZ)

The TDZ is the span from entering a block scope until the `let`/`const` declaration is evaluated. Accessing the binding in the TDZ throws `ReferenceError`.

## 3. Lexical Environment and Outer Reference

Each Lexical Environment has an Environment Record and a reference to its outer Lexical Environment, determined statically by where code is written (lexical scoping).

## 4. Scope Chain Lookup

Variable resolution walks from the innermost Environment Record outward to Global. Shadowing occurs when an inner scope declares the same identifier.

## Reference Example

```js
console.log(a); // undefined
var a = 5;
try {
  console.log(b); // ReferenceError (TDZ)
} catch (e) {
  console.log(e.name);
}
let b = 10;
```
