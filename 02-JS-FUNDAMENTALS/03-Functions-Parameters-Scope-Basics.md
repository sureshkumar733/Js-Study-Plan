# Functions, Parameters, and Scope Basics

## 1. Declarations, Expressions, and Arrow Functions

Function declarations are hoisted with their body. Function expressions and arrow functions are not. Arrow functions lack their own `this`, `arguments`, `super`, and cannot be used with `new`.

## 2. Default, Rest, and Arguments Object

Default parameters evaluate at call time from left to right and can reference earlier parameters. Rest parameters (`...args`) collect remaining arguments into a real Array, unlike the array-like `arguments` object.

## 3. First-Class and Higher-Order Functions

Functions are objects that can be assigned to variables, passed as arguments, and returned from other functions. Higher-order functions abstract control flow and behavior.

## 4. Global, Function, and Block Scope

`var` is function-scoped (or global) and redeclarable; `let` and `const` are block-scoped (`{ ... }`) and cannot be redeclared in the same scope. `const` prevents binding reassignment, not object mutation.

## Reference Example

```js
function greet(name = 'Guest', ...tags) {
  return `${name}: ${tags.join(', ')}`;
}
console.log(greet(undefined, 'js', 'web'));
```
