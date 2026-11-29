# Strict Mode, ES Modules, and Phase 2 Review

## 1. Strict Mode Guarantees

`'use strict'` eliminates silent errors: disallows undeclared globals, sets default `this` to `undefined`, forbids duplicate parameter names, and throws on writing to read-only properties.

## 2. ES Modules (ESM) vs CommonJS (CJS)

ESM (`import`/`export`) is statically analyzed, asynchronous, uses live read-only bindings, and runs in strict mode by default. CJS (`require`/`module.exports`) is dynamic, synchronous, and copies exported values.

## 3. Circular Dependencies in ESM vs CJS

ESM resolves live bindings so mutually referencing modules can see updated exports once initialized; CJS may see partial `exports` objects.

## 4. Phase 2 Consolidation

Synthesize execution contexts, hoisting/TDZ, closures, `this` binding, and memory/GC.

## Reference Example

```js
'use strict';
function test() {
  return this; // undefined
}
console.log(test());
```
