# Control Flow, Operators, and Strings

## 1. Short-Circuiting and Logical Operators

`&&` returns the first falsy operand or the last operand. `||` returns the first truthy operand or the last operand. Nullish coalescing `??` only falls back on `null` or `undefined`, preserving `0`, `''`, and `false`.

## 2. Optional Chaining and Operator Precedence

`?.` safely accesses nested properties, array indices (`arr?.[0]`), and calls (`fn?.()`), short-circuiting to `undefined` when the left-hand side is nullish. Never mix `??` with `&&`/`||` without parentheses.

## 3. Loops, Iteration, and Control Flow

`for`, `while`, `do...while`, `for...of` (iterables: arrays, strings, maps, sets), and `for...in` (enumerable string keys including inherited ones). Use `break`, `continue`, and labeled statements judiciously.

## 4. String Internals and Common Methods

JS strings are immutable UTF-16 code-unit sequences. Know `slice`, `substring`, `split`, `trim`, `includes`, `startsWith`, `replaceAll`, and template literals. Beware of surrogate pairs (emojis have `.length === 2`).

## Reference Example

```js
const count = 0;
console.log(count || 10); // 10
console.log(count ?? 10); // 0
console.log('😀'.length); // 2
```
